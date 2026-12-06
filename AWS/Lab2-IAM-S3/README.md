# AWS Lab 2: IAM and S3 (private server reads one bucket with no keys)

A hands-on lab built from scratch in the AWS Console. A server in a **private subnet** reads files from **one S3 bucket** using an **IAM role**, with no access keys stored on it.

Region: **Mumbai (ap-south-1)**.

![Architecture](Screenshots/00-architecture.png)

## What this lab proves

- A server gets AWS access from an IAM **role**, not from stored keys. The role gives it short-lived credentials.
- The role allows exactly two things: list one bucket and read its files. Everything else is denied.
- A second server in the same VPC with **no role** gets nothing, even though the network lets it reach S3.
- The private server has no internet route. It reaches S3 only through a free **S3 gateway endpoint**, so no NAT Gateway is needed.

## What you build

| Piece | Name used |
| --- | --- |
| IAM group and user | `admins`, `ketan-admin` |
| VPC | `lab2-vpc` (`10.0.0.0/16`) |
| Subnets | `lab2-public-subnet` (`10.0.1.0/24`), `lab2-private-subnet` (`10.0.2.0/24`) |
| Internet Gateway | `lab2-igw` |
| Route tables | `lab2-public-rt`, `lab2-private-rt` |
| S3 gateway endpoint | `lab2-vpce-s3` |
| Key pair | `lab2-key` |
| Security groups | `lab2-web-sg`, `lab2-private-sg` |
| Buckets | `ketan-lab-2-<account-id>-ap-south-1-an` (with `hello.txt`) and `ketan-lab2-other-...` (empty, for the denied test) |
| IAM policy and role | `ab2-s3-read-one-bucket`, `lab2-ec2-s3-read-role` |
| Servers | `lab2-web-server`, `lab2-private-server` |

> Note: the policy was typed as `ab2-s3-read-one-bucket` in my console (a typo for `lab2-`). The screenshots show that name, so this README uses it. Use `lab2-s3-read-one-bucket` if you repeat the lab.

Use any names you like, but keep them consistent. Cost: no NAT Gateway and no Elastic IP, so only the two small servers cost money while running.

---

## Step 1. IAM group and user

Root MFA is already on. Work as root only for this step.

1. IAM, **User groups**, **Create group**. Name `admins`, attach `AdministratorAccess`.
2. **Users**, **Create user**. Name `ketan-admin`, tick **Provide user access to the AWS Management Console**, **I want to create an IAM user**, set a password.
3. Add the user to `admins`. Do not create access keys.
4. Open the user, **Security credentials**, **Assign MFA device**, **Authenticator app**.
5. Sign out of root and sign in as `ketan-admin`. Choose region **Asia Pacific (Mumbai)**. Do all later steps as this user.

![IAM group](Screenshots/01-iam-group.png)

![IAM user](Screenshots/02-iam-user.png)

## Step 2. Key pair

EC2, **Key pairs**, **Create key pair**. Name `lab2-key`, RSA, `.pem`. On Ubuntu:

```bash
cp /mnt/c/Users/<windows-user>/Downloads/lab2-key.pem ~/.ssh/
chmod 400 ~/.ssh/lab2-key.pem
```

Never commit the `.pem` file.

## Step 3. VPC, subnets, Internet Gateway, route tables 
(Refer Lab 1 for VPC creation in case of issues - https://github.com/ketankokitkar/devops-lab/tree/main/AWS/VPC-EC2-Lab)

**VPC.** VPC console, **Create VPC**, choose **VPC only**. Name `lab2-vpc`, IPv4 CIDR `10.0.0.0/16`, no IPv6, tenancy Default. Create.

![VPC](Screenshots/03-vpc.png)

**Subnets.** **Subnets**, **Create subnet**, VPC `lab2-vpc`. Add two subnets in `ap-south-1a`:

| Name | IPv4 CIDR |
| --- | --- |
| `lab2-public-subnet` | `10.0.1.0/24` |
| `lab2-private-subnet` | `10.0.2.0/24` |

![Subnets](Screenshots/04-subnets.png)

**Internet Gateway.** **Internet gateways**, **Create internet gateway**, name `lab2-igw`. Then **Actions**, **Attach to VPC**, choose `lab2-vpc`.

![Internet Gateway](Screenshots/05-internet-gateway.png)

**Route tables.** **Route tables**, **Create route table**, VPC `lab2-vpc`. Create two: `lab2-public-rt` and `lab2-private-rt`.

- `lab2-public-rt`: **Routes**, **Edit routes**, add destination `0.0.0.0/0`, target **Internet Gateway** `lab2-igw`. Then **Subnet associations**, **Edit**, tick `lab2-public-subnet`.
- `lab2-private-rt`: **Subnet associations**, **Edit**, tick `lab2-private-subnet`. Add no internet route. It keeps only the `local` route for now.

Result:

| Route table | Associated subnet | Routes |
| --- | --- | --- |
| `lab2-public-rt` | `lab2-public-subnet` | `10.0.0.0/16` to `local`, `0.0.0.0/0` to `igw-...` (`lab2-igw`) |
| `lab2-private-rt` | `lab2-private-subnet` | `10.0.0.0/16` to `local`, `pl-...` (S3 prefix list) to `vpce-...` (added in Step 4) |

The VPC also has an unused **main** route table (created automatically, no subnets, only `local`). Leave it alone.

![Public route table](Screenshots/06-route-public.png)

## Step 4. S3 gateway endpoint

**Endpoints**, **Create endpoint**.

1. Name `lab2-vpce-s3`. Type **AWS services**.
2. Search `s3` and select `com.amazonaws.ap-south-1.s3` with type **Gateway** (not Interface).
3. VPC `lab2-vpc`. Route tables: tick **only** `lab2-private-rt`.
4. Policy: **Full access**. Create endpoint.

![S3 endpoint](Screenshots/08-s3-endpoint.png)

The endpoint is attached to `lab2-private-rt` only. AWS adds the route for you. Open `lab2-private-rt` and check **Routes**. It now has the `local` route and a second route with destination `pl-...` and target `vpce-...`.

![Private route table](Screenshots/07-route-private.png)

## Step 5. Security groups

EC2, **Security Groups**, **Create security group**, VPC `lab2-vpc`.

| | `lab2-web-sg` | `lab2-private-sg` |
| --- | --- | --- |
| Inbound rule | SSH, TCP 22, source **My IP** | SSH, TCP 22, source **Custom**, then pick `lab2-web-sg` |

Create the web group first, because the private group refers to it.

![Security groups](Screenshots/09-security-group.png)

## Step 6. S3 bucket and test file

1. On your laptop:

```bash
echo "hello from lab 2" > hello.txt
```

2. S3, **Create bucket**, **General purpose**, name `ketan-lab-2`. The console adds your account ID and region, so the final name looks like `ketan-lab-2-<account-id>-ap-south-1-an`. Region `ap-south-1`. Keep **Block all public access** on. Create.
3. Open the bucket, **Upload**, add `hello.txt`.
4. Create a second, empty bucket (for example `ketan-lab-2-other`). It is used for the denied test.

Note the full name of the first bucket. It is used below as `<your-bucket-name>`.

![S3 bucket](Screenshots/10-s3-bucket.png)

## Step 7. IAM policy and role

**Policy.** IAM, **Policies**, **Create policy**, **JSON**. Replace `YOUR-BUCKET-NAME` in both places:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME"
    },
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```

Name it `ab2-s3-read-one-bucket`.

![IAM policy](Screenshots/12-iam-policy.png)

**Role.** **Roles**, **Create role**, trusted entity **AWS service**, use case **EC2**. Attach `ab2-s3-read-one-bucket`. Name `lab2-ec2-s3-read-role`.

![IAM role](Screenshots/11-iam-role.png)

## Step 8. Launch the two servers

EC2, **Launch instances**. Amazon Linux 2023, `t3.micro`, key pair `lab2-key`, VPC `lab2-vpc`.

| Setting | `lab2-web-server` | `lab2-private-server` |
| --- | --- | --- |
| Subnet | `lab2-public-subnet` | `lab2-private-subnet` |
| Auto-assign public IP | Enable | Disable |
| Security group | `lab2-web-sg` | `lab2-private-sg` |
| IAM instance profile | None | `lab2-ec2-s3-read-role` |

Result:

| Server | Subnet | Public IP | Private IP | IAM role |
| --- | --- | --- | --- | --- |
| `lab2-web-server` | `lab2-public-subnet` | auto-assigned (`65.2.177.145` in my run) | `10.0.1.x` | none |
| `lab2-private-server` | `lab2-private-subnet` | none | `10.0.2.103` in my run | `lab2-ec2-s3-read-role` |

Note the web server's public IP and the private server's private IP. Both IPs differ on every run (the public IP changes when the server is stopped and started).

![EC2 instances](Screenshots/13-ec2-list.png)

## Step 9. Connect through the web server

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/lab2-key.pem
ssh -J ec2-user@<WEB_PUBLIC_IP> ec2-user@<PRIVATE_IP>
```

`ssh-add` loads the key into the agent, so SSH uses it on every hop. Do not use `-i` with `-J`, because `-i` does not apply to the jump host.

## Step 10. Tests

### On the private server: the role works and no keys exist

```bash
export AWS_DEFAULT_REGION=ap-south-1
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 300")
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/; echo
aws configure list
ls ~/.aws
```

Expected: the role name `lab2-ec2-s3-read-role` (the policy inside it is `ab2-s3-read-one-bucket`), `iam-role` as the credential source, and `ls ~/.aws` says no such directory.

### Allowed: read the bucket

```bash
BUCKET=<your-bucket-name>
aws s3 ls s3://$BUCKET
aws s3 cp s3://$BUCKET/hello.txt .
cat hello.txt
```

![Allowed tests](Screenshots/14-test-allowed.png)

### Denied: everything else

```bash
aws s3 ls
aws s3 ls s3://<other-bucket-name>
echo test > up.txt
aws s3 cp up.txt s3://$BUCKET/up.txt
```

Each command ends with `AccessDenied`: the role cannot list all buckets, cannot read another bucket, and cannot upload.

![Denied tests](Screenshots/15-test-denied.png)

### On the web server: no role, no access

```bash
ssh ec2-user@<WEB_PUBLIC_IP>
export AWS_DEFAULT_REGION=ap-south-1
aws s3 ls s3://<your-bucket-name>
```

Expected: `Unable to locate credentials`.

<!-- add screenshots/16-test-web-server.png after retaking, then uncomment -->
<!-- ![Web server test](screenshots/16-test-web-server.png) -->

### Extra S3 practice

- **Versioning.** Enable it on the bucket, upload a changed `hello.txt`, and turn on **List versions** to see both copies.
- **Lifecycle rule.** Look at the options in **Management**, **Create lifecycle rule** (move to Standard-IA after 30 days, expire after 365). Saving is optional.
- **Block Public Access.** Saving a bucket policy with `"Principal": "*"` is refused, because Block Public Access is on.
- **Presigned URL.** On the private server, create a temporary link to one private file and open it in a browser. It stops working after the time you set.

```bash
aws s3 presign s3://$BUCKET/hello.txt --expires-in 300
```

![Presigned URL](Screenshots/17-presigned-url.png)

---

## Problems I hit and how I fixed them

| Problem | Cause | Fix |
| --- | --- | --- |
| `Permission denied` with `ssh -i ... -J ...` | `-i` applies only to the last server, not the jump host | `ssh-add` the key and use `ssh -J` without `-i` |
| `Permission denied` when running `ssh` from the web server to the private server | The `.pem` is only on my laptop, not on the web server | Always jump from the laptop with `-J`. Never copy the `.pem` to a server |
| `ls` worked but `cp` was denied | Policy needs `s3:GetObject` on `bucket/*`, not only on the bucket | Add the second statement with `/*` |
| Upload from the private server denied | The role is read-only on purpose | This is the expected result |
| `Invalid length of parameter Key` on `presign` | The `BUCKET` variable was empty or the file name was missing | Set `BUCKET` again and include `/hello.txt` |
| Public bucket policy would not save | Block Public Access is on | Expected. Leave it on |
| Ubuntu could read the bucket | The AWS CLI on my laptop uses its own IAM user keys | Separate from the role. Keep keys private and delete them when not needed |

## Clean up

Do it in this order, the same day.

1. EC2: terminate both servers and wait until they show **Terminated**.
2. VPC: delete the endpoint `lab2-vpce-s3`.
3. VPC: delete the subnets, detach and delete `lab2-igw`, delete the route tables, security groups, and then the VPC `lab2-vpc`.
4. S3: **Empty** and then **Delete** both buckets (with versioning on, emptying removes all versions).
5. IAM: delete the role `lab2-ec2-s3-read-role`, then the policy `ab2-s3-read-one-bucket`.
6. EC2: delete the key pair `lab2-key` if you no longer need it.
7. Keep the `admins` group and `ketan-admin` for later labs.
8. Check the Billing console for anything still running.
