# AWS Lab 6: Monitoring and Governance for a Web Tier (CloudWatch, SNS, CloudTrail, Config, Systems Manager)

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** VPC, EC2 Auto Scaling, Application Load Balancer, CloudWatch (metrics, dashboards, alarms, Logs), SNS, CloudTrail, AWS Config, Systems Manager (Session Manager, Parameter Store), IAM, AWS Budgets
- **Tools:** AWS Console, Nginx, curl
- **Provisioning:** AWS Console. Not codified as IaC (see Production hardening)

---

## Summary

A running service is only useful if I know when it breaks and can prove what changed. I built a two-instance web tier behind an Application Load Balancer and put monitoring, alerting, audit and configuration checks around it. Instances are reached through Session Manager (no SSH, no key pair), alarms notify an SNS topic that emails me, CloudTrail records every API call and AWS Config evaluates two managed rules. A monthly budget guards the cost side. I generated real 4xx and 5xx traffic to trigger the alarms and captured the alarm state, logs and emails as evidence.

> **Note:** the instances run in public subnets with public IPv4 addresses only to keep this demonstration simple. In production they belong in private subnets with the ALB as the only public entry point (see Production hardening).

---

## Architecture

![Lab 6 architecture](images/00-architecture.png)

*Traffic path and the monitoring, audit and governance services around it.*

<br>

| Layer | Component |
|---|---|
| Network | `lab6-vpc` 10.0.0.0/16, public subnets `lab6-public-1a` and `lab6-public-1b`, route table `lab6-vpc-rtb-public`, internet gateway `lab6-vpc-igw` |
| Entry | ALB `lab-alb` (HTTP 80) forwarding to target group `lab6-tg`, security group `lab6-alb-sg` |
| Compute | Auto Scaling group `lab6-asg` (min 2, desired 2, max 4) from launch template `lab6-lt`, t3.micro, Amazon Linux 2023, Nginx |
| Instance access | Role `lab6-ec2-role` with `AmazonSSMManagedInstanceCore`, `CloudWatchAgentServerPolicy` and an inline policy `lab6-read-parameter` |
| Monitoring | CloudWatch dashboard `lab6-dashboard`, log group `/lab6/web/access`, metric filter `lab6-web-4xx`, four alarms |
| Alerting | SNS topic `lab6-alerts` with a confirmed email subscription |
| Audit | CloudTrail trail `lab6-trail` (multi-region, S3 delivery) |
| Governance | AWS Config rules `restricted-ssh` and `s3-bucket-public-read-prohibited` |
| Config and cost | Parameter Store `/lab6/app/message`, budget `lab6-monthly` |

---

## Design decisions

- **Session Manager instead of SSH.** No inbound port 22 and no key pair. Access is controlled by IAM and every session is recorded in CloudTrail.
- **Instance role with least privilege.** The role can register with Systems Manager, ship logs through the CloudWatch agent, and read exactly one parameter (`/lab6/app/message`).
- **Two detection paths for the same fault.** One alarm reads the ALB metric (`HTTPCode_Target_4XX_Count`), the other reads Nginx access logs through a metric filter. The log path reacts faster, the ALB path is the source of truth for what clients saw.
- **One SNS topic for every alarm.** A single subscription point keeps routing simple, and a second channel (chat, pager) can be added later without touching the alarms.
- **Statistic chosen per metric type.** Counts use Sum, health uses Maximum, utilisation uses Average over two periods.
- **Missing data is treated as not breaching** on the ALB alarms, because the ALB publishes no datapoint when there is no traffic.
- **ELB health checks on the ASG.** An instance that fails the target group health check is replaced, not just removed from the load balancer.

---

## Implementation

1. **Budget and role.** Created budget `lab6-monthly` (US$1) with actual-cost alerts at 1%, 80% and 100%. Created `lab6-ec2-role` and the inline policy `lab6-read-parameter` scoped to one parameter.
2. **Network.** VPC `lab6-vpc`, two public subnets in different AZs, internet gateway and a public route table.
3. **Web tier.** Launch template `lab6-lt` installs Nginx and the CloudWatch agent (access log to `/lab6/web/access`) and serves `/`, `/health` and a deliberate `/error` that returns 500. ASG `lab6-asg` across both AZs with ELB health checks, target group `lab6-tg` and ALB `lab-alb`.
4. **Systems Manager.** Confirmed both instances as managed nodes, opened a shell from the console and read `/lab6/app/message` from Parameter Store using only the instance role.
5. **SNS.** Topic `lab6-alerts` with an email subscription, confirmed.
6. **Alarms and dashboard.** Four alarms, all with an SNS action, and a three-widget dashboard.
7. **Logs.** Log group `/lab6/web/access` and metric filter `lab6-web-4xx` publishing `Lab6/Web4xx`.
8. **CloudTrail.** Multi-region trail `lab6-trail` with S3 delivery, queried from Event history.
9. **Config.** Recorder on, two managed rules, a deliberate security group change (SSH from anywhere) to exercise `restricted-ssh`, and the resource timeline checked on that group.

Alarm settings:

| Alarm | Metric | Statistic | Condition | Period |
|---|---|---|---|---|
| `lab6-alb-4xx` | `HTTPCode_Target_4XX_Count` | Sum | > 2, 1 of 1 | 1 min |
| `lab6-log-4xx` | `Lab6/Web4xx` | Sum | > 0, 1 of 1 | 1 min |
| `lab6-unhealthy-hosts` | `UnHealthyHostCount` (target group `lab6-tg`) | Maximum | >= 1, 1 of 1 | 1 min |
| `lab6-cpu-high` | `CPUUtilization` (ASG `lab6-asg`) | Average | > 60, 2 of 2 | 5 min |

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| `lab6-alb-4xx` stayed OK during a 404 test | The statistic was Average on a count metric, so the value stayed near 1 per request | Changed to **Sum** and lowered the lab threshold to 2 so the test is repeatable |
| First load test did not trigger the 4xx alarms | `/error` returns 500, which is a 5xx and is not counted by `Target_4XX_Count` | Ran a second loop against an unknown path (404) next to the `/error` loop |
| Log alarm and ALB alarm react to different test traffic | The log filter pattern `" 500 "` counts 500 responses (from `/error`), while the ALB alarm counts target 4xx responses (from the unknown path) | Ran both loops, so each alarm fires from its own traffic. In production I would name each filter after what it matches and use a status-field pattern such as `[ip, id, user, ts, request, status=4*, size, ref, agent, xff]` |
| ALB metrics lagged the log alarm | ALB metrics reach CloudWatch a few minutes after the request | Waited, then verified from the alarm graph rather than the state list |

---

## Validation

**Budget and access role**

![Budget lab6-monthly](images/01-budget-settings.png)

*Budget `lab6-monthly` (US$1) with actual-cost alerts at 1%, 80% and 100%.*

<br>

![EC2 role policies](images/02-ec2-role-policies.png)

*`lab6-ec2-role`: two AWS managed policies plus the inline `lab6-read-parameter`.*

<br>

**Network and load balancer**

![VPC resource map](images/03-vpc-resources-map.png)

*VPC with two public subnets in separate AZs, one public route table and the internet gateway.*

<br>

![ALB security group](images/04-security-groups.png)

*`lab6-alb-sg`: HTTP 80 inbound, the only listener the ALB exposes.*

<br>

![ALB resource map](images/05-alb-active-resource-map.png)

*`lab-alb` is Active: HTTP:80 listener, one rule, target group `lab6-tg` with two healthy targets.*

<br>

![Target group healthy](images/06-target-group-healthy.png)

*Both targets Healthy, one per AZ.*

<br>

![ASG instances](images/07-asg-instances.png)

*`lab6-asg` at desired capacity 2 (limits 2 to 4), instances in 1a and 1b, both Healthy.*

<br>

![Site through ALB](images/08-site-via-alb.png)

*Two requests to the ALB DNS name answered by different instances (`ip-10-0-1-52` and `ip-10-0-2-171`).*

<br>

**Systems Manager**

![Fleet Manager managed nodes](images/09-fleet-manager-managed.png)

*Both instances registered as managed nodes, ping status Online.*

<br>

![Session Manager shell](images/10-session-manager-shell.png)

*Shell opened through Session Manager. Nginx and the CloudWatch agent both active, `/health` returns ok.*

<br>

![Parameter Store read](images/11-parameter-store-value.png)

*`aws ssm get-parameter` from the instance succeeds using only the instance role.*

<br>

**Alerting and dashboard**

![SNS subscription confirmed](images/12-sns-subscription-confirmed.png)

*`lab6-alerts` with the email subscription in Confirmed state.*

<br>

![CloudWatch dashboard](images/13-cloudwatch-dashboard.png)

*`lab6-dashboard`: ALB requests and 4xx errors, target health and ASG CPU as separate widgets so each has its own scale. The Target health widget shows a short dip in healthy hosts and a matching unhealthy-host spike.*

<br>

![Alarms OK](images/14-alarms-list-ok.png)

*All four alarms OK before the test.*

<br>

**Failure test**

![Load test output](images/15-curl-test-output.png)

*Ten requests to `/error` (500) and ten to an unknown path (404) through the ALB. Each alarm reacts to its own kind of traffic.*

<br>

![Alarms in alarm](images/16-alarms-in-alarm.png)

*`lab6-log-4xx` and `lab6-alb-4xx` in ALARM. The other two stay OK.*

<br>

![Alarm graph and settings](images/17-alarm-graph-threshold.png)

*`lab6-alb-4xx`: the metric crosses the threshold of 2. Settings: Sum, 1 minute, 1 of 1 datapoints, missing data treated as good.*

<br>

![Alarm emails](images/18-alarm-email.png)

*Alarm notifications delivered through SNS, with the reason for the state change in the body.*

<br>

**Logs**

![Access log lines](images/19-log-group-lines.png)

*Nginx access log in `/lab6/web/access`: the 500 lines from `/error` and 404 lines from the unknown path.*

<br>

![Metric filter](images/20-metric-filter.png)

*Metric filter `lab6-web-4xx` publishing `Lab6/Web4xx` (value 1, default 0) with `lab6-log-4xx` attached.*

<br>

**Audit and governance**

![CloudTrail trail](images/21-cloudtrail-trail.png)

*`lab6-trail`: logging on, multi-region, delivering to S3.*

<br>

![CloudTrail event history](images/22-cloudtrail-event-history.png)

*Event history: security group rule changes (`AuthorizeSecurityGroupIngress`, `RevokeSecurityGroupIngress`) and Session Manager activity, each with user, time and resource.*

<br>

![Config rules](images/23-config-rules-compliance.png)

*`restricted-ssh` and `s3-bucket-public-read-prohibited`, both Compliant.*

<br>

![ALB security group with SSH rule](images/24-alb-sg-ssh-rule-added.png)

*Deliberate test change: SSH (22) from anywhere added to `lab6-alb-sg` so `restricted-ssh` has something to evaluate, next to the HTTP 80 listener rule.*

<br>

![Config resource timeline](images/25-config-resource-timeline.png)

*Resource timeline of the ALB security group: configuration changes, the CloudTrail events behind them and the rule compliance result.*

<br>

---

## Production hardening

| Area | Change in production |
|---|---|
| Network | Instances in private subnets, ALB as the only public entry, no public IPv4 on instances. NAT gateway or VPC endpoints (SSM, CloudWatch Logs, S3) for outbound access |
| Edge | HTTPS with an ACM certificate and Route 53 (done in Lab 5), AWS WAF on the ALB, CloudFront in front to reduce latency for distant users |
| Alarms | Add 5xx and `TargetResponseTime` alarms, use composite alarms to cut noise, set thresholds from real traffic baselines, route to a paging or chat tool as well as email |
| Logs | Structured (JSON) access logs so filters match fields instead of text, retention policy on the log group |
| CloudTrail | Log file validation, SSE-KMS, delivery to CloudWatch Logs and an organisation-level trail with a separate logging account |
| Config | Enable in every region with an aggregator, add remediation actions for non-compliant rules |
| Secrets and config | Parameter Store SecureString with a KMS key, or Secrets Manager where rotation is needed |
| Session Manager | Session logging to S3 or CloudWatch Logs, IAM conditions on who can start sessions |
| Cost | Budget actions, Cost Anomaly Detection and cost allocation tags |
| Provisioning | Terraform or CloudFormation instead of console clicks, with the alarms and dashboard defined as code |

---

## Clean-up

Everything is deleted the same day. The budget is kept because it costs nothing.

1. Delete the four CloudWatch alarms and the dashboard `lab6-dashboard`.
2. Delete the Auto Scaling group `lab6-asg` and wait for the instances to terminate.
3. Delete the ALB `lab-alb` and the target group `lab6-tg`.
4. Delete the launch template `lab6-lt`.
5. Delete the log group `/lab6/web/access` (this also removes the metric filter).
6. Stop and delete the trail `lab6-trail`, then empty and delete its S3 bucket.
7. Stop the Config recorder, delete the two rules, then empty and delete the Config S3 bucket.
8. Delete the SNS topic `lab6-alerts` and the parameter `/lab6/app/message`.
9. Delete the IAM role `lab6-ec2-role` (and its instance profile).
10. Delete the security groups, route table, internet gateway, subnets and `lab6-vpc`.
11. Check Billing the next day for leftovers (public IPv4 addresses, ALB hours, S3 buckets).

