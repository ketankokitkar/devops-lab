# AWS Lab 7: Serverless Order Messaging with Fan-out, Retries and a Dead-Letter Queue (SNS, SQS, Lambda, CloudWatch)

- **Region:** ap-south-1 (Mumbai)
- **AWS services:** SNS, SQS (standard queues, dead-letter queue), Lambda, CloudWatch (Logs, alarms), IAM
- **Tools:** AWS Console, CloudShell, Python 3 with boto3
- **Provisioning:** AWS Console. Not codified as IaC (see Production hardening)

---

## Summary

Order processing should keep working when one consumer is slow or fails, and one bad message should not block the good ones. I built an event-driven order pipeline where the producer publishes once and does not wait for any consumer. An SNS topic fans each order out to two SQS queues. A Lambda function consumes one queue, and the second queue keeps an untouched copy of every order for audit. Orders that fail three times are moved to a dead-letter queue (DLQ), and a CloudWatch alarm on that queue emails me through a second SNS topic. I published five valid orders and one deliberately broken order (#99) and captured the fan-out, the retries, the DLQ and the alarm email as evidence.

---

## Architecture

![Lab 7 architecture](images/00-architecture.png)

*One publish, two queues, a Lambda consumer, a DLQ for failures and an alarm that notifies by email.*

<br>

| Layer | Component |
|---|---|
| Producer | `publish.py` (boto3) run from CloudShell, publishes JSON orders to the topic |
| Fan-out | SNS topic `lab7-orders-topic` with two SQS subscriptions |
| Processing queue | SQS `lab7-orders-queue`: visibility timeout 60 s, long polling 20 s, redrive policy with max receives 3 |
| Audit queue | SQS `lab7-audit-queue`: receives a copy of every order, no consumer |
| Failure queue | SQS `lab7-orders-dlq` |
| Consumer | Lambda `lab7-order-processor` (timeout 10 s, 128 MB), SQS trigger with batch size 1 |
| Permissions | Execution role `lab7-lambda-role` with `AWSLambdaSQSQueueExecutionRole`, queue access policy allowing the SNS topic to send |
| Alerting | CloudWatch alarm `lab7-dlq-not-empty` publishing to SNS topic `lab7-alerts` (email subscription) |
| Logs | CloudWatch log group `/aws/lambda/lab7-order-processor` |

---

## Design decisions

- **SNS in front of SQS, not direct to Lambda.** The producer publishes once and does not know who consumes. Adding another consumer means adding a subscription, not changing the producer.
- **A queue between SNS and Lambda.** The queue buffers bursts and keeps messages while the consumer is failing, so a bad deploy does not lose orders.
- **Visibility timeout (60 s) longer than the Lambda timeout (10 s).** A message being processed must stay hidden for longer than the function can run, otherwise it can be delivered twice at the same time.
- **Batch size 1.** One poison message cannot fail the other messages in the same batch. The trade-off is more invocations.
- **DLQ after 3 receives.** Three attempts absorb transient errors, and a permanently bad message stops blocking the queue after that.
- **Alarm on the DLQ depth.** The alarm fires on `ApproximateNumberOfMessagesVisible >= 1` with the Maximum statistic and treats missing data as not breaching, because an empty queue publishes no datapoint.
- **Resource policy vs identity policy kept separate.** The queue access policy lets SNS send into the queue (resource policy). The Lambda role lets the function read and delete from the queue and write logs (identity policy).
- **Default SSE-SQS encryption.** An AWS managed KMS key on a queue would block SNS from delivering into it, so the queues use the default SQS-owned key.

---

## Implementation

1. **SNS.** Created `lab7-alerts` with an email subscription (confirmed from the inbox) and `lab7-orders-topic`.
2. **Queues.** Created the DLQ first, then `lab7-orders-queue` with the DLQ attached (max receives 3), visibility timeout 60 s and receive wait time 20 s, then `lab7-audit-queue`.
3. **Subscriptions.** Subscribed both queues to `lab7-orders-topic` from the SQS console. Subscribing added the matching statement to each queue access policy automatically.
4. **IAM.** Created `lab7-lambda-role` for Lambda with `AWSLambdaSQSQueueExecutionRole`.
5. **Lambda.** Function `lab7-order-processor` that parses the SNS envelope from the SQS body, logs `processing order N`, and raises an exception for any order flagged `fail`. Timeout set to 10 s. Added the SQS trigger on `lab7-orders-queue` with batch size 1.
6. **Publish.** `publish.py` sends orders 1 to 5 and the poison order 99 to the topic.
7. **Verify.** Read the Lambda logs, polled the audit queue and the DLQ, and compared message counts.
8. **Alarm.** Created `lab7-dlq-not-empty` on the DLQ metric with an SNS action to `lab7-alerts`.

Alarm settings:

| Alarm | Metric | Statistic | Condition | Period | Missing data |
|---|---|---|---|---|---|
| `lab7-dlq-not-empty` | `AWS/SQS` `ApproximateNumberOfMessagesVisible` (QueueName `lab7-orders-dlq`) | Maximum | >= 1, 1 of 1 | 1 min | Treated as good |

---

## Issues hit and fixes

| Issue | Cause | Fix |
|---|---|---|
| Alarm stayed in Insufficient data for a long time and went straight from INSUFFICIENT_DATA to ALARM | SQS only publishes metrics for active queues, so an idle DLQ has no datapoints and the first one arrives a few minutes after the message lands | Waited and read the alarm graph and history instead of the state list. Treating missing data as good keeps the empty queue from alarming |
| Message counts looked wrong while polling a queue | A polled message is hidden for the visibility timeout and shows as in flight, so Messages available can drop to 0 | Took the counts from the Queues list after the timeout expired, and read the receive counts in the poll results |

---

## Validation

### SNS topics and alert subscription

---

![SNS topics](images/01-sns-topics.png)

*`lab7-alerts` and `lab7-orders-topic`, both standard topics.*

<br>

![Alerts subscription confirmed](images/02-alerts-subscription-confirmed.png)

*Email subscription on `lab7-alerts` in Confirmed state.*

<br>

### Queues and dead-letter queue

---

![Queues list](images/03-queues-list.png)

*Three standard queues, all encrypted with SSE-SQS.*

<br>

![Orders queue DLQ configuration](images/04-orders-queue-dlq-config.png)

*Dead-letter queue enabled on `lab7-orders-queue`, target `lab7-orders-dlq`, maximum receives 3.*

<br>

![Orders queue settings](images/05-orders-queue-settings.png)

*Default visibility timeout 1 minute, receive message wait time 20 seconds, 4 days retention.*

<br>

### Fan-out and permissions

---

![SNS subscriptions fan-out](images/06-sns-subscriptions-fanout.png)

*`lab7-orders-topic` with two SQS subscriptions (orders and audit), both Confirmed.*

<br>

![Queue access policy](images/07-queue-access-policy.png)

*Queue policy with the owner statement and the statement added by the subscription, which lets the SNS topic send messages.*

<br>

![Lambda role policies](images/08-lambda-role-policies.png)

*`lab7-lambda-role` with the AWS managed `AWSLambdaSQSQueueExecutionRole`.*

<br>

### Lambda consumer

---

![Lambda overview](images/09-lambda-overview.png)

*`lab7-order-processor` with the SQS trigger, 128 MB memory and a 10 second timeout.*

<br>

![Lambda trigger configuration](images/10-lambda-trigger-config.png)

*Trigger on `lab7-orders-queue`: enabled, batch size 1, no batch window, no on-failure destination.*

<br>

### Publish and processing

---

![Publish output](images/11-publish-output.png)

*`publish.py` sends orders 1 to 5 and the poison order 99. Each publish returns a message ID.*

<br>

![Lambda logs](images/12-lambda-logs.png)

*Order 99 raises an exception three times, one minute apart, which matches the visibility timeout.*

<br>

![Audit queue messages](images/13-audit-queue-messages.png)

*The audit queue holds every order, since nothing consumes it. The smallest message is a manual test message.*

<br>

### Failure handling and alerting

---

![DLQ poison message](images/14-dlq-poison-message.png)

*The poison message sits in `lab7-orders-dlq` after exceeding the receive limit.*

<br>

![Queue message counts](images/15-queue-message-counts.png)

*Orders queue drained (0), DLQ holds 1 and the audit queue keeps its copies.*

<br>

![DLQ alarm configuration](images/16-dlq-alarm-config.png)

*`lab7-dlq-not-empty` in alarm: `ApproximateNumberOfMessagesVisible >= 1`, Maximum, 1 minute, missing data treated as good, actions enabled.*

<br>

![Alarm in alarm state](images/17-alarm-in-alarm.png)

*Alarm graph: the metric reaches the threshold and the state bar turns red.*

<br>

![Alarm email](images/18-alarm-email.png)

*The notification delivered through `lab7-alerts`, state change INSUFFICIENT_DATA to ALARM.*

---

## Production hardening

| Area | Change in production |
|---|---|
| Failure handling | Enable partial batch response (`ReportBatchItemFailures`) so a larger batch size is safe, make the consumer idempotent because standard queues deliver at least once, and use DLQ redrive after the fix is deployed |
| Ordering and duplicates | FIFO topic and queues with message group IDs where order or deduplication matters |
| Routing | SNS subscription filter policies and raw message delivery so each consumer gets only what it needs without unwrapping the SNS envelope |
| Alarms | Add an age-of-oldest-message alarm on the main queue, route to a pager or chat tool as well as email, and use a DLQ alarm per queue |
| Encryption | Customer managed KMS key with a key policy that allows SNS and the Lambda role, in place of the default key |
| Access | Producer role with `sns:Publish` on one topic only, queue policies scoped with `aws:SourceArn`, no access keys on the producer |
| Retention | Longer retention on the DLQ than on the source queue so failed messages outlive the investigation |
| Observability | Structured JSON logs, a metric filter on error logs, X-Ray tracing and a dashboard for queue depth and function errors |
| Provisioning | Terraform or CloudFormation instead of console clicks, with the redrive policy and alarms defined as code |

---

## Clean-up

Everything is deleted the same day.

1. Delete the CloudWatch alarm `lab7-dlq-not-empty`.
2. Delete the Lambda function `lab7-order-processor` (this removes the SQS trigger) and its log group `/aws/lambda/lab7-order-processor`.
3. Delete the queues `lab7-orders-queue`, `lab7-audit-queue` and `lab7-orders-dlq`.
4. Delete the SNS topics `lab7-orders-topic` and `lab7-alerts` (their subscriptions go with them).
5. Delete the IAM role `lab7-lambda-role`.
6. Remove `publish.py` from CloudShell.
7. Check Billing the next day for leftovers.

