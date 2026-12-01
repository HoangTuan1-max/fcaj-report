---
title: "Week 9 Worklog"
date: 2026-11-16
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Week 9 Objectives:
- Work through the Serverless lab series on The First Cloud Journey site to see how the services connect.
- Learn infrastructure as code with AWS SAM.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Did the front-end calling API Gateway lab: hosting the front-end on S3; a DynamoDB table with partition key, sort key and a local secondary index; 3 Lambda functions to write, list and delete data; a REST API with Lambda proxy integration; enabling CORS; testing with Postman, then the front-end <br> - Did the Deploying with AWS SAM lab: <br> &emsp;+ A short template.yaml that SAM turns into CloudFormation at deploy time <br> &emsp;+ sam build, sam validate, sam deploy; S3, DynamoDB, Lambda and API Gateway declared as code <br> &emsp;+ An image-resize function triggered by s3:ObjectCreated; local Python must match the Lambda runtime for sam build <br> - Did the SQS and SNS lab: a Standard queue receiving orders, an SNS topic emailing the admin, Lambda functions to process and manage orders <br> - Did the monitoring a serverless app lab: reading CloudWatch logs to debug Lambda, built-in metrics (invocations, duration, errors, throttles), a custom metric, an alarm to SNS, X-Ray to see how long each segment takes <br> - Noted which parts can be reused in the project | 11/16/2026 | 11/20/2026 | <https://000079.awsfcaj.com/> <br> <https://000080.awsfcaj.com/> <br> <https://000083.awsfcaj.com/> <br> <https://000085.awsfcaj.com/> |

### Week 9 Achievements:
- Understand the full flow of a serverless web app: browser → API Gateway → Lambda → DynamoDB, with images on S3.
- Can write infrastructure with SAM to build and delete the whole system with commands.
- Know how to use an SQS queue to decouple processing from requests and SNS to send notifications.
- Have notes ready for the project architecture (S3 → SQS → Lambda, CloudWatch alarms, SAM).
