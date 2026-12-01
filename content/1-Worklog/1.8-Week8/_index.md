---
title: "Week 8 Worklog"
date: 2026-11-09
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Week 8 Objectives:
- Read about monitoring with Amazon CloudWatch and sign-in with Amazon Cognito for the project's serverless architecture.
- Self-study the services for the project's serverless architecture: Lambda, DynamoDB, CloudFront with S3.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 4 | - Serverless and AWS Lambda: <br> &emsp;+ Serverless: AWS runs the infrastructure, no OS patching or scaling to manage; you pay per invocation <br> &emsp;+ A Lambda function runs automatically when an image lands in S3, resizes it and writes it to another bucket <br> &emsp;+ Granting the function access with an IAM policy (GetObject, PutObject, DeleteObject) on the right bucket <br> &emsp;+ A Python Lambda writing items to DynamoDB with boto3 <br> - Amazon DynamoDB: tables, items, attributes; partition keys and composite keys with a sort key; secondary indexes; eventually vs strongly consistent reads; on-demand vs provisioned capacity; query is faster and cheaper than scan <br> - Amazon CloudFront with S3: a private bucket, Allow private S3 bucket access to CloudFront (Origin Access Control), Default root object index.html; in the lab the load time dropped from 133 ms to 10 ms thanks to edge caching <br> - Read the monitoring lab with Amazon CloudWatch on The First Cloud Journey site: metrics (namespaces, dimensions), log groups and streams, Logs Insights, metric filters counting error lines, alarms emailing through SNS, dashboards <br> - Read the sign-in lab with Amazon Cognito: user pools, app clients, Register, Confirm and Login functions calling Cognito to sign up, confirm the email and get JWTs | 11/11/2026 | 11/16/2026 | <https://000078.awsfcaj.com/> <br> <https://000060.awsfcaj.com/> <br> <https://000094.awsfcaj.com/> <br> <https://000008.awsfcaj.com/> <br> <https://000081.awsfcaj.com/> |

### Week 8 Achievements:
- Understand the event-driven serverless model: S3 emits events, Lambda processes, DynamoDB stores results.
- Can design DynamoDB tables around keys and pick on-demand for small, spiky workloads.
- Know how to serve a static site through CloudFront while keeping the S3 bucket private.
- Understand how logs, metrics, alarms and email alerts work together; know that Cognito issues JWTs to protect an API.
- Can see how the services I read about combine into the architecture of the photo-checking project.
