# AWS Lab 0: Manual Deployment of a Node.js Application on EC2

- **Region:** eu-north-1 (Stockholm)
- **AWS services:** EC2, Security Groups, key pairs
- **Tools:** Ubuntu 24.04, Node.js 22, npm, Git, MobaXterm (SSH)
- **Provisioning:** AWS Console. Not codified as IaC (see [Production hardening](#production-hardening))

---

## Summary

A web application has to run on a server I control and be reachable from a browser, without exposing the server to everyone. I deployed a Node.js application by hand on a single Ubuntu EC2 instance and published it on a custom port. SSH uses a key pair, the application port is open only to my own IP, and configuration and secrets live in a `.env` file that is kept out of Git. This is the baseline deployment that the later labs improve on with VPC design, load balancing and Auto Scaling.

---

## Architecture

```text
User browser
     |  HTTP :3000   (security group: My IP only)
     v
EC2 instance (Ubuntu, t3.micro, public IPv4)
     |
     v
Node.js application (port 3000)
```

| Component | Detail |
|---|---|
| Instance | t3.micro, Ubuntu, public IPv4 address |
| Access | SSH (port 22) with a key pair |
| Application port | 3000 |
| Security group | Inbound 22 and 3000, source My IP |
| Runtime | Node.js v22.22.0, npm 9.2.0, Git 2.53.0 |
| Application | Sample Node.js app, source: [verma-kunal/AWS-Session](https://github.com/verma-kunal/AWS-Session) |

---

## Design decisions

- **Application port restricted to My IP.** The app was for testing, so it is not open to the internet. The source is a single IP, not `0.0.0.0/0`.
- **Key pair for SSH.** No password login. The private key stays on my machine and is never committed.
- **Configuration through environment variables.** Port, static directory and API keys come from `.env`. The file is in `.gitignore`, and the payment keys were left empty for the first deployment.
- **Single instance in a public subnet.** Deliberately simple. Availability, TLS and scaling are covered in the later labs.

---

## Implementation

1. Launched an Ubuntu t3.micro instance in eu-north-1 with a new key pair, and connected over SSH from MobaXterm.
2. Updated the package index and verified the Git, Node.js and npm versions.
3. Cloned the application repository.
4. Created `.env` (port, static directory, empty API keys).
5. Installed dependencies with `npm install`.
6. Added an inbound security group rule for TCP 3000 from My IP.
7. Started the app with `npm run start` and opened `http://<public-ip>:3000` in the browser.

```bash
sudo apt update
git --version && node --version && npm --version
git clone https://github.com/verma-kunal/AWS-Session.git
cd AWS-Session
touch .env        # PORT=3000, STATIC_DIR="./client", keys left empty
npm install
npm run start     # Server listening on port: 3000
```

---

## Validation

This was the first lab and I did not capture screenshots, so the checks are recorded as commands and results.

| Check | Command or action | Result |
|---|---|---|
| Runtime installed | `git --version && node --version && npm --version` | Git 2.53.0, Node.js v22.22.0, npm 9.2.0 |
| Application starts | `npm run start` | `Server listening on port: 3000` |
| Reachable from my IP | Open `http://<public-ip>:3000` | The application loads |
| Secrets kept out of Git | `.env` listed in `.gitignore` | No keys in the repository |

---

## Operations notes

| Task | How |
|---|---|
| Stop the app | `Ctrl + C` in the SSH session, start again with `npm run start` |
| Stop the instance | EC2 console: Instances, select instance, Instance state, Stop |
| Public IP after stop and start | Changes. An Elastic IP keeps it fixed |
| Cost while stopped | Compute stops. EBS storage and any public IPv4 address are still billed |

---

## Production hardening

| Area | In production |
|---|---|
| Process management | Run the app under systemd or PM2 so it restarts on failure and on reboot. Here it runs in the foreground of an SSH session |
| Reverse proxy and TLS | Nginx in front of the app, or an Application Load Balancer, with an ACM certificate and HTTPS on 443 |
| Availability | Move the instance into private subnets behind an ALB with an Auto Scaling group (see Labs 3 and 5) |
| Image | Bake the runtime into an AMI, or use containers, instead of installing by hand |
| Secrets | AWS Systems Manager Parameter Store or Secrets Manager instead of a `.env` file on disk |
| Access | SSM Session Manager instead of SSH keys and an open port 22 |
| Network | Stable address through an Elastic IP or load balancer DNS and a Route 53 record |
| Delivery | CI/CD pipeline instead of manual `git clone` and `npm install` |
| Observability | CloudWatch agent for logs and metrics, alarms on instance status |
| IaC | Terraform or CloudFormation for the instance and security group |

---

## Security notes

- `.env` is excluded from Git. No AWS credentials, SSH private keys or API keys are committed.
- Port 3000 and SSH are limited to a single source IP.

---

## Clean-up

Everything is deleted the same day.

1. Terminate the EC2 instance (stopping is not enough once the lab is finished).
2. Delete the security group created for the instance.
3. Delete the key pair in EC2 and remove the `.pem` file from the local machine.
4. Release any Elastic IP that was allocated.
5. Check that EC2 volumes and snapshots in eu-north-1 are empty.
