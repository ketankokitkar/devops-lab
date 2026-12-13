# AWS Lab 3: Self-healing web tier (ALB + Auto Scaling Group across two AZs)

A hands-on lab built from scratch in the AWS Console. Users reach a website through an **Application Load Balancer**. The web servers sit in **private subnets** in two Availability Zones and are managed by an **Auto Scaling Group**, which replaces failed servers and adds servers under load.

Region: **Mumbai (ap-south-1)**.

![Architecture](screenshots/00-architecture.png)

*Architecture: users enter through the Internet Gateway and the ALB. The ALB sends traffic to healthy web servers in the private subnets. The Auto Scaling Group builds those servers from a Launch Template and the golden AMI, and replaces any that fail. The golden server in the public subnet doubles as the SSH jump host.*

## How the pieces connect

![How the pieces connect](screenshots/00-component-flow.png)

*Build time (top row): the golden server becomes an AMI, the AMI goes into a Launch Template, and the Launch Template is what the Auto Scaling Group uses to start servers.*

*Run time (bottom row): a user request goes to the ALB, then the Target Group, then a healthy web server. The ASG registers new servers in the Target Group, and the Target Group reports health back to the ASG, which replaces failed servers.*

| Component | Answers | Input | Output |
| --- | --- | --- | --- |
| AMI | WHAT is inside a server (OS + app) | The golden server | An image ID |
| Launch Template | HOW to start one server | AMI, instance type, key, security group | Settings the ASG uses |
| Auto Scaling Group | HOW MANY servers, and WHERE | Launch Template, subnets, min/desired/max, scaling policy, health status | Running servers, registered in the Target Group |
| Target Group | WHO gets traffic | Traffic from the ALB, servers from the ASG | Requests to healthy servers, health status to the ASG |
| Application Load Balancer | The FRONT DOOR | User requests on HTTP 80 | Forwards to the Target Group |

## What this lab proves

- The ALB is the only public entry point. The web servers have no public IP and no internet route.
- Servers are disposable copies of one **AMI** (Amazon Machine Image), so any server can be replaced at any time.
- If a server dies or fails its health check, the ASG launches a replacement automatically, and the site stays up.
- If average CPU goes above the target, the ASG adds servers, up to the maximum.
- Two Availability Zones mean the site survives the loss of one AZ.
- No NAT Gateway is needed, because httpd is already baked into the AMI.

## What you build

| Piece | Name used |
| --- | --- |
| VPC | `lab3-vpc` (`10.0.0.0/16`) |
| Public subnets | `lab3-public-1a` (`10.0.1.0/24`), `lab3-public-1b` (`10.0.2.0/24`) |
| Private subnets | `lab3-private-1a` (`10.0.11.0/24`), `lab3-private-1b` (`10.0.12.0/24`) |
| Internet Gateway | `lab3-igw` |
| Route tables | `lab3-public-rt` (0.0.0.0/0 to the IGW), `lab3-private-rt` (local only) |
| Security groups | `lab3-alb-sg`, `lab3-web-sg`, `lab3-jump-sg` |
| Key pair | `lab3-key` |
| Golden server (jump host and AMI source) | `lab3-golden` |
| AMI | `lab3-web-ami` |
| Launch Template | `lab3-web-lt` |
| Target Group | `lab3-web-tg` |
| Application Load Balancer | `lab3-alb` |
| Auto Scaling Group | `lab3-asg` (min 2, desired 2, max 4) |

Use any names you like, but keep them consistent. Cost: no NAT Gateway, so the cost is the ALB plus the running servers. Delete everything the same day.

---

## Step 1. VPC

VPC console, **Create VPC**, choose **VPC only**. Name `lab3-vpc`, IPv4 CIDR `10.0.0.0/16`.

![VPC](screenshots/01-vpc.png)

*The VPC `lab3-vpc` with range 10.0.0.0/16. This is the private network that holds everything else in the lab.*

## Step 2. Subnets

Create four subnets in `lab3-vpc`, two per Availability Zone:

| Name | AZ | IPv4 CIDR |
| --- | --- | --- |
| `lab3-public-1a` | ap-south-1a | `10.0.1.0/24` |
| `lab3-public-1b` | ap-south-1b | `10.0.2.0/24` |
| `lab3-private-1a` | ap-south-1a | `10.0.11.0/24` |
| `lab3-private-1b` | ap-south-1b | `10.0.12.0/24` |

![Subnets](screenshots/02-subnets.png)

*Four subnets across two AZs: two public (for the ALB and the golden server) and two private (for the web servers). Using two AZs is what lets the site survive an AZ failure.*

## Step 3. Internet Gateway

**Internet gateways**, **Create internet gateway**, name `lab3-igw`. Then **Actions**, **Attach to VPC**, choose `lab3-vpc`.

![Internet Gateway](screenshots/03-igw.png)

*The Internet Gateway `lab3-igw` in the Attached state. It is the VPC's only door to the internet.*

## Step 4. Route tables

- `lab3-public-rt`: add route `0.0.0.0/0` to `lab3-igw`. Associate with both public subnets.
- `lab3-private-rt`: keep only the local route. Associate with both private subnets.

![Route tables](screenshots/04-route-tables.png)

*The public route table sends internet traffic to the IGW. The private route table has no internet route, so the web servers cannot be reached directly from outside.*

## Step 5. Security groups

| Security group | Inbound rule |
| --- | --- |
| `lab3-alb-sg` | HTTP 80 from `0.0.0.0/0` |
| `lab3-jump-sg` | SSH 22 from **My IP** |
| `lab3-web-sg` | HTTP 80 from `lab3-alb-sg`, SSH 22 from `lab3-jump-sg` |

![Security groups](screenshots/05-security-groups.png)

*The three security groups (firewalls). The web servers accept web traffic only from the ALB, and SSH only from the jump host. That is what forces all users through the load balancer.*

## Step 6. Key pair

EC2, **Key pairs**, **Create key pair**. Name `lab3-key`, RSA, `.pem`. On Ubuntu:

```bash
cp /mnt/c/Users/<windows-user>/Downloads/lab3-key.pem ~/.ssh/
chmod 400 ~/.ssh/lab3-key.pem
```

Never commit the `.pem` file.

![Key pair](screenshots/06-key-pair.png)

*The key pair `lab3-key`, used to log in over SSH. Only the name is shown. The private key file stays on the laptop.*

## Step 7. Golden server

Launch one EC2 instance: name `lab3-golden`, Amazon Linux 2023, `t3.micro`, key `lab3-key`, subnet `lab3-public-1a`, **auto-assign public IP: enable**, security group `lab3-jump-sg`.

![Golden server](screenshots/07-golden-server.png)

*The golden server running in the public subnet with a public IP. It is the master copy used to make the AMI, and it doubles as the SSH jump host.*

## Step 8. Install httpd and the health page

SSH to the golden server and install Apache, a home page and a `/health` page:

```bash
sudo dnf install -y httpd
echo "Hello from Lab 3" | sudo tee /var/www/html/index.html
echo "OK" | sudo tee /var/www/html/health
sudo systemctl enable --now httpd
curl -i localhost/health
```

`enable` makes httpd start on every boot, which matters because servers launched from the AMI must start it by themselves.

![Golden httpd and health](screenshots/08-golden-httpd-health.png)

*Apache is running on the golden server and `/health` returns 200 OK. The ALB will use this same path to check each web server.*

## Step 9. Create the AMI

Select `lab3-golden`, **Actions**, **Image and templates**, **Create image**. Name `lab3-web-ami`. Wait until the status is **Available**.

![AMI created](screenshots/09-ami-created.png)

*The AMI `lab3-web-ami` in the Available state. It is a frozen copy of the golden server with httpd already installed, so new servers need no setup and no internet access.*

## Step 10. Launch Template

EC2, **Launch Templates**, **Create launch template**. Name `lab3-web-lt`, AMI `lab3-web-ami`, `t3.micro`, key `lab3-key`, security group `lab3-web-sg`. Do not set a subnet here, because the ASG chooses subnets.

![Launch Template](screenshots/10-launch-template.png)

*The Launch Template `lab3-web-lt`. It is the recipe the ASG uses to build every web server: which AMI, size, key and security group.*

## Step 11. Target Group

EC2, **Target Groups**, **Create target group**. Type **Instances**, name `lab3-web-tg`, protocol HTTP 80, VPC `lab3-vpc`. Health check path `/health`, interval 10 seconds, healthy threshold 2, unhealthy threshold 2. Do not register targets by hand.

![Target Group](screenshots/11-target-group.png)

*The Target Group `lab3-web-tg` and its health check settings. The ALB checks `/health` on every server and sends traffic only to servers that pass.*

## Step 12. Application Load Balancer

EC2, **Load Balancers**, **Create**, **Application Load Balancer**. Name `lab3-alb`, **Internet-facing**, VPC `lab3-vpc`, subnets `lab3-public-1a` and `lab3-public-1b`, security group `lab3-alb-sg`. Listener **HTTP 80** forwards to `lab3-web-tg`.

![ALB and listener](screenshots/12-alb-listener.png)

*The ALB `lab3-alb` and its HTTP 80 listener forwarding to the target group. It is the single public front door, spread across both AZs.*

## Step 13. Auto Scaling Group

EC2, **Auto Scaling Groups**, **Create**. Name `lab3-asg`, Launch Template `lab3-web-lt`, VPC `lab3-vpc`, subnets `lab3-private-1a` and `lab3-private-1b`. Attach to the existing load balancer target group `lab3-web-tg`. Turn on **ELB health checks**, grace period 120 seconds. Capacity: desired 2, min 2, max 4.

![ASG configuration](screenshots/13-asg-config.png)

*The ASG `lab3-asg` with min 2, desired 2 and max 4, using ELB health checks. It keeps the right number of servers running and replaces unhealthy ones.*

## Step 14. Scaling policy

Open `lab3-asg`, **Automatic scaling** tab, **Create dynamic scaling policy**. Type **Target tracking scaling**, metric **Average CPU utilization**, target value **60**.

![Scaling policy](screenshots/14-scaling-policy.png)

*The target tracking policy. If average CPU goes above 60% the ASG adds servers (up to 4). When it falls below, the ASG removes servers (down to 2).*

## Step 15. Web servers running

The ASG launches two servers, one in each private subnet.

![Web servers](screenshots/15-web-servers.png)

*Two web servers created by the ASG, in different AZs, with no public IP. They are copies of the AMI, not children of the running golden server.*

## Step 16. Targets healthy

Open `lab3-web-tg`, **Targets** tab.

![Targets healthy](screenshots/16-targets-healthy.png)

*Both targets show healthy. They pass the `/health` check, so the ALB sends traffic to both.*

## Step 17. Open the site through the ALB

Copy the ALB **DNS name** and open it with **http://** (not https, because the lab has no port 443 listener):

```bash
curl -i http://<ALB-DNS-NAME>
```

![ALB DNS working](screenshots/17-alb-dns-working.png)

*The website loads through the ALB DNS name. This proves the whole path works: user, ALB, target group, web server.*

## Step 18. SSH to a private server through the jump host

Use ssh-agent and `-J` (the key stays on the laptop, so do not use `-i` with `-J`):

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/lab3-key.pem
ssh -J ec2-user@<GOLDEN-PUBLIC-IP> ec2-user@<WEB-SERVER-PRIVATE-IP>
```

![SSH jump](screenshots/18-ssh-jump.png)

*Logging in to a private web server by hopping through the golden server. Private servers cannot be reached directly, so the jump host is the admin entry point.*

## Step 19. Break test 1: terminate a server

Terminate one web server from the EC2 console. Watch **Activity** on the ASG.

![Self-heal: terminate](screenshots/19-self-heal-terminate.png)

*After one server is terminated, the ASG Activity history shows a new server launching to restore the desired count of 2. This is self-healing.*

## Step 20. Break test 2: make a server unhealthy

SSH to a web server and stop httpd:

```bash
sudo systemctl stop httpd
```

![Self-heal: health fail](screenshots/20-self-heal-health-fail.png)

*The stopped server fails the health check and shows unhealthy in the target group. The ALB stops sending it traffic and the ASG replaces it.*

## Step 21. Site stays up

Refresh the ALB DNS name during the failure.

![Site stays up](screenshots/21-site-stays-up.png)

*The site keeps loading through the ALB while one server is failing or being replaced, because the other server in the other AZ keeps serving. Users see no outage.*

---

## Clean-up (do it the same day)

Delete in this order, so nothing blocks anything else:

1. Auto Scaling Group `lab3-asg` (this terminates the web servers)
2. Load balancer `lab3-alb`
3. Target group `lab3-web-tg`
4. Golden server `lab3-golden`
5. Launch Template `lab3-web-lt`
6. AMI `lab3-web-ami`, then its snapshot (**Snapshots** in the EC2 menu)
7. Security groups, then subnets, route tables, the Internet Gateway (detach first) and the VPC
8. Key pair `lab3-key`

## Security notes

- The golden server is in a public subnet. It is locked to **My IP** and key-only login, but it is the most exposed server. Stop it when you are not using it.
- In production, use AWS Systems Manager Session Manager instead of a public jump host, so no SSH port is open at all.
- Never commit the `.pem` file, account IDs or public IPs to GitHub. Blur them in screenshots.
