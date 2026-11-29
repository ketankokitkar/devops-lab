# AWS Lab 1: Build a VPC with Public and Private Subnets, NAT and a Web Server on an Elastic IP

Follow this guide to build the same network in your own AWS account. You finish with a public web server that serves a page through an Elastic IP, and a private server with a database that the internet cannot reach.

![Architecture](screenshots/architecture.png)

## What you will build

```text
Internet
   |
[Internet Gateway: lab-igw]
   |
VPC lab-vpc 10.0.0.0/16
   |-- Public subnet 10.0.1.0/24  (lab-public-nacl)
   |     |-- lab-web-server: Apache + Elastic IP
   |     |-- lab-nat-gw: NAT Gateway with its own Elastic IP
   |
   |-- Private subnet 10.0.2.0/24 (lab-private-nacl)
         |-- lab-private-server: no public IP, MariaDB on localhost
```

- Visitors reach only the web server, through the Internet Gateway.
- You reach the private server by SSH through the web server (jump host).
- The private server goes out to the internet only through the NAT Gateway.

## Before you start

- An AWS account and an IAM user (or root) with EC2 and VPC permissions.
- A Linux, macOS or WSL terminal with `ssh` and `scp`.
- Region used here: **Asia Pacific (Mumbai) ap-south-1**. Pick one region and stay in it.
- Find your public IP at https://checkip.amazonaws.com and note it.
- **Cost warning:** the NAT Gateway and every public IPv4 address (including Elastic IPs) bill by the hour while they exist. Do the cleanup at the end.

Resource names used in this guide:

| Item | Value |
| --- | --- |
| VPC | lab-vpc, 10.0.0.0/16 |
| Public subnet | lab-public-subnet, 10.0.1.0/24, ap-south-1a |
| Private subnet | lab-private-subnet, 10.0.2.0/24, ap-south-1a |
| Internet Gateway | lab-igw |
| Route tables | lab-public-rt, lab-private-rt |
| NAT Gateway | lab-nat-gw |
| Security groups | lab-web-sg, lab-private-sg |
| Network ACLs | lab-public-nacl, lab-private-nacl |
| Servers | lab-web-server, lab-private-server |
| Key pair | lab-key |

If your subnet ranges differ, use your real CIDRs in every security group and NACL rule below.

## Step 1: Create the VPC

1. Console search: **VPC**, then **Your VPCs**, then **Create VPC**.
2. Choose **VPC only** (build each piece by hand to learn it).
3. Name `lab-vpc`, IPv4 CIDR `10.0.0.0/16`, no IPv6, tenancy Default. Click **Create VPC**.
4. Select it, **Actions**, **Edit VPC settings**, tick **Enable DNS hostnames**, save.

## Step 2: Create the subnets

1. **Subnets**, then **Create subnet**, VPC `lab-vpc`.
2. First subnet: name `lab-public-subnet`, AZ `ap-south-1a`, CIDR `10.0.1.0/24`.
3. Add a second: name `lab-private-subnet`, AZ `ap-south-1a`, CIDR `10.0.2.0/24`.
4. Click **Create subnet**. Each subnet shows 251 usable addresses (AWS reserves 5).

## Step 3: Internet Gateway and public route table

1. **Internet gateways**, **Create**: name `lab-igw`. Then **Actions**, **Attach to VPC**, choose `lab-vpc`.
2. **Route tables**, **Create**: name `lab-public-rt`, VPC `lab-vpc`.
3. Open it, **Routes**, **Edit routes**, **Add route**: destination `0.0.0.0/0`, target **Internet Gateway** `lab-igw`. Save.
4. **Subnet associations**, **Edit**: tick `lab-public-subnet`. Save.

A subnet is public because its route table has a route to an Internet Gateway.

## Step 4: NAT Gateway and private route table

1. **NAT gateways**, **Create NAT gateway**. Name `lab-nat-gw`.
2. Choose the **zonal** availability mode (regional mode creates gateways in several zones and costs more).
3. Subnet: **lab-public-subnet** (the NAT Gateway must be in a public subnet; its subnet cannot be changed later).
4. Connectivity type **Public**. Click **Allocate Elastic IP**, then **Create NAT gateway**.
5. Wait until the state is **Available** (1 to 3 minutes). Refresh the list to see it.
6. **Route tables**, **Create**: name `lab-private-rt`, VPC `lab-vpc`.
7. **Routes**, **Edit routes**, **Add route**: `0.0.0.0/0`, target **NAT Gateway** `lab-nat-gw`. Save.
8. **Subnet associations**: tick `lab-private-subnet`. Save.

Resulting routes:

| Route table | Destination | Target | Subnet |
| --- | --- | --- | --- |
| lab-public-rt | 10.0.0.0/16 | local | lab-public-subnet |
| lab-public-rt | 0.0.0.0/0 | lab-igw | lab-public-subnet |
| lab-private-rt | 10.0.0.0/16 | local | lab-private-subnet |
| lab-private-rt | 0.0.0.0/0 | lab-nat-gw | lab-private-subnet |

## Step 5: Security groups (stateful, server level)

**VPC**, **Security groups**, **Create security group**, VPC `lab-vpc`.

**lab-web-sg**

| Direction | Type | Port | Source |
| --- | --- | --- | --- |
| Inbound | SSH | 22 | My IP |
| Inbound | HTTP | 80 | 0.0.0.0/0 |
| Outbound | All traffic | All | 0.0.0.0/0 |

**lab-private-sg** (create it after lab-web-sg so you can reference it)

| Direction | Type | Port | Source |
| --- | --- | --- | --- |
| Inbound | SSH | 22 | lab-web-sg |
| Outbound | All traffic | All | 0.0.0.0/0 |

There is deliberately no rule for the database port 3306.

## Step 6: Create the key pair

1. **EC2**, **Key Pairs**, **Create key pair**: name `lab-key`, type RSA, format `.pem`.
2. The file downloads once only. Move it to `~/.ssh/` and lock it down:

```bash
mv ~/Downloads/lab-key.pem ~/.ssh/
chmod 400 ~/.ssh/lab-key.pem
```

Never commit this file to Git.

## Step 7: Launch the two servers

**lab-web-server**

1. **EC2**, **Launch instances**. Name `lab-web-server`, AMI **Amazon Linux 2023**, type `t3.micro` (or the free-tier type shown), key pair `lab-key`.
2. **Network settings**, **Edit**: VPC `lab-vpc`, subnet `lab-public-subnet`, auto-assign public IP **Enable**, existing security group `lab-web-sg`.
3. Launch.

**lab-private-server**

1. Launch again. Name `lab-private-server`, same AMI, type and key pair.
2. **Network settings**, **Edit**: VPC `lab-vpc`, subnet `lab-private-subnet`, auto-assign public IP **Disable**, security group `lab-private-sg`.
3. Launch, then note its **Private IPv4 address** (it starts with 10.0.2).

Wait until both show **Running** and **2/2 checks passed**.

## Step 8: Attach an Elastic IP to the web server

1. **EC2**, **Elastic IPs**, **Allocate Elastic IP address**, **Allocate**.
2. **Actions**, **Associate Elastic IP address**: resource type Instance, choose `lab-web-server`, **Associate**.
3. Note the address. Associating it replaces the temporary public IP, so use the Elastic IP from now on.

## Step 9: Publish the web page

Connect to the web server:

```bash
ssh -i ~/.ssh/lab-key.pem ec2-user@<ELASTIC_IP>
```

Install and start Apache:

```bash
sudo dnf install -y httpd
sudo systemctl enable --now httpd
```

Copy the page from this repo to the server (run on your laptop, in the folder with `index.html`):

```bash
scp -i ~/.ssh/lab-key.pem index.html ec2-user@<ELASTIC_IP>:/home/ec2-user/
```

Then on the server:

```bash
sudo mv /home/ec2-user/index.html /var/www/html/index.html
sudo chmod 644 /var/www/html/index.html
curl http://localhost
```

Open `http://<ELASTIC_IP>` in a browser. Use **http**, not https: the lab serves port 80 only.

## Step 10: Reach the private server and test the NAT

Your key lives on your laptop only. Load it into the SSH agent so the jump host can pass you through:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/lab-key.pem
ssh -J ec2-user@<ELASTIC_IP> ec2-user@<PRIVATE_IP>
```

The prompt changes to an address starting with `ip-10-0-2`. Now test outbound internet through the NAT:

```bash
curl http://checkip.amazonaws.com
```

It must print the **NAT Gateway's Elastic IP**, not the web server's.

## Step 11: Install MariaDB on the private server

Run on the private server (the install works because of the NAT):

```bash
sudo dnf install -y mariadb105-server
sudo systemctl enable --now mariadb
```

Create a database, a user and a sample table. Use your own lab-only password:

```bash
sudo mysql -e "CREATE DATABASE labdb; CREATE USER 'appuser'@'localhost' IDENTIFIED BY '<LAB_PASSWORD>'; GRANT ALL PRIVILEGES ON labdb.* TO 'appuser'@'localhost'; FLUSH PRIVILEGES; USE labdb; CREATE TABLE projects (id INT AUTO_INCREMENT PRIMARY KEY, title VARCHAR(100), description VARCHAR(255)); INSERT INTO projects (title, description) VALUES ('AWS VPC lab', 'Public web tier and private database with NAT'), ('Security groups and NACLs', 'Two firewall layers around the subnets');"
sudo mysql -e 'SELECT * FROM labdb.projects;'
```

Make it listen on localhost only. Open `/etc/my.cnf.d/mariadb-server.cnf`, find the `[mysqld]` section, and add this line **under `[mysqld]`** (a line under any other section, such as `[galera]`, is ignored):

```text
bind-address=127.0.0.1
```

```bash
sudo systemctl restart mariadb
sudo ss -tlnp | grep 3306
```

The address before `3306` must be `127.0.0.1`. Type `exit` to leave the private server.

## Step 12: Network ACLs (stateless, subnet level)

Do this **last**, after everything above works, so you know the app is fine before adding the strict firewall. A custom NACL blocks everything not listed, and it needs rules in both directions, including replies on ports 1024-65535.

**VPC**, **Network ACLs**, **Create network ACL**: create `lab-public-nacl` and `lab-private-nacl` in `lab-vpc`. Then **Actions**, **Edit subnet associations** and attach each to its own subnet.

**lab-public-nacl, inbound**

| Rule | Type | Port | Source | Action |
| --- | --- | --- | --- | --- |
| 100 | HTTP | 80 | 0.0.0.0/0 | Allow |
| 110 | HTTPS | 443 | 0.0.0.0/0 | Allow |
| 120 | SSH | 22 | your public IP/32 | Allow |
| 130 | Custom TCP | 1024-65535 | 0.0.0.0/0 | Allow |

**lab-public-nacl, outbound**

| Rule | Type | Port | Destination | Action |
| --- | --- | --- | --- | --- |
| 100 | HTTP | 80 | 0.0.0.0/0 | Allow |
| 110 | HTTPS | 443 | 0.0.0.0/0 | Allow |
| 120 | Custom TCP | 1024-65535 | 0.0.0.0/0 | Allow |
| 130 | SSH | 22 | 10.0.2.0/24 | Allow |

**lab-private-nacl, inbound**

| Rule | Type | Port | Source | Action |
| --- | --- | --- | --- | --- |
| 100 | SSH | 22 | 10.0.1.0/24 | Allow |
| 110 | Custom TCP | 1024-65535 | 0.0.0.0/0 | Allow |

**lab-private-nacl, outbound**

| Rule | Type | Port | Destination | Action |
| --- | --- | --- | --- | --- |
| 100 | HTTP | 80 | 0.0.0.0/0 | Allow |
| 110 | HTTPS | 443 | 0.0.0.0/0 | Allow |
| 120 | Custom TCP | 1024-65535 | 10.0.1.0/24 | Allow |

Re-test after attaching: the web page, SSH to both servers, and `curl http://checkip.amazonaws.com` on the private server. If something breaks, temporarily set both NACLs to allow all traffic in both directions; if it then works, a NACL rule was the cause.

## Verify

| Check | Expected result |
| --- | --- |
| Open `http://<ELASTIC_IP>` | The lab page loads |
| SSH to the web server | Login works as `ec2-user` |
| SSH to the private server with `-J` | Login works through the web server |
| `curl http://checkip.amazonaws.com` on the private server | Prints the NAT Gateway's Elastic IP |
| `sudo mysql -e 'SELECT * FROM labdb.projects;'` | Lists two rows |
| `sudo ss -tlnp \| grep 3306` | Shows `127.0.0.1:3306` |

**Negative tests** (these prove the design):

1. SSH straight to the private server from your laptop. It must fail, because the server has no public IP.
2. Set the public NACL inbound rule 100 to Deny. The page stops loading even though the security group allows port 80. Set it back to Allow.
3. Delete the `0.0.0.0/0` route in `lab-private-rt`. `curl` on the private server hangs. Add the route back.

## Screenshots

### Architecture
![Architecture](screenshots/architecture.png)

### VPC resource map
![VPC resource map](screenshots/vpc-map.png)

### Route tables

Public route table:

![Public route table](screenshots/route-public.png)

Private route table:

![Private route table](screenshots/route-private.png)

### NAT Gateway
![NAT Gateway](screenshots/nat-gateway.png)

### Security groups

Web server security group:

![lab-web-sg](screenshots/sg-web.png)

Private server security group:

![lab-private-sg](screenshots/sg-private.png)

### Network ACLs

Public NACL:

![lab-public-nacl](screenshots/nacl-public.png)

Private NACL:

![lab-private-nacl](screenshots/nacl-private.png)

### EC2 instances
![EC2 instances](screenshots/ec2-list.png)

### Elastic IP
![Elastic IP](screenshots/elastic-ip.png)

### Web page served through the Elastic IP
![Web page](screenshots/web-page.png)

### NAT test from the private server
![NAT test](screenshots/nat-test.png)

## Troubleshooting

| Symptom | Likely cause and fix |
| --- | --- |
| Page times out | Check the Elastic IP is associated, `lab-public-rt` has the Internet Gateway route and is associated with the public subnet, `lab-web-sg` allows port 80, and the public NACL allows port 80 in and 1024-65535 out |
| Browser fails on `https://` | The lab serves HTTP only. Use `http://<ELASTIC_IP>` |
| SSH to the private server: `Permission denied` | The `-i` key applies only to the last hop. Run `ssh-add ~/.ssh/lab-key.pem` first, then use `ssh -J` without `-i` |
| `scp` says no such file or directory | Check you are in the right local folder with `pwd` and `ls` |
| `dnf` or `curl` hangs on the private server | NAT Gateway not Available, no `0.0.0.0/0` route to it in `lab-private-rt`, or NACLs missing ports 80, 443 and 1024-65535 |
| NAT Gateway shows no subnet | It was created in regional mode. Delete it and recreate it in zonal mode in the public subnet |
| MariaDB still listens on `*:3306` | `bind-address` is under the wrong section or commented out. Put it under `[mysqld]`, then restart |
| Multi-line paste stops at a `>` prompt | Press Ctrl+C and use a single-line command, or edit the file in `nano` |
| SSH stops working | Your public IP changed. Update the My IP rule in `lab-web-sg` and rule 120 in `lab-public-nacl` |

## Cleanup

AWS blocks deleting a resource while something depends on it, so delete in this order:

1. **EC2**: terminate `lab-web-server` and `lab-private-server`.
2. **Elastic IPs**: disassociate and release the web server's address.
3. **VPC, NAT gateways**: delete `lab-nat-gw` and wait until it shows Deleted.
4. **Elastic IPs**: release the NAT's Elastic IP (it stays allocated after the NAT is deleted).
5. **Internet gateways**: detach `lab-igw` from the VPC, then delete it.
6. **Subnets**: delete both subnets.
7. **Network ACLs**: delete `lab-public-nacl` and `lab-private-nacl`.
8. **Security groups**: delete `lab-private-sg` first, then `lab-web-sg`.
9. **Route tables**: delete `lab-public-rt` and `lab-private-rt`.
10. **Your VPCs**: delete `lab-vpc`.
11. **Key pairs**: delete `lab-key`, and delete the `.pem` file from your laptop.
12. Check **Billing** the next day for any NAT, EC2 or Elastic IP charges.

## Notes

- No key files or credentials are stored in this repo. Add `*.pem` to your `.gitignore`.
- Use your own lab-only database password and never reuse it.
- The lab network was deleted after testing, so any IPs in the screenshots are no longer valid.