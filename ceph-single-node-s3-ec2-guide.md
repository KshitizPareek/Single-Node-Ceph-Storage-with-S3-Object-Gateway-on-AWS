# Single-Node Ceph + S3 Object Storage on AWS EC2 (t3.medium)

*Tested on Ubuntu 24.04, Ceph Squid 19.2.7, cephadm. Written December 2026.*

## 1. What you will build

By the end of this guide you will have one EC2 instance running a complete Ceph cluster:

- 1 monitor (MON), 1 manager (MGR) and 1 storage daemon (OSD)
- Block storage (RBD) with a test image
- S3-compatible object storage through the Ceph Object Gateway (RGW)
- The Ceph web dashboard on port 8443

**Important:** this cluster has one disk and one copy of every object. If the disk or instance is lost, the data is lost. Use it for learning and testing only, never for real data.

## 2. Read this first: two kinds of terminal prompt

Most problems in this setup come from running a command in the wrong place. There are two places you will type commands, and you can tell them apart by the prompt.

| Prompt | Where you are | Run these commands here |
|---|---|---|
| `root@cephadmin:~#` | The EC2 host (normal Linux shell) | `cephadm`, `curl`, `aws`, `free -m`, `lsblk`, `apt`, `wipefs` |
| `root@cephadmin:/#` | Inside the Ceph container (`cephadm shell`) | `ceph`, `radosgw-admin`, `rbd` |

Rules to remember:

1. Enter the container from the host with `cephadm shell`. Leave it with `exit`.
2. Do not use `ceph` or `radosgw-admin` on the host. The host copy is an older version (19.2.3) and fails with a keyring error (see Troubleshooting).
3. Do not run `cephadm shell -- ...` while already inside the container. It fails with *No container engine binary found*.
4. Environment variables (such as AWS keys) exist only in the terminal where you typed `export`. Set them on the host, in the terminal where you run `aws`.

## 3. AWS setup

### 3.1 Instance and disks

| Item | Value |
|---|---|
| Instance type | t3.medium (2 vCPU, 4 GB RAM) |
| AMI | Ubuntu Server 24.04 LTS |
| Root volume | 30 GB gp3 |
| Second (data) volume | 20 to 25 GB gp3, attached at launch. It appears as `/dev/nvme1n1` and must be empty. |
| Swap | 4 GB swap file, created in Step 3 |

The data volume must be separate from the root volume. Ceph needs an empty, unformatted disk for its OSD.

### 3.2 Security group (inbound rules)

| Port | Purpose | Source |
|---|---|---|
| 22 | SSH | My IP |
| 8443 | Ceph dashboard | My IP |
| 8080 | S3 endpoint (only if you test S3 from your own computer) | My IP |

Always choose **My IP** as the source, never `0.0.0.0/0`. Do not open any other Ceph ports (3300, 6789, 6800-7300). A single node does not need them exposed.

## 4. Step 1: Log in and set the hostname

From your computer:

```
ssh -i your-key.pem ubuntu@<ec2-public-ip>
```

On the instance, become root and set the hostname:

```
sudo -i
hostnamectl set-hostname cephadmin
bash
```

The prompt should now read `root@cephadmin:~#`.

## 5. Step 2: Make the hostname resolve to the private IP

cephadm needs the hostname to resolve to the instance's **private** IP (not the public IP, and not 127.0.0.1).

```
IP=$(hostname -I | awk '{print $1}')
echo $IP cephadmin >> /etc/hosts
getent hosts cephadmin
echo 'preserve_hostname: true' >> /etc/cloud/cloud.cfg
```

- `getent hosts cephadmin` should print your private IP (for example `172.31.24.0`) followed by `cephadmin`.
- Run `cat /etc/hosts` and make sure no line maps `cephadmin` or the old `ip-...` name to `127.0.0.1` or `127.0.1.1`. Delete such a line if present.
- The `preserve_hostname` line stops cloud-init from resetting the name on reboot.

## 6. Step 3: Create swap

With only 4 GB of RAM, swap protects Ceph daemons from being killed when memory spikes.

```
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
free -m
```

The `Swap:` row should show about 4095 MB total.

## 7. Step 4: Install packages

```
apt update
apt install -y podman lvm2 chrony python3 cephadm ceph-common
```

Notes:

- Ubuntu also pulls in `docker.io`. cephadm uses Podman, which is fine. You can ignore Docker, or save a little memory with `systemctl disable --now docker docker.socket`.
- The `ceph-common` package from Ubuntu is version 19.2.3, while the cluster will run 19.2.7. This is why you must run Ceph commands inside `cephadm shell` (Section 2, rule 2).

## 8. Step 5: Bootstrap the cluster

On the host:

```
IP=$(hostname -I | awk '{print $1}')
cephadm bootstrap --mon-ip $IP --single-host-defaults --skip-monitoring-stack
```

What the flags do:

- `--mon-ip $IP` uses the private IP for the monitor. A public IP would fail, because EC2 does not bind it to the network interface.
- `--single-host-defaults` adjusts settings for a one-host cluster.
- `--skip-monitoring-stack` skips Prometheus and Grafana, which use too much memory for 4 GB.

This takes a few minutes (it downloads the Ceph container image). It ends with `Bootstrap complete.` and prints the dashboard URL, the user `admin` and a generated password. **Copy the password somewhere safe.**

## 9. Step 6: Enter the Ceph shell and change the dashboard password

```
cephadm shell
```

The prompt changes to `root@cephadmin:/#`. Check the cluster:

```
ceph -s
```

`HEALTH_WARN` is expected because there is no OSD yet. Now set your own dashboard password (choose a strong one):

```
echo 'YourStrongPassword#2026' > /tmp/dashpass.txt
ceph dashboard ac-user-set-password admin -i /tmp/dashpass.txt --force-password
rm /tmp/dashpass.txt
```

The command prints a JSON record of the admin user. That means it worked.

## 10. Step 7: Trim memory use

Still inside `cephadm shell`:

```
ceph orch apply mon 1
ceph orch apply mgr 1
ceph config set osd osd_memory_target 2147483648
```

- The first two keep only one monitor and one manager (bootstrap starts a standby manager that wastes RAM).
- The last sets the OSD memory target to 2 GiB. Ceph's documentation advises against going below 2 GB, so this is the lowest sensible value.

## 11. Step 8: Add the data disk as an OSD

Still inside the shell:

```
ceph orch device ls --refresh
```

You should see `/dev/nvme1n1` with `AVAILABLE` set to `Yes`. Then add it:

```
ceph orch daemon add osd cephadmin:/dev/nvme1n1
```

Expected reply: `Created osd(s) 0 on host 'cephadmin'`.

If the disk shows as unavailable, check `lsblk` first to confirm it is the empty data disk and not the root disk. If it has an old filesystem, run `wipefs -a /dev/nvme1n1` **on the host** (never on the root disk) and refresh again. If no second disk is listed, attach one in the EC2 console in the same availability zone.

Wait about a minute, then run `ceph -s`. You want `osd: 1 osds: 1 up, 1 in`.

## 12. Step 9: Allow single-copy pools

By default Ceph wants 2 or 3 copies of data, which one disk cannot provide. Inside the shell:

```
ceph config set global mon_allow_pool_size_one true
ceph config set global osd_pool_default_size 1
ceph config set global osd_pool_default_min_size 1
```

The internal `.mgr` pool is created a few minutes after the first OSD appears. If a command about `.mgr` says `unrecognized pool`, it simply does not exist yet. It is not needed for RBD or S3, and you can ignore it. If it appears later with a size above 1, run:

```
ceph osd pool set .mgr size 1 --yes-i-really-mean-it
ceph osd pool set .mgr min_size 1
```

## 13. Step 10: Test block storage (RBD)

```
ceph osd pool create testpool
ceph osd pool application enable testpool rbd
rbd pool init testpool
rbd create testpool/disk1 --size 1G
rbd ls testpool
ceph osd pool get testpool size
```

Expected: `disk1` is listed and `size: 1`. Optional quick check:

```
rbd bench --io-type write testpool/disk1 --io-size 4K --io-total 100M
```

The speed figure is only a sanity check on a small instance, not a performance measurement.

## 14. Step 11: Silence the expected health warnings

Creating a one-copy pool raises a warning. Mute the two warnings that are expected on this setup:

```
ceph health mute POOL_NO_REDUNDANCY
ceph health mute TOO_FEW_OSDS
ceph -s
```

- `POOL_NO_REDUNDANCY` is true: the pool has one copy. Muting it just acknowledges that.
- `TOO_FEW_OSDS` ("OSD count 1 < osd_pool_default_size 2") can keep appearing even after the default is set to 1. It is cosmetic here.
- If a mute command says the alert "is not currently raised", the warning has not appeared yet. Run it again after the pool exists.

Healthy output looks like this:

```
health: HEALTH_OK (muted: POOL_NO_REDUNDANCY TOO_FEW_OSDS)
mon: 1 daemons, quorum cephadmin
osd: 1 osds: 1 up, 1 in
pgs: 32 active+clean
```

## 15. Step 12: Open the dashboard

1. In the EC2 console, add an inbound rule: **Custom TCP, port 8443, source My IP**.
2. In your browser open `https://<ec2-public-ip>:8443`. Use the **public** IP and **https**.
3. Accept the self-signed certificate warning.
4. Log in as `admin` with your new password.

If the instance is stopped and started, its public IP changes. An Elastic IP keeps it fixed but is optional for a short test.

Useful pages: Dashboard, Hosts, OSDs, Pools, and Block > Images. If you click **Object** before Step 13, it says the Object Gateway is not configured. That is expected.

## 16. Step 13: Deploy the S3 gateway (RGW)

Check memory first. On the host, `free -m` should show roughly 1.5 GB or more under `available`. Then, inside `cephadm shell`:

```
ceph orch apply rgw myrgw --placement=1 --port=8080
ceph orch ps | grep rgw
```

Repeat the second command until the daemon shows `running`. Then leave the shell with `exit` and test the endpoint **on the host**:

```
curl -i http://localhost:8080
```

A working gateway answers `HTTP/1.1 200 OK` with `Server: Ceph Object Gateway (squid)` and an XML body containing `ListAllMyBucketsResult`.

Check that the new RGW pools are single-copy (inside `cephadm shell`):

```
ceph osd pool ls detail | grep rgw
```

Each should show `size 1`. If one shows a higher size, fix it with `ceph osd pool set <pool-name> size 1 --yes-i-really-mean-it` and `ceph osd pool set <pool-name> min_size 1`.

## 17. Step 14: Create an S3 user and keys

Inside `cephadm shell`:

```
radosgw-admin user create --uid=testuser --display-name='Test User'
```

The output contains a `keys` section with an `access_key` and a `secret_key`. Copy both and keep them private. Do not post them in chats or tickets.

**Always verify that the user actually has a key:**

```
radosgw-admin user info --uid=testuser | grep -A5 keys
```

If it shows `"keys": []`, the user has no S3 key and every request will fail with `InvalidAccessKeyId`. Create one:

```
radosgw-admin key create --uid=testuser --key-type=s3 --gen-access-key --gen-secret
```

Copy the new `access_key` and `secret_key` from the output. Never remove a user's only key without creating a replacement first.

## 18. Step 15: Install the AWS CLI on the host

Type `exit` to leave the container. The prompt must read `root@cephadmin:~#`. Install the CLI with either method.

**Option A: snap**

```
snap install aws-cli --classic
```

**Option B: Python virtual environment** (use this if snap is not available)

```
apt install -y python3-venv
python3 -m venv /root/awsenv
/root/awsenv/bin/pip install awscli
export PATH=/root/awsenv/bin:$PATH
```

Check with `aws --version`.

## 19. Step 16: Test S3 uploads

On the **host**, set your keys (replace the placeholders with the values from Step 14):

```
export AWS_ACCESS_KEY_ID=<your-access-key>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
export AWS_DEFAULT_REGION=us-east-1
```

Then create a bucket, upload a file and list it:

```
cd /root
echo 'hello ceph' > hello.txt
aws --endpoint-url http://localhost:8080 s3 mb s3://mybucket
aws --endpoint-url http://localhost:8080 s3 cp hello.txt s3://mybucket/
aws --endpoint-url http://localhost:8080 s3 ls s3://mybucket
```

Expected results:

- `make_bucket: mybucket`
- `upload: ./hello.txt to s3://mybucket/hello.txt`
- A listing that includes `hello.txt`

To test from your own computer instead, open port 8080 to My IP and replace `localhost` with the instance's public IP in the endpoint URL. Traffic is plain HTTP, so use test data only.

Your S3 object storage is now working.

## 20. Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `error parsing file /etc/ceph/ceph.client.admin.keyring ... Malformed input` | You ran `ceph` or `radosgw-admin` on the host. The host version (19.2.3) cannot read the 19.2.7 key. | Run the command inside `cephadm shell`. |
| `snap: command not found` or `aws: command not found` | You are inside the container (`/#` prompt). | `exit` to the host, then run it. |
| `No container engine binary found (podman or docker)` | You ran `cephadm shell -- ...` from inside the container. | Run the plain command inside the container, or leave it first with `exit`. |
| `HEALTH_WARN ... OSD count 0 < osd_pool_default_size` | No OSD yet, or the default size is still 2. | Add the OSD (Step 8), set size 1 (Step 9), mute `TOO_FEW_OSDS` (Step 11). |
| `Error ENOENT: unrecognized pool '.mgr'` | The `.mgr` pool is not created yet. | Ignore it. It is not needed here. |
| `health alert ... is not currently raised` when muting | The warning has not appeared yet. | Create the pool, then mute again. |
| AWS CLI prints `argument of type 'NoneType' is not iterable` | The CLI crashes when the server returns an error with an empty message. It hides the real error. | Run `aws --debug --endpoint-url http://localhost:8080 s3 mb s3://mybucket 2>&1 \| grep -E 'HTTP/1.1\|<Code>'` to see the real S3 error code. |
| S3 error `InvalidAccessKeyId` | The key in your shell is not a key RGW knows. The user may have no keys, or you pasted an old key. | Check `radosgw-admin user info --uid=testuser` (inside the shell). If `keys` is empty, create a key (Step 14), then export the new values on the host. |
| `Could not connect to the endpoint URL` | RGW is not running, or the port differs. | `ceph orch ps \| grep rgw` inside the shell. Check the status and the port column. |
| Disk shows `Available: No` | It has an old filesystem or is in use. | After confirming it is the empty data disk, run `wipefs -a /dev/nvme1n1` on the host, then refresh. |
| OSD or daemons keep restarting | Out of memory. | Check `free -m` and `dmesg \| grep -i oom`. Remove RGW with `ceph orch rm rgw.myrgw`, or use a larger instance such as t3.large. |

## 21. Security checklist

- Keep ports 22, 8443 and 8080 limited to **My IP**.
- Replace the generated dashboard password with a strong one.
- Treat any key that appeared in a chat or log as compromised. Delete or replace it when you are done.
- This is plain HTTP with a single copy of data. Do not store anything you cannot lose.

## 22. Cleanup

To remove the S3 test user and its data (inside `cephadm shell`):

```
radosgw-admin user rm --uid=testuser --purge-data
```

To stop all charges, terminate the EC2 instance and delete **both** EBS volumes. EBS volumes keep billing even while the instance is stopped. If you want to keep the cluster for later, stop the instance and take an EBS snapshot first. After a restart the daemons come back on their own; give them a minute or two to reach `HEALTH_OK`.

## 23. Quick reference

| Task | Where | Command |
|---|---|---|
| Enter the Ceph shell | host | `cephadm shell` |
| Leave the Ceph shell | container | `exit` |
| Cluster status | container | `ceph -s` |
| Daemon list | container | `ceph orch ps` |
| OSD tree | container | `ceph osd tree` |
| Pool details | container | `ceph osd pool ls detail` |
| List S3 users | container | `radosgw-admin user list` |
| Show user and keys | container | `radosgw-admin user info --uid=testuser` |
| Restart the gateway | container | `ceph orch restart rgw.myrgw` |
| Memory check | host | `free -m` |
| S3 bucket list | host | `aws --endpoint-url http://localhost:8080 s3 ls` |
