# AWS Lab 2: Least-Privilege S3 Access from a Private Subnet Using an IAM Role and an S3 Gateway Endpoint

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** IAM (group, user, policy, role, instance profile), VPC (subnets, route tables, S3 gateway endpoint, security groups), EC2, S3
- **Tools:** AWS Console, AWS CLI v2 on the instance, OpenSSH (ProxyJump), instance metadata (IMDSv2)
- **Provisioning:** AWS Console. Not codified as IaC (see Production hardening)

---

## Summary

A server in a private subnet has to read files from S3 without holding access keys, without an internet route and without being able to read anything else. I solved it with an IAM role that gives the instance temporary credentials scoped to listing one bucket and reading its objects, plus an S3 gateway endpoint in the private route table that provides a free network path to S3 with no NAT gateway. A second instance in the same VPC has no role attached. I proved the boundary with allowed and denied tests from the private server, then checked versioning and presigned URLs on the same bucket.

---

## Architecture

![Lab 2 architecture](images/00-architecture.png)

*A private server reads one bucket through its IAM role and the S3 gateway endpoint. The web server only acts as an SSH jump host.*

<br>

| Layer | Component |
|---|---|
| Identity | IAM group `admins` (AdministratorAccess), user `ketan-admin` with console access and MFA, no access keys |
| Network | `lab2-vpc` 10.0.0.0/16, `lab2-public-subnet` 10.0.1.0/24, `lab2-private-subnet` 10.0.2.0/24 (ap-south-1a) |
| Routing | `lab2-public-rt` with `0.0.0.0/0` to `lab2-igw`. `lab2-private-rt` with only the local route and the S3 prefix list to the endpoint |
| S3 access path | Gateway endpoint `lab2-vpce-s3`, attached to `lab2-private-rt` only |
| Firewalls | `lab2-web-sg`: SSH from my IP. `lab2-private-sg`: SSH from `lab2-web-sg` only |
| Storage | S3 bucket with `hello.txt` (Block Public Access on, versioning enabled) and a second empty bucket for the denied test |
| Permissions | Customer managed policy `ab2-s3-read-one-bucket`, role `lab2-ec2-s3-read-role` attached through an instance profile |
| Compute | `lab2-web-server` (public IP, no role) and `lab2-private-server` (no public IP, role attached), Amazon Linux 2023, t3.micro |

> **Note:** the policy is named `ab2-s3-read-one-bucket` in the console because of a typo when I created it (the diagram says `lab2-`). The screenshots show the real name.

---

## Design decisions

- **A role instead of access keys.** The instance receives temporary credentials through the instance metadata service and they rotate automatically. There is nothing on disk to leak, which I confirmed with `aws configure list` and by checking that `~/.aws` does not exist.
- **Least privilege with two statements.** `s3:ListBucket` applies to the bucket ARN and `s3:GetObject` applies to `bucket/*`. They are separate because they act on different resource types. One statement on the bucket alone lets me list but not read.
- **Read-only on purpose.** The role has no `PutObject`, so an upload from the instance fails. That is the intended result, and it limits the damage if the instance is compromised.
- **Gateway endpoint instead of a NAT gateway.** The S3 gateway endpoint is a route to an AWS prefix list and it costs nothing. The private subnet has no internet route at all, and a NAT gateway would add an hourly and per-GB charge.
- **Endpoint attached to the private route table only.** The public subnet keeps reaching S3 over the internet path and gets no benefit from the endpoint. Only the server that needs it gets the route.
- **Private security group trusts a security group, not an IP.** `lab2-private-sg` allows SSH only from `lab2-web-sg`, so it keeps working when the web server's address changes.
- **Jump host with the agent, not a copied key.** `ssh -J` with the key loaded in `ssh-agent` means the private key never leaves my laptop.
- **Block Public Access stays on.** Attempting a bucket policy with `"Principal": "*"` is refused, which is the guard I want.
- **IMDSv2 in the checks.** The metadata lookup uses a session token, which is the hardened version of the service.
- **No root use.** I worked as `ketan-admin` with MFA and created no access keys.

Policy attached to the role (bucket name replaced):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket", "Resource": "arn:aws:s3:::BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject",  "Resource": "arn:aws:s3:::BUCKET/*" }
  ]
}
```

---

## Implementation

1. **Identity.** Created the `admins` group with AdministratorAccess and the `ketan-admin` user, enabled MFA, created no access keys and signed in as that user for everything else.
2. **Network.** Created `lab2-vpc`, the two /24 subnets, `lab2-igw` and the two route tables. The public table has the default route to the internet gateway and the private table has only the local route.
3. **Endpoint.** Created the S3 gateway endpoint `lab2-vpce-s3` for the region and attached it to `lab2-private-rt`. AWS added the prefix-list route automatically.
4. **Security groups.** Created `lab2-web-sg` first, then `lab2-private-sg` referencing it.
5. **Buckets.** Created the bucket, uploaded `hello.txt` and created a second empty bucket. Both keep Block Public Access on.
6. **Policy and role.** Created the customer managed policy from the JSON above and a role for EC2 with that policy attached.
7. **Servers.** Launched the web server in the public subnet with no role and the private server in the private subnet with no public IP and the role attached.
8. **Access.** Loaded the key into `ssh-agent` and connected with `ssh -J ec2-user@<WEB_PUBLIC_IP> ec2-user@<PRIVATE_IP>`.
9. **Tests.** Ran the allowed and denied checks from the private server, then versioning and a presigned URL.

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| `Permission denied` with `ssh -i ... -J ...` | `-i` applies only to the last hop, not the jump host | Loaded the key with `ssh-add` and used `ssh -J` without `-i` |
| `Permission denied` when running `ssh` from the web server to the private server | The key exists only on my laptop | Always jump from the laptop with `-J` and never copy the `.pem` to a server |
| `ls` on the bucket worked but `cp` was denied | The policy had no `s3:GetObject` on `bucket/*` | Added the second statement scoped to the objects |
| `NoSuchBucket` on the first `aws s3 ls` | I typed the name of the second bucket (`ketan-lab2-…`) instead of the one with the file (`ketan-lab-2-…`) | Set a `BUCKET` variable once and reused it |
| `Invalid length of parameter Key` on `aws s3 presign` | The `/` before the file name was missing, so the key was empty | Corrected the URI to `s3://$BUCKET/hello.txt` |

---

## Validation

### Identity and network

![IAM group](images/01-iam-group.png)

*`admins` group with AdministratorAccess attached.*

<br>

![IAM user](images/02-iam-user.png)

*`ketan-admin`: console access with MFA, no access keys.*

<br>

![VPC](images/03-vpc.png)

*`lab2-vpc` 10.0.0.0/16 with two subnets, three route tables, the internet gateway and the S3 endpoint in the resource map.*

<br>

![Subnets](images/04-subnets.png)

*Public 10.0.1.0/24 and private 10.0.2.0/24 in ap-south-1a.*

<br>

![Internet gateway](images/05-internet-gateway.png)

*`lab2-igw` attached to `lab2-vpc`.*

<br>

![Public route table](images/06-route-public.png)

*`lab2-public-rt`: local route and `0.0.0.0/0` to the internet gateway.*

<br>

![Private route table](images/07-route-private.png)

*`lab2-private-rt`: local route and the S3 prefix list to the gateway endpoint. No internet route.*

<br>

![S3 endpoint](images/08-s3-endpoint.png)

*Gateway endpoint for S3, Available, associated with `lab2-private-rt` only.*

<br>

![Security groups](images/09-security-group.png)

*`lab2-web-sg` with a single inbound SSH rule, next to `lab2-private-sg`.*

---

### Permissions

![IAM policy](images/12-iam-policy.png)

*Customer managed policy with S3 list and read access only.*

<br>

![IAM role](images/11-iam-role.png)

*`lab2-ec2-s3-read-role` for EC2 with the policy attached.*

<br>

![EC2 instances](images/13-ec2-list.png)

*Two running instances. Only the web server has a public IP.*

---

### Access tests

![Allowed tests](images/14-test-allowed.png)

*From the private server: the role name appears in the metadata, the bucket lists and `hello.txt` downloads.*

<br>

![Denied tests](images/15-test-denied.png)

*A different bucket fails with `AccessDenied` on `ListBucket`, and an upload fails with `AccessDenied` on `PutObject`.*

<br>

![Versions](images/10-s3-bucket.png)

*Versioning on: `hello.txt` has two versions after uploading a changed file.*

<br>

![Presigned URL](images/17-presigned-url.png)

*A five-minute presigned URL generated on the private server (the URL itself is redacted because it contains temporary credentials).*

---

## Production hardening

| Area | Change in production |
|---|---|
| Access path | Session Manager instead of a jump host and SSH keys, and no public IP on any server (done in Lab 6) |
| Endpoint | Restrict the endpoint policy to the one bucket, and add a bucket policy that denies access unless the request comes through the endpoint (`aws:SourceVpce`) |
| Encryption | SSE-KMS with a customer managed key, and a key policy that names the role |
| Audit | CloudTrail data events on the bucket so object reads are logged |
| Lifecycle | Lifecycle rules for old versions and a retention period suited to the data |
| Identity | IAM Identity Center with short-lived sessions instead of an IAM user, and permission boundaries for roles that developers can create |
| Guardrails | SCPs or account-level Block Public Access, and AWS Config rules for public buckets (done in Lab 6) |
| Provisioning | Terraform or CloudFormation instead of console clicks |

---

## Clean-up

Everything is deleted the same day. Order matters because AWS blocks deleting resources that still have dependents.

1. Terminate both instances and wait for Terminated.
2. Delete the endpoint `lab2-vpce-s3`.
3. Delete the subnets, detach and delete `lab2-igw`, then the route tables, security groups and `lab2-vpc`.
4. Empty and delete both buckets. With versioning on, emptying removes all versions.
5. Delete the role `lab2-ec2-s3-read-role`, then the policy `ab2-s3-read-one-bucket`.
6. Delete the key pair and the `.pem` file from the laptop.
7. Keep `admins` and `ketan-admin` for later labs.
8. Check Billing the next day.
