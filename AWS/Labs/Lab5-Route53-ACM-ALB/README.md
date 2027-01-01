# AWS Lab 5: HTTPS Web Tier on Custom Domain: Route 53, ACM, ALB and Auto Scaling

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** Route 53, ACM, Application Load Balancer, EC2 Auto Scaling (launch template, golden AMI), VPC, Security Groups
- **Tools:** dig, curl, Linux (Ubuntu on WSL)
- **Provisioning:** AWS Console. Not codified as IaC (see [Production hardening](#production-hardening))

---

## Summary

A web application has to be served on a real domain name over HTTPS, with no servers exposed directly. I put two web servers in private subnets behind an internet-facing Application Load Balancer and served them on `ketanlab.in`. DNS is hosted in Route 53 with Alias records at the apex and `www`. TLS terminates on the ALB with a public ACM certificate and HTTP is redirected to HTTPS. The instances launch from a golden AMI through an Auto Scaling group across two AZs, with no public IPs and no outbound internet path. I verified DNS delegation, certificate issuance, the redirect, traffic distribution across both AZs and recovery after losing an instance.

![Architecture](images/00-architecture.png)

---

## Architecture

| Layer | Resource | Detail |
|---|---|---|
| Network | `lab5-vpc` | 10.0.0.0/16, DNS resolution and hostnames enabled, internet gateway `lab5-igw` |
| Public subnets | `lab5-public-1a`, `lab5-public-1b` | 10.0.1.0/24, 10.0.2.0/24, default route to the IGW, host the ALB |
| Private subnets | `lab5-private-1a`, `lab5-private-1b` | 10.0.11.0/24, 10.0.12.0/24, local route only, host the web tier |
| Image | `lab5-web-ami` | Amazon Linux 2023, Apache and content baked in |
| Compute | `lab5-lt`, `lab5-asg` | t3.micro, min 2 / desired 2 / max 4, ELB health checks, both AZs |
| Load balancer | `lab5-alb` | Internet-facing, HTTPS 443 and HTTP 80 listeners, target group `lab5-tg`, health check `/health` |
| Certificate | ACM (ap-south-1) | `ketanlab.in` and `www.ketanlab.in`, RSA 2048, DNS validated |
| DNS | Route 53 public hosted zone | Alias A records (apex, `www`) to the ALB, ACM validation CNAMEs |

**Security groups**

| Group | Inbound | Source |
|---|---|---|
| `lab5-alb-sg` | HTTP 80, HTTPS 443 | 0.0.0.0/0 |
| `lab5-web-sg` | HTTP 80 | `lab5-alb-sg` |

No SSH on any instance. IMDSv2 is required.

---

## Design decisions

- **Registrar and DNS host are separate.** The domain is registered outside AWS. Route 53 hosts the zone and the zone's four nameservers are set on the domain. A recreated hosted zone gets new nameservers, so the delegation has to be updated each time.
- **Alias record at the apex.** A CNAME is not allowed at the zone apex. An Alias A record resolves to the ALB, costs nothing and follows the ALB's addresses.
- **ACM certificate region follows the consumer.** The ALB can only use a certificate from its own region. A CloudFront certificate would have to be in us-east-1. They are different certificates.
- **TLS terminates at the ALB.** TLS 1.3/1.2 policy on 443, and port 80 returns a 301 to HTTPS.
- **Golden AMI.** Software is baked into the image, so private instances need no NAT Gateway and no package downloads at boot. New instances come up identical and fast. The launch template user data only writes the hostname to the home page, which makes load distribution visible.
- **Private web tier with security group chaining.** Port 80 on the instances is open only to the ALB security group, so there is no direct path to them.
- **ELB health checks on the ASG.** An instance failing the target group health check is replaced, not only one failing the EC2 status check.

---

## Implementation

1. Created the VPC, two public and two private subnets, internet gateway, public route table and security groups.
2. Built the AMI: launched a temporary instance in a public subnet with a user data script (Apache, `/health`, `/static/app.txt`, index page), verified it, created `lab5-web-ami` and terminated the builder.
3. Created the launch template (`lab5-lt`), the target group (`/health`), the ALB and the Auto Scaling group in the private subnets.
4. Created the Route 53 hosted zone, set its four nameservers on the domain and confirmed delegation with `dig NS`.
5. Requested the ACM certificate in ap-south-1 and validated it with the CNAME records Route 53 created.
6. Added the HTTPS listener with the certificate, changed HTTP 80 to a 301 redirect and opened the ALB security group to 80 and 443.
7. Created the apex and `www` Alias records and tested with curl and a browser. Then tested instance loss.

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| Build instance not reachable, no Apache | User data script partly failed: the content directory was not created, so the file writes failed (found in the instance system log) | Rewrote the script (create directory first, log to a file) and rebuilt the builder instance |
| ALB timed out from the internet | `lab5-alb-sg` allowed only a CloudFront prefix list as source | Added HTTP 80 and HTTPS 443 from 0.0.0.0/0 |
| Certificate could not be attached to the ALB | Certificate was created in a different region | Requested a new one in ap-south-1, the ALB's region |

---

## Validation

### 1. Network

![Subnets](images/01-vpc-subnets.png)

*Four subnets across two AZs in `lab5-vpc`.*

![Public route table](images/02-route-table-public.png)

*Public route table: default route to the internet gateway.*

![Security groups](images/03-security-groups.png)

*ALB security group open on 80 and 443.*

### 2. Golden AMI

![Build server](images/04-build-server-page.png)

*Builder instance serving the page before the image was taken.*

![AMI available](images/05-ami-available.png)

*`lab5-web-ami` available.*

### 3. Load balancer and targets

![Targets healthy](images/06-targets-healthy.png)

*Both targets healthy in `lab5-tg`.*

![ALB resource map](images/07-alb-resource-map.png)

*ALB active: two listeners, one target group, two targets.*

![ALB DNS, both hosts](images/08-alb-dns-both-hosts.png)

*ALB DNS name served by instances in two different AZs.*

### 4. DNS and certificate

![Hosted zone records](images/09-hosted-zone-records.png)

*Hosted zone: Alias A records, NS, SOA and ACM validation CNAMEs.*

![dig NS](images/10-dig-nameservers.png)

*Delegation confirmed: the four Route 53 nameservers.*

![ACM certificate issued](images/11-acm-issued-mumbai.png)

*Certificate issued in ap-south-1 for the apex and `www`.*

### 5. HTTPS and redirect

![ALB listeners](images/12-alb-listeners.png)

*HTTPS 443 with the certificate; HTTP 80 redirects with a 301.*

![HTTPS, both hosts](images/13-https-padlock-both-hosts.png)

*`https://ketanlab.in` with a secure connection, served by both instances.*

```text
$ curl -sI http://ketanlab.in/ | head -5
HTTP/1.1 301 Moved Permanently
$ curl -m 10 -sI https://ketanlab.in/ | head -5
HTTP/2 200
```

![curl](images/14-curl-https-http.png)

*Redirect and HTTPS response from the terminal.*

### 6. Failure test

I stopped one of the two instances. The site stayed up: the ALB takes an unhealthy target out of rotation and sends every request to the remaining instance. The Auto Scaling group, using ELB health checks, marked the stopped instance unhealthy and launched a replacement in the same AZ on its own, restoring the desired capacity of 2 with no manual action.

![ASG instances](images/15-asg-instances.png)

*Auto Scaling group with two healthy instances before the test.*

![Self-healing](images/16-self-healing.png)

*One instance stopped, replacement launched by the group.*

![Site up during replacement](images/17-site-up-after-termination.png)

*Activity history and the site still answering during the replacement.*

---

## Clean-up

Order matters: the certificate cannot be deleted while the ALB uses it, and the VPC cannot be deleted while resources remain in it.

1. **Auto Scaling group:** set desired capacity to 0, then delete `lab5-asg`. Confirm both instances terminate.
2. **ALB:** delete `lab5-alb` (this removes its listeners).
3. **Target group:** delete `lab5-tg`.
4. **Launch template:** delete `lab5-lt`.
5. **AMI and snapshot:** deregister `lab5-web-ami`, then delete the snapshot it created.
6. **Route 53:** delete the two Alias A records and the two ACM validation CNAMEs, then delete the hosted zone (NS and SOA go with it).
7. **ACM:** delete the ap-south-1 certificate, and any other certificate created for the lab.
8. **Security groups:** delete `lab5-web-sg`, then `lab5-alb-sg` (and any leftover build group).
9. **VPC:** delete `lab5-vpc`. This also removes the subnets, route tables and the internet gateway.
10. **Domain:** `ketanlab.in` stays at the registrar and can be reused. Only the Route 53 hosted zone is deleted, so a new zone needs its new nameservers set on the domain.
11. **Verify:** EC2 (instances, volumes, snapshots, AMIs), Load balancers, Route 53 and ACM are empty in ap-south-1, and Billing shows no new charges the next day.

---

## Production hardening

| Area | In production |
|---|---|
| Edge and latency | **CloudFront** in front of the ALB. Users terminate TLS at a nearby edge, the edge keeps warm connections to the origin, static paths such as `/static/*` are cached, and the ALB sees far fewer requests. Add AWS WAF at the edge |
| Origin protection | Limit the ALB security group to the CloudFront managed prefix list (`com.amazonaws.global.cloudfront.origin-facing`) or require a secret origin header, so the ALB cannot be hit directly. Here the ALB is open on 80 and 443 |
| Origin protocol | HTTPS from CloudFront to the ALB. CloudFront uses a us-east-1 certificate, the ALB a regional one |
| Certificates and DNS | Keep the validation CNAMEs for auto-renewal, alarm on certificate expiry, add CAA records, consider DNSSEC |
| Resilience | Route 53 health checks with failover or multi-region routing, plus ASG scaling policies on request count or CPU |
| Egress | VPC endpoints (gateway and interface) or a NAT Gateway if instances need outbound access. None here by design |
| Observability | ALB access logs to S3, CloudWatch alarms on `UnHealthyHostCount` and 5xx, instance log shipping |
| Access | SSM Session Manager for administration |
| Image pipeline | AMI built in a pipeline (EC2 Image Builder or Packer) and rolled out with an instance refresh |
| IaC | Terraform or CloudFormation for the zone, certificate, listeners and ASG |

