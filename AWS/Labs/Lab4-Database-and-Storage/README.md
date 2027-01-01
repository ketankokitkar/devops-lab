# AWS Lab 4: Highly Available MySQL on RDS with Read Scaling, Backup/Restore and Shared Storage

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** VPC, EC2, RDS (MySQL, Multi-AZ, read replica), EBS, EFS, Security Groups
- **Tools:** MySQL client, Linux (Ubuntu), SSH
- **Provisioning:** AWS Console. Not codified as IaC (see [Production hardening](#production-hardening-not-implemented-in-this-lab)).

---

## Summary

A database has to survive the loss of a server or an Availability Zone, recover from mistakes and scale reads, while staying unreachable from the internet. I built a two-tier setup in a custom VPC: web servers in a public subnet and a MySQL database in private subnets with no internet path. The database runs Multi-AZ for availability and has a read replica for read scaling. I tested the failure and recovery paths, not just the happy path: forced failover, snapshot restore, a read-only replica, EBS recovery into another AZ and a shared EFS file system mounted on two servers.

![Architecture](images/00-architecture.png)

---

## Architecture

| Layer | Resource | Detail |
|---|---|---|
| Network | `lab4-vpc` | 10.0.0.0/16, DNS resolution and DNS hostnames enabled |
| Public subnet | `lab4-public-1a` | 10.0.1.0/24, route to `lab4-igw`, hosts both web servers |
| Private subnets | `lab4-private-1a`, `lab4-private-1b` | 10.0.11.0/24 and 10.0.12.0/24, local routes only |
| Compute | `lab4-web-server`, `lab4-web-server-2` | t3.micro, ap-south-1a, MySQL client and SSH access |
| Database | `lab4-mysql1` | MySQL 8.4, db.m8a.large, Multi-AZ, gp3 20 GiB, 7-day backups, not publicly accessible |
| Read replica | `lab4-mysql-replica1` | db.m8a.large, ap-south-1b, own endpoint, read-only |
| Restored copy | `lab4-mysql-restored1` | db.m7g.large, ap-south-1b, from `lab4-manual-snap1` |
| Block storage | `lab4-data` | 1 GiB EBS, ap-south-1a, attached to `lab4-web-server` |
| Shared storage | `lab4-efs` | Regional, encrypted, elastic throughput, mount target in 1a |

**Security groups**

| Group | Inbound | Source |
|---|---|---|
| `lab4-web-sg` | SSH 22 | My IP only |
| `lab4-db-sg` | MySQL 3306 | `lab4-web-sg` |
| `lab4-efs-sg` | NFS 2049 | `lab4-web-sg` |

---

## Design decisions

- **Multi-AZ for availability, read replica for read scaling.** They solve different problems. The Multi-AZ standby is a synchronous copy that cannot serve queries and exists to take over. The replica is asynchronous, has its own endpoint and serves reads, but can lag.
- **Private subnets, no NAT Gateway.** The database never needs outbound internet access, so there is no NAT cost and no egress path.
- **Security group chaining.** The database accepts 3306 only from `lab4-web-sg`, not from CIDR ranges. Access follows the application tier, not IP addresses.
- **Backup retention set to 7 days.** Read replicas require automated backups on the source. Backups are also taken from the standby, so the primary is not affected.
- **EBS for single-server block storage, EFS for shared files.** EBS lives in one AZ and needs a snapshot to move. EFS is regional and mounts on several servers at once.
- **Restore creates a new instance.** A snapshot restore returns a new endpoint, so the application has to be repointed. This is why restore is treated as recovery, not failover.

---

## Implementation

1. Created the VPC, subnets, route tables and security groups.
2. Launched the web server in the public subnet and installed the MySQL client.
3. Created the DB subnet group and the database. It was first created Single-AZ and then modified to Multi-AZ, which RDS applies by creating the standby from a snapshot.
4. Loaded a test table (`students`), took a manual snapshot and restored it to a new instance.
5. Forced a failover and watched the endpoint.
6. Added the read replica and tested read and write behaviour.
7. Attached and snapshotted an EBS volume, then recreated it in another AZ.
8. Created the EFS file system and mounted it on two servers.

Multi-AZ is not part of the AWS free tier. Reproducing this lab needs a paid-plan account.

---

## Validation

### 1. Network and access

VPC with DNS hostnames enabled, three subnets across two AZs, route tables and security groups.

![VPC](images/01-vpc.png)
![Subnets](images/02-subnets.png)
![Route tables](images/03-route-tables.png)
![Security groups](images/04-security-groups.png)

The web server is the only instance with a public IP. It reaches the database over the private network.

![EC2 launched](images/05-ec2-launched.png)
![SSH and MySQL client](images/06-ssh-mysql-client.png)

### 2. Database tier

Both private subnets are in the DB subnet group, which is what lets RDS place the standby in the second AZ.

![DB subnet group](images/07-db-subnet-group.png)
![RDS Multi-AZ available](images/08-rds-available-multiaz.png)

### 3. Data, snapshot and restore

Created a table, inserted rows, ran `DROP TABLE` to simulate a bad change, took a manual snapshot (`lab4-manual-snap1`, 629.5 MiB) and restored it to a separate instance. The restored instance has the data and a different endpoint.

![MySQL connect, data and delete](images/09-mysql-connect-data-and-delete.png)
![Manual snapshot](images/10-manual-snapshot.png)
![Restore to new instance](images/11-restore-new-instance.png)
![Restored data](images/12-restored-data.png)

### 4. Failover test

Rebooted the primary with failover. A watcher on the endpoint resolved the DNS name every 5 seconds. The primary moved from 10.0.11.19 (1a) to 10.0.12.248 (1b) and the endpoint name did not change, so the connection string stayed valid. The RDS event log shows the failover start and completion, and the zones swapped.

![Reboot with failover](images/13-reboot-with-failover.png)
![Endpoint IP change](images/14-watcher-ip-change.png)
![RDS events](images/15-recent-events.png)
![Configuration after failover](images/16-config-after-failover.png)
![Data after failover](images/17-data-after-failover.png)

Not measured: failover duration.

### 5. Read replica

The replica has its own endpoint and sits in 1b. SELECT works. INSERT fails with ERROR 1290 because the replica is read-only.

![Replica connectivity and security](images/18-replica-connectivity-security.png)
![Replica SELECT and write refused](images/19-replica-select-and-write-refused.png)

Not captured: replication lag under load.

### 6. EBS

Attached `lab4-data` to the web server and created a filesystem on it. Snapshot `lab4-data-snap` (68.5 MiB) was used to create a new volume in ap-south-1b, which shows a volume can move across AZs only through a snapshot.

![EBS volume attached](images/20-ebs-volume-attached.png)
![EBS filesystem](images/21-ebs-mounted.png)
![EBS snapshot](images/22-ebs-snapshot.png)
![Volume created in another AZ](images/23-ebs-other-az.png)

### 7. EFS

Created `lab4-efs` with a mount target in 1a. Mounting failed at first because the name did not resolve. The cause was DNS hostnames disabled on the VPC. After enabling it, the file system mounted on both servers. A file written on server 1 was readable on server 2.

![EFS and mount targets](images/24-efs-created-and-mount-targets.png)
![VPC DNS settings](images/25-vpc-dns-settings.png)
![EFS mounted and shared file](images/26-efs-mounted-and-shared-file.png)

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| EFS mount failed, the file system name did not resolve | DNS hostnames were disabled on `lab4-vpc`, so the EFS DNS name could not resolve | Enabled DNS hostnames on the VPC and mounted again on both servers |

---

## Clean-up

The main cost drivers were the Multi-AZ primary, the read replica and the restored instance, followed by EFS and snapshots. Resources are torn down in dependency order:

1. **RDS:** delete `lab4-mysql-replica1` and `lab4-mysql-restored1` first, then `lab4-mysql1` (a Multi-AZ primary cannot be deleted while replicas exist). Skip the final snapshot for a test instance.
2. **Snapshots:** delete `lab4-manual-snap1` and the RDS automated backups. Manual snapshots are not removed with the instance.
3. **EC2:** terminate `lab4-web-server` and `lab4-web-server-2`.
4. **EBS:** delete `lab4-data`, the volume restored in 1b, and the snapshot `lab4-data-snap`. Volumes and snapshots are billed after the instance is gone.
5. **EFS:** delete the mount target, wait until it is gone, then delete `lab4-efs`.
6. **Networking:** delete the DB subnet groups, then the security groups, then the subnets and route tables, detach and delete `lab4-igw`, and finally delete `lab4-vpc`.

---

## Production hardening (not implemented in this lab)

| Gap in this lab | What I would do in production |
|---|---|
| Master password set manually in the console | Store it in Secrets Manager with automatic rotation, and have the app fetch it at runtime |
| Default AWS-managed encryption | Customer-managed KMS key, so I control the key policy and rotation |
| Snapshots stay in one region | Copy snapshots to a second region for disaster recovery |
| No alerting | CloudWatch alarms on CPU, free storage, replica lag and failover events |
| App connects directly to the DB endpoint | RDS Proxy for connection pooling and smoother failover handling |
| Manual EBS mount, not persistent across reboot | `fstab` entry by UUID with `nofail` |
| Built by clicking in the console | Terraform, so the stack is repeatable, reviewable and version controlled |

---

## Naming note

The DB subnet group in use is named `ab4-db-subnet-group`, a typo for `lab4-`. A correctly named `lab4-db-subnet-group` was also created but not used.

