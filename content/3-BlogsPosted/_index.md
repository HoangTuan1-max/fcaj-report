---
title: "Blogs Posted"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

During my internship I wrote 3 blog posts to share in the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1](3.1-blog1/)
&emsp;**Title:** One Photo Costs 0.0024 USD on a Pay-Per-Call AI API: 5 Ways to Keep a Serverless Bill Small and the AWS Budgets Trap When Your Account Has Credits

&emsp;**Type:** Cost optimization strategy on AWS

&emsp;**Summary:** The cost of a pay-per-call AI API (for example Rekognition): what 10,000 photos cost, 5 ways to keep the bill small (cache, no re-sending of fixed copies, a spending-rate ceiling, expiring data, nothing running 24/7) and the AWS Budgets trap when an account has credits.

### [Blog 2](3.2-blog2/)
&emsp;**Title:** Users Upload Photos in Bursts and Each One Needs Heavy Processing? Upload Straight to S3 with a Presigned POST, Process in the Background with SQS and Lambda, and 6 Settings That Are Easy to Get Wrong

&emsp;**Type:** Guide to solving a real problem

&emsp;**Summary:** Uploading files straight to S3 with a presigned POST and processing them in the background with SQS and Lambda: 6 settings that are easy to get wrong (size limit, visibility timeout, MaximumConcurrency, DLQ, duplicate processing).

### [Blog 3](3.3-blog3/)
&emsp;**Title:** Does API Gateway Tell Cognito ID Tokens and Access Tokens Apart? What the HTTP API JWT Authorizer Checks and Who Blocks the Wrong Token

&emsp;**Type:** Guide to solving a real problem

&emsp;**Summary:** Cognito returns an ID token and an access token; what the HTTP API JWT authorizer checks, whether it tells the two apart, and 3 ways to make the API accept only access tokens (route scopes, a token_use check in code).

