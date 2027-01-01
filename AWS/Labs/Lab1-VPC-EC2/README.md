# AWS Lab 1: Two-Tier VPC with Public and Private Subnets, NAT Gateway, NACLs and an Elastic IP Web Server

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** VPC (subnets, route tables, internet gateway, NAT gateway, network ACLs, security groups), EC2, Elastic IP
- **Tools:** AWS Console, Apache (httpd), MariaDB, OpenSSH (ProxyJump), curl
- **Provisioning:** AWS Console. Not codified as IaC (see Production hardening)

---

## Summary

A database server should not be reachable from the internet, yet it still needs to download updates. I built a two-tier network that does both. The public subnet holds an Apache web server on an Elastic IP and a NAT gateway. The private subnet holds a database server with no public IP and no inbound route, which reaches the internet only through the NAT gateway and is administered through the web server as a jump host. Security groups (stateful) protect the servers and custom network ACLs (stateless) protect the subnets. I verified it with the web page served through the Elastic IP and with the private server's outbound address matching the NAT gateway's Elastic IP.

> **Note:** the NAT gateway and every public IPv4 address bill by the hour. The lab was deleted the same day.

---

## Architecture

![Lab 1 architecture](images/architecture.png)

*Traffic path: internet, internet gateway, public subnet (web server, NAT gateway), private subnet (database server).*

<br>

| Layer | Component |
|---|---|
| Network | `lab-vpc` 10.0.0.0/16 with DNS hostnames enabled |
| Public subnet | `lab-public-subnet` 10.0.1.0/24 (ap-south-1a), route table `lab-public-rt` with `0.0.0.0/0` to `lab-igw`, NACL `lab-public-nacl` |
| Private subnet | `lab-private-subnet` 10.0.2.0/24 (ap-south-1a), route table `lab-private-rt` with `0.0.0.0/0` to `lab-nat-gw`, NACL `lab-private-nacl` |
| Egress | NAT gateway `lab-nat-gw` (zonal, public, own Elastic IP) in the public subnet |
| Web tier | `lab-web-server`: Amazon Linux 2023, t3.micro, Apache, Elastic IP, security group `lab-web-sg` |
| Data tier | `lab-private-server`: same AMI and type, no public IP, MariaDB bound to localhost, security group `lab-private-sg` |

**Security groups**

| Group | Inbound | Source |
|---|---|---|
| `lab-web-sg` | SSH 22 | My IP only |
| `lab-web-sg` | HTTP 80 | 0.0.0.0/0 |
| `lab-private-sg` | SSH 22 | `lab-web-sg` |
| `lab-private-sg` | All ICMP (IPv4) | 10.0.0.0/16 |

**Network ACLs**

| NACL | Inbound | Outbound |
|---|---|---|
| `lab-public-nacl` | 80 and 443 from anywhere, 22 from my IP/32, 1024-65535 from anywhere, ICMP from 10.0.2.0/24, implicit deny | 80, 443 and 1024-65535 to anywhere, 22 to 10.0.2.0/24 |
| `lab-private-nacl` | 22 from 10.0.1.0/24, 1024-65535 from anywhere | 80 and 443 to anywhere, 1024-65535 to 10.0.1.0/24 |

---

## Design decisions

- **A subnet is public only because of its route table.** The public route table sends `0.0.0.0/0` to the internet gateway. The private one sends it to the NAT gateway, so the subnet has outbound access and no inbound path.
- **NAT gateway in the public subnet, zonal mode.** The gateway needs an internet route itself, and zonal mode keeps it in one AZ so the cost stays predictable.
- **No public IP on the database server.** There is no route in, so a mistake in a security group alone cannot expose it.
- **Jump host instead of opening SSH.** `lab-private-sg` accepts port 22 only from `lab-web-sg`. I use `ssh -J` with the key loaded in the SSH agent, so the private key never sits on the web server.
- **Database bound to 127.0.0.1.** MariaDB is not reachable from the network at all. There is deliberately no 3306 rule anywhere.
- **Two firewall layers.** Security groups are stateful and attached to the server. NACLs are stateless and attached to the subnet, so replies on ports 1024-65535 must be allowed explicitly in both directions.
- **NACLs added last.** I confirmed the application worked first, so a failure after attaching them had one cause.
- **Elastic IP on the web server.** The address survives stop and start, which keeps the page URL stable.

---

## Implementation

1. **VPC and subnets.** Created `lab-vpc`, enabled DNS hostnames and created the two /24 subnets in ap-south-1a.
2. **Internet access.** Created and attached `lab-igw`, created `lab-public-rt` with the default route to the gateway and associated it with the public subnet.
3. **NAT and private routing.** Created `lab-nat-gw` in the public subnet with a new Elastic IP, waited for Available, then created `lab-private-rt` with the default route to the NAT gateway.
4. **Security groups.** Created `lab-web-sg` and `lab-private-sg`, with the private group referencing the web group.
5. **Servers.** Launched the web server in the public subnet and the database server in the private subnet with public IP disabled, then associated an Elastic IP with the web server.
6. **Web page.** Installed Apache, copied `index.html` with `scp` and confirmed the page through the Elastic IP.
7. **Private access.** Loaded the key into the SSH agent and connected with `ssh -J ec2-user@<ELASTIC_IP> ec2-user@<PRIVATE_IP>`.
8. **NAT test.** From the private server, `curl http://checkip.amazonaws.com` returns the NAT gateway's Elastic IP, and `dnf install` works.
9. **Database.** Installed MariaDB, created `labdb` with a sample table and an application user, and bound it to localhost under `[mysqld]`. `ss -tlnp | grep 3306` shows `127.0.0.1:3306`.
10. **Network ACLs.** Created both NACLs, attached them to their subnets and re-tested everything.

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| NAT gateway showed no subnet | It was created in regional availability mode | Deleted it and recreated it in zonal mode in the public subnet |
| SSH to the private server: `Permission denied` | The `-i` key only applies to the last hop of a jump | Loaded the key with `ssh-add` and used `ssh -J` without `-i` |
| MariaDB still listened on `*:3306` | `bind-address` was under the wrong section of the config file | Moved it under `[mysqld]` and restarted the service |
| `dnf` hung on the private server after attaching NACLs | The private NACL was missing outbound 80/443 and the return port range | Added outbound 80 and 443 and the ephemeral range 1024-65535 |
| Multi-line paste stopped at a `>` prompt | The shell was waiting for the rest of a quoted string | Used single-line commands |

---

## Validation

### Network and routing

![VPC resource map](images/vpc-map.png)

*`lab-vpc` with two subnets in ap-south-1a, public and private route tables, the internet gateway and the NAT gateway.*

<br>

![Public route table](images/route-public.png)

*`lab-public-rt`: local route plus `0.0.0.0/0` to the internet gateway.*

<br>

![Private route table](images/route-private.png)

*`lab-private-rt`: local route plus `0.0.0.0/0` to the NAT gateway.*

<br>

![NAT gateway](images/nat-gateway.png)

*`lab-nat-gw`: public, Available, in `lab-public-subnet`, with its own Elastic IP.*

<br>

### Firewalls

![Web security group](images/sg-web.png)

*`lab-web-sg`: SSH from my IP and HTTP from anywhere.*

<br>

![Private security group](images/sg-private.png)

*`lab-private-sg`: SSH only from the web security group, plus ICMP from inside the VPC. No database port rule.*

<br>

![Public NACL](images/nacl-public.png)

*`lab-public-nacl` inbound rules, ending in the default deny.*

<br>

![Private NACL](images/nacl-private.png)

*`lab-private-nacl`: SSH only from the public subnet, plus return traffic.*

<br>

### Servers and tests

![EC2 instances](images/ec2-list.png)

*Both instances running with 3/3 checks passed. Only the web server has a public address.*

<br>

![Elastic IP](images/elastic-ip.png)

*Two Elastic IPs: one associated with the web server, one owned by the NAT gateway.*

<br>

![Web page](images/web-page.png)

*Page served by Apache through the Elastic IP.*

<br>

![NAT test](images/nat-test.png)

*From the private server, `curl checkip.amazonaws.com` returns the NAT gateway's public address and HTTPS to the internet works.*

---

## Production hardening

| Area | Change in production |
|---|---|
| Availability | A NAT gateway per AZ and subnets in at least two AZs, with the web tier behind a load balancer (done in Lab 3) |
| Access | Systems Manager Session Manager instead of a jump host and SSH keys (done in Lab 6), no public IP on any server |
| Web tier | Move the web server into a private subnet behind an ALB, HTTPS with an ACM certificate (done in Lab 5) |
| Network | VPC endpoints for S3 and other AWS services to cut NAT data charges, and VPC Flow Logs for visibility |
| Firewalls | Keep NACLs simple and rely on security groups for fine-grained rules, restrict SSH to a bastion or remove it |
| Database | A managed database (RDS) in private subnets with Multi-AZ (done in Lab 4), not MariaDB on an instance |
| Provisioning | Terraform or CloudFormation instead of console clicks |

---

## Clean-up

Everything is deleted the same day. AWS blocks deleting a resource while something depends on it, so the order matters.

1. Terminate `lab-web-server` and `lab-private-server`.
2. Disassociate and release the web server's Elastic IP.
3. Delete `lab-nat-gw` and wait until it shows Deleted.
4. Release the NAT gateway's Elastic IP.
5. Detach and delete `lab-igw`.
6. Delete both subnets, then both custom NACLs.
7. Delete `lab-private-sg`, then `lab-web-sg`.
8. Delete both route tables, then `lab-vpc`.
9. Delete the key pair and the `.pem` file from the laptop.
10. Check Billing the next day for NAT, EC2 and Elastic IP charges.
