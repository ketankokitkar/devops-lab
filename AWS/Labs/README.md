# AWS Labs

Console-built labs covering compute, networking, identity, storage, databases, DNS and TLS, monitoring and serverless messaging, with more added as they are completed. Each lab README follows the same layout: summary, architecture, design decisions, implementation, issues hit and fixes, validation evidence, production hardening and clean-up order. Every lab is torn down the same day to keep cost at zero.

---

## Index

<!-- New lab: add one row here, one block under Lab summaries, and one row under Coverage. -->

| Lab | Focus | Key services | Region |
|---|---|---|---|
| [Lab 0: EC2 App Deployment](Lab0-EC2-App-Deployment/) | Single-instance application deployment | EC2, Security Groups | eu-north-1 |
| [Lab 1: VPC and EC2](Lab1-VPC-EC2/) | Public and private tiers, controlled egress | VPC, NAT Gateway, NACLs, Elastic IP | ap-south-1 |
| [Lab 2: IAM and S3](Lab2-IAM-S3/) | Least-privilege, key-less access to S3 | IAM role, S3, gateway endpoint | ap-south-1 |
| [Lab 3: Auto Scaling and ALB](Lab3-ASG-ALB/) | Self-healing, load-balanced web tier | ALB, Auto Scaling, golden AMI | ap-south-1 |
| [Lab 4: Database and Storage](Lab4-Database-and-Storage/) | Highly available database, recovery, shared storage | RDS Multi-AZ, read replica, EBS, EFS | ap-south-1 |
| [Lab 5: Route 53, ACM and ALB](Lab5-Route53-ACM-ALB/) | HTTPS on a custom domain | Route 53, ACM, ALB, Auto Scaling | ap-south-1 |
| [Lab 6: Monitoring and Governance](Lab6-Monitoring-Governance/) | Alerting, audit trail, configuration compliance | CloudWatch, SNS, CloudTrail, Config, Systems Manager | ap-south-1 |
| [Lab 7: Serverless Messaging](Lab7-Serverless-Messaging/) | Fan-out, retries and dead-letter handling | SNS, SQS, Lambda, CloudWatch | ap-south-1 |

---

## Lab summaries

<!-- Template for a new lab:
### [Lab N: Title](LabN-Folder-Name/)

- **Problem:** ...
- **Built:** ...
- **Proof:** ...

<img src="LabN-Folder-Name/images/00-architecture.png" alt="Lab N architecture" width="500">

---
-->

### [Lab 0: EC2 App Deployment](Lab0-EC2-App-Deployment/)

- **Problem:** get an application running on a server that is reachable from the internet.
- **Built:** a Node.js application on an EC2 instance behind a security group that exposes only the required ports.
- **Read it for:** the baseline deployment every later lab builds on.

---

### [Lab 1: VPC and EC2](Lab1-VPC-EC2/)

- **Problem:** separate internet-facing servers from internal ones, and still let the internal ones patch and call out.
- **Built:** a custom VPC (10.0.0.0/16) with a public subnet for a web server on an Elastic IP and a private subnet for a database host with no inbound path. A NAT Gateway gives the private tier outbound access only. Security groups and network ACLs are layered per tier.
- **Proof:** the web page is served through the Elastic IP, and the private server's outbound IP matches the NAT Gateway's address.

<img src="Lab1-VPC-EC2/images/architecture.png" alt="Lab 1 architecture" width="500">

---

### [Lab 2: IAM and S3](Lab2-IAM-S3/)

- **Problem:** let a server read from S3 without access keys on the machine and without opening the bucket.
- **Built:** an EC2 instance role scoped to one bucket, a gateway endpoint so S3 traffic stays on the AWS network, IMDSv2 enforced, bucket versioning, and a presigned URL for time-limited sharing.
- **Proof:** the instance reads the bucket through its role; an instance without the role gets no access.

<img src="Lab2-IAM-S3/images/00-architecture.png" alt="Lab 2 architecture" width="500">

---

### [Lab 3: Auto Scaling and ALB](Lab3-ASG-ALB/)

- **Problem:** a single web server is a single point of failure and cannot absorb load.
- **Built:** a golden AMI, a launch template, an Application Load Balancer and an Auto Scaling group (min 2, desired 2, max 4) across two AZs with ELB health checks and CPU target tracking at 60%.
- **Proof:** the site stays up while an instance is replaced automatically.

<img src="Lab3-ASG-ALB/images/00-architecture.png" alt="Lab 3 architecture" width="500">

---

### [Lab 4: Database and Storage](Lab4-Database-and-Storage/)

- **Problem:** a database has to survive a server or AZ loss, recover from mistakes and scale reads while staying off the internet.
- **Built:** RDS MySQL Multi-AZ in private subnets with a read replica, plus EBS and a shared EFS file system mounted on two servers.
- **Proof:** forced failover with the endpoint unchanged, restore from a manual snapshot, a replica that refuses writes, an EBS volume recreated in another AZ, and a file shared across servers.

<img src="Lab4-Database-and-Storage/images/00-architecture.png" alt="Lab 4 architecture" width="500">

---

### [Lab 5: Route 53, ACM and ALB](Lab5-Route53-ACM-ALB/)

- **Problem:** serve an application on a real domain over HTTPS with no server exposed directly.
- **Built:** `ketanlab.in` in a Route 53 hosted zone with Alias records, a DNS-validated ACM certificate terminated on the ALB, HTTP-to-HTTPS redirect, and a private Auto Scaling web tier launched from a golden AMI with no NAT.
- **Proof:** verified delegation, certificate issuance, the 301 redirect, traffic across both AZs and recovery after losing an instance.

<img src="Lab5-Route53-ACM-ALB/images/00-architecture.png" alt="Lab 5 architecture" width="500">

---

### [Lab 6: Monitoring and Governance](Lab6-Monitoring-Governance/)

- **Problem:** know when a service breaks and be able to prove what changed.
- **Built:** CloudWatch alarms, dashboard and log-based metric filter feeding an SNS email topic, CloudTrail, AWS Config rules, Session Manager access without SSH, Parameter Store, and a cost budget.
- **Proof:** generated real 4xx and 5xx traffic, captured alarm state, logs and emails, and traced a deliberate security group change through CloudTrail and Config.

<img src="Lab6-Monitoring-Governance/images/00-architecture.png" alt="Lab 6 architecture" width="500">

---

### [Lab 7: Serverless Messaging](Lab7-Serverless-Messaging/)

- **Problem:** keep order processing working when a consumer is slow or fails, without one bad message blocking the rest.
- **Built:** an SNS topic fanning out to two SQS queues, a Lambda consumer, a dead-letter queue after three receives and a CloudWatch alarm that emails on any DLQ message.
- **Proof:** five valid orders processed, one poison order retried three times then moved to the DLQ, and the alarm email received.

<img src="Lab7-Serverless-Messaging/images/00-architecture.png" alt="Lab 7 architecture" width="500">

---

## Coverage

| Area | Labs |
|---|---|
| Compute and scaling | [0](Lab0-EC2-App-Deployment/), [3](Lab3-ASG-ALB/), [5](Lab5-Route53-ACM-ALB/) |
| Networking | [1](Lab1-VPC-EC2/), [5](Lab5-Route53-ACM-ALB/) |
| Identity and access | [2](Lab2-IAM-S3/) |
| Storage and databases | [2](Lab2-IAM-S3/), [4](Lab4-Database-and-Storage/) |
| DNS and TLS | [5](Lab5-Route53-ACM-ALB/) |
| Monitoring and governance | [6](Lab6-Monitoring-Governance/) |
| Serverless and messaging | [7](Lab7-Serverless-Messaging/) |

---

## Working conventions

- Least privilege, security group chaining, no public databases, no long-lived access keys.
- Each README lists what production would add (IaC, KMS keys, alarms, multi-region, and so on) instead of claiming it.
- No credentials, key pairs or account identifiers are committed, and screenshots are redacted.
