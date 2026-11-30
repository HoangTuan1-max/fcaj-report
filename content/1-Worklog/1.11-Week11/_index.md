---
title: "Week 11 Worklog"
date: 2026-11-30
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:
- Deploy and test the system on AWS.
- Finish the report and submit.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Deployed the system to AWS with AWS SAM in CloudShell (stack spqc, Sydney Region), updating several versions in a row during the day: <br> &emsp;+ Infrastructure of CloudFront with S3, Cognito, API Gateway, 3 Lambda functions, SQS and a DLQ, DynamoDB, Rekognition, CloudWatch and SNS <br> &emsp;+ Ran the automated smoke test after each deployment <br> - Tested on the real web app: checking photos against 13 rules, fixing photos and downloading the fix, renaming a batch, renaming and deleting photos, history of earlier batches, phone layout <br> - Wrote the report sections: Proposal, Events, Self-Evaluation, Sharing and Feedback | 11/30/2026 | 11/30/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> <br> <https://hcm-rules.awsfcaj.com/instructions/workshop> |

### Week 11 Achievements:
- The Seller Photo QC system runs on AWS in the Sydney Region and can be built and removed by command.
- The web app checks photos, fixes them, renames, deletes and shows history correctly in the test batches.
- Monitoring with CloudWatch (4 alarms, one dashboard) and email alerts through SNS.
- The Proposal, Events, Self-Evaluation and Sharing sections are written in the report.
