---
title: "Week 7 Worklog"
date: 2026-11-02
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Week 7 Objectives:
- Get a working AWS account back to keep practising.
- Self-study the services for the project's serverless architecture: Lambda, DynamoDB, CloudFront with S3.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 3 | - Lost my AWS account after Amazon's automated AI review flagged and locked it <br> &emsp;+ Recovering the old account would take longer than creating a new one, so I decided to create a new AWS account | 11/03/2026 | 11/03/2026 | – |
| Sun | - Created a new AWS account | 11/08/2026 | 11/08/2026 | <https://000001.awsfcaj.com/> |
| 4 | - Serverless and AWS Lambda: <br> &emsp;+ Serverless: AWS runs the infrastructure, no OS patching or scaling to manage; you pay per invocation <br> &emsp;+ A Lambda function runs automatically when an image lands in S3, resizes it and writes it to another bucket <br> &emsp;+ Granting the function access with an IAM policy (GetObject, PutObject, DeleteObject) on the right bucket <br> &emsp;+ A Python Lambda writing items to DynamoDB with boto3 <br> - Amazon DynamoDB: tables, items, attributes; partition keys and composite keys with a sort key; secondary indexes; eventually vs strongly consistent reads; on-demand vs provisioned capacity; query is faster and cheaper than scan <br> - Amazon CloudFront with S3: a private bucket, Allow private S3 bucket access to CloudFront (Origin Access Control), Default root object index.html; in the lab the load time dropped from 133 ms to 10 ms thanks to edge caching | 11/11/2026 | 11/16/2026 | <https://000078.awsfcaj.com/> <br> <https://000060.awsfcaj.com/> <br> <https://000094.awsfcaj.com/> |

### Week 7 Achievements:
- Have a new AWS account to keep practising.
- Understand the event-driven serverless model: S3 emits events, Lambda processes, DynamoDB stores results.
- Can design DynamoDB tables around keys and pick on-demand for small, spiky workloads.
- Know how to serve a static site through CloudFront while keeping the S3 bucket private.
