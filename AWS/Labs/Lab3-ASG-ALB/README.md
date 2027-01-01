# AWS Lab 3: Self-Healing Web Tier with an Application Load Balancer and an Auto Scaling Group Across Two AZs

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** VPC (public and private subnets, internet gateway, route tables, security groups), EC2 (AMI, launch template), Elastic Load Balancing (ALB, target group), EC2 Auto Scaling
- **Tools:** AWS Console, Apache (httpd), OpenSSH (ProxyJump), curl
- **Provisioning:** AWS Console. Not codified as IaC (see Production hardening)

---

## Summary

A website has to stay up when a server or a whole Availability Zone fails. I built a web tier that repairs itself. Users reach the site only through an Application Load Balancer, and the web servers run in private subnets across two AZs with no public IP. An Auto Scaling Group builds them from one golden AMI through a launch template, replaces failed servers and adds servers under load. I proved the self-healing by taking one server out of service and by stopping Apache on another. The ASG replaced each one and the site kept serving traffic.

---

## Architecture

![Lab 3 architecture](images/00-architecture.png)

*The ALB is the only public entry point. Web servers sit in private subnets across two AZs, and the golden server in the public subnet doubles as the SSH jump host.*

<br>

![How the components connect](images/00-component-flow.png)

*Build time: golden server, AMI, launch template, ASG. Run time: user, ALB, target group, healthy web server, with health status flowing back to the ASG.*

<br>

| Component | Answers | Input | Output |
|---|---|---|---|
| AMI | What is inside a server (OS and app) | The golden server | An image ID |
| Launch template | How to start one server | AMI, instance type, key, security group | Settings the ASG uses |
| Auto Scaling Group | How many servers and where | Launch template, subnets, min/desired/max, scaling policy, health status | Running servers registered in the target group |
| Target group | Who gets traffic | Traffic from the ALB, servers from the ASG | Requests to healthy servers, health status to the ASG |
| Application Load Balancer | The front door | User requests on HTTP 80 | Forwards to the target group |

<br>

| Layer | Component |
|---|---|
| Network | `lab3-vpc` 10.0.0.0/16, public subnets `lab3-public-1a` 10.0.1.0/24 and `lab3-public-1b` 10.0.2.0/24, private subnets `lab3-private-1a` 10.0.11.0/24 and `lab3-private-1b` 10.0.12.0/24 |
| Routing | `lab3-public-rt` with `0.0.0.0/0` to `lab3-igw`. `lab3-private-rt` with the local route only |
| Firewalls | `lab3-alb-sg` (HTTP 80 from anywhere), `lab3-web-sg` (HTTP 80 from `lab3-alb-sg`, SSH from `lab3-jump-sg`), `lab3-jump-sg` (SSH from my IP) |
| Image | `lab3-golden` (Amazon Linux 2023, t3.micro, Apache) turned into AMI `lab3-web-ami` |
| Compute | Launch template `lab3-web-lt`, ASG `lab3-asg` (min 2, desired 2, max 4) in the two private subnets, ELB health checks with a 120 s grace period |
| Load balancing | ALB `lab3-alb` (internet-facing, HTTP 80) forwarding to target group `lab3-web-tg`, health check `/health` every 10 s, 2 pass / 2 fail |
| Scaling | Target tracking policy, average CPU 60% |

---

## Design decisions

- **Servers are disposable copies of one AMI.** Any server can be terminated and replaced without configuration drift, which is what makes self-healing safe.
- **httpd baked into the AMI.** Servers in the private subnets need no internet access at boot, so the lab runs with no NAT gateway and no per-hour NAT cost.
- **Web servers in private subnets.** They have no public IP and no internet route. The only path in is through the ALB, and the only path for an admin is through the jump host.
- **Security groups chained, not IP-based.** `lab3-web-sg` trusts `lab3-alb-sg` for HTTP and `lab3-jump-sg` for SSH, so nothing can reach a web server directly and the rules survive IP changes.
- **ELB health checks on the ASG.** The default EC2 check only notices a dead instance. The ELB check also notices a running instance whose application has failed, which is the case I tested by stopping Apache. The grace period (120 s) gives a new server time to boot before it is judged.
- **A dedicated `/health` path.** The ALB checks a lightweight page instead of the home page, so health does not depend on application content.
- **Two AZs.** The ALB and the ASG span ap-south-1a and ap-south-1b, so losing one AZ leaves a running server in the other.
- **Target tracking at 60% CPU.** AWS manages the scale-out and scale-in alarms itself. Min 2 keeps one server per AZ, and max 4 caps the cost.
- **No subnet in the launch template.** The ASG chooses subnets, which keeps the template reusable.
- **Jump host with `ssh -J` and the agent.** The private key stays on my laptop, and `-i` is not used because it does not apply to the jump hop.

---

## Implementation

1. **Network.** Created the VPC, four subnets across two AZs, the internet gateway, the public route table (default route to the gateway) and the private route table (local only).
2. **Firewalls and key.** Created the three security groups and the key pair `lab3-key`.
3. **Golden server.** Launched `lab3-golden` in `lab3-public-1a` with a public IP.
4. **Application.** Installed Apache, created the home page and `/health`, enabled the service so it starts on every boot and checked `curl localhost/health`.
5. **AMI.** Created `lab3-web-ami` from the golden server and waited for Available.
6. **Launch template.** Created `lab3-web-lt` with the AMI, t3.micro, key and `lab3-web-sg`.
7. **Target group and ALB.** Created `lab3-web-tg` with the `/health` check and the internet-facing `lab3-alb` with an HTTP 80 listener.
8. **ASG.** Created `lab3-asg` in the two private subnets, attached it to the target group, enabled ELB health checks and set capacity 2 / 2 / 4.
9. **Scaling.** Added the target tracking policy on average CPU at 60%.
10. **Tests.** Opened the site through the ALB, logged in to a private server through the jump host, terminated one server and stopped Apache on another.

Commands run on the golden server:

```bash
sudo dnf install -y httpd
sudo mkdir -p /var/www/html
echo OK | sudo tee /var/www/html/health
echo "<h1>Lab 3 golden server</h1>" | sudo tee /var/www/html/index.html
sudo systemctl enable --now httpd
curl localhost/health
```

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| `Permission denied` on `ssh -i ... -J ...` to a private server | `-i` applies only to the last hop, not the jump host | Loaded the key with `ssh-add` and used `ssh -J` without `-i` |
| The ALB DNS name did not load with `https://` | The ALB only has an HTTP 80 listener | Opened it with `http://`. A 443 listener needs a certificate, which comes in a later lab |

---

## Validation

### Network and routing

![VPC](images/01-vpc.png)

*`lab3-vpc` with range 10.0.0.0/16.*

<br>

![Subnets](images/02-subnets.png)

*Four subnets across two AZs: two public for the ALB and golden server, two private for the web servers.*

<br>

![Internet gateway](images/03-igw.png)

*`lab3-igw` attached to the VPC.*

<br>

![Route tables](images/04-route-tables.png)

*The public table routes to the internet gateway. The private table has no internet route.*

---

### Firewalls and access

![Security groups](images/05-security-groups.png)

*`lab3-web-sg` accepts SSH only from the jump group and HTTP only from the ALB group.*

<br>

![Key pair](images/06-key-pair.png)

*`lab3-key` created for SSH. Only the name is shown, and the private key stays on my laptop.*

---

### Golden server and image

![Golden server](images/07-golden-server.png)

*`lab3-golden` running in the public subnet with a public IP.*

<br>

![Apache and health check](images/08-golden-httpd-health.png)

*Apache is running and `/health` returns OK.*

<br>

![AMI created](images/09-ami-created.png)

*`lab3-web-ami` in the Available state.*

---

### Launch template and load balancing

![Launch template](images/10-launch-template.png)

*`lab3-web-lt` with the AMI, t3.micro, key and web security group.*

<br>

![Target group](images/11-target-group.png)

*`lab3-web-tg` with the `/health` check settings.*

<br>

![ALB and listener](images/12-alb-listener.png)

*`lab3-alb` with an HTTP 80 listener forwarding to the target group.*

---

### Auto scaling

![ASG configuration](images/13-asg-config.png)

*`lab3-asg`: min 2, desired 2, max 4, two AZs, 2/2 healthy.*

<br>

![Scaling policy](images/14-scaling-policy.png)

*Target tracking policy maintaining average CPU at 60%.*

<br>

![Web servers](images/15-web-servers.png)

*Two servers created by the ASG, one per AZ, with no public IP. IMDSv2 is required on the instances.*

---

### Traffic and admin access

![Targets healthy](images/16-targets-healthy.png)

*Both targets pass the `/health` check.*

<br>

![ALB DNS working](images/17-alb-dns-working.png)

*The site loads through the ALB DNS name.*

<br>

![SSH through the jump host](images/18-ssh-jump.png)

*Logging in to a private web server by jumping through the golden server.*

---

### Failure tests

![Self-heal after termination](images/19-self-heal-terminate.png)

*The ASG activity history shows a replacement server launching after a server was taken out of service.*

<br>

![Self-heal after health failure](images/20-self-heal-health-fail.png)

*With Apache stopped, one target is Unhealthy with "Health checks failed" while the replacement is Healthy.*

<br>

![Site stays up](images/21-site-stays-up.png)

*The site keeps loading through the ALB while a server is failing or being replaced.*

---

## Production hardening

| Area | Change in production |
|---|---|
| Encryption in transit | HTTPS listener on 443 with an ACM certificate and HTTP redirected to HTTPS (done in Lab 5) |
| Admin access | Session Manager instead of a public jump host and SSH keys (done in Lab 6), and no public IP on the golden server |
| Image pipeline | Build AMIs with EC2 Image Builder or Packer and roll them out with instance refresh, instead of a hand-made golden server |
| Patching and outbound access | NAT gateway per AZ or VPC endpoints for updates and AWS APIs |
| Scaling | Scale on ALB request count per target alongside CPU, with scheduled capacity for known peaks |
| Protection | AWS WAF on the ALB, ALB access logs to S3 and alarms on unhealthy host count and 5xx rate (done in Lab 6) |
| Availability | Three AZs where the region allows, and cross-zone load balancing reviewed for cost |
| Provisioning | Terraform or CloudFormation instead of console clicks |

---

## Clean-up

Everything is deleted the same day. The order matters because AWS blocks deleting resources that still have dependents.

1. Delete the Auto Scaling Group `lab3-asg` (this terminates the web servers).
2. Delete the load balancer `lab3-alb`.
3. Delete the target group `lab3-web-tg`.
4. Terminate the golden server `lab3-golden`.
5. Delete the launch template `lab3-web-lt`.
6. Deregister the AMI `lab3-web-ami` and delete its snapshot.
7. Delete the security groups, subnets and route tables, detach and delete the internet gateway, then delete the VPC.
8. Delete the key pair `lab3-key` and the `.pem` file from the laptop.
9. Check Billing the next day.
