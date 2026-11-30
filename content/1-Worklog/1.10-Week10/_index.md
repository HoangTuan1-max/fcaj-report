---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:
- Choose the AI service for text detection and moderation.
- Verify the AWS account before building the system.
- Learn the report template.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Studied architecture diagrams from cohort projects that mentors rated well <br> - Tried the Amazon Bedrock Playground and got ThrottlingException (quota 0), so I chose Amazon Rekognition instead of Bedrock for text detection and moderation | 11/23/2026 | 11/23/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> |
| 6 | - Verified the AWS account: <br> &emsp;+ Tried Rekognition (DetectText, DetectModerationLabels) in the console <br> &emsp;+ Set up S3 → SQS event notifications: the console showed Unknown Error, the AWS CLI in CloudShell worked <br> &emsp;+ Deployed a small AWS SAM test stack and set up a 10 USD monthly AWS Budgets budget <br> - Found that the account can only use the Sydney Region (ap-southeast-2) because of an SCP, and moved the whole design to Sydney <br> - Reviewed the image-measuring algorithms (sharpness, background, product area, duplicates) in Python on synthetic images | 11/27/2026 | 11/27/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html> <br> <https://000049.awsfcaj.com/> <br> <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> |
| Sun | - Learned the Hugo report template and GitHub Pages, wrote the worklog | 11/29/2026 | 11/29/2026 | <https://github.com/thienluhoan/fcj-workshop-template> |

### Week 10 Achievements:
- Chose Amazon Rekognition instead of Bedrock for text detection and moderation.
- Verified the needed services on the account and learned it is limited to the Sydney Region.
- Looked into the Hugo report template and GitHub Pages.
