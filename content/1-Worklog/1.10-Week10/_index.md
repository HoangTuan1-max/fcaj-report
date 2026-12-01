---
title: "Week 10 Worklog"
date: 2026-11-23
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:
- Choose the AI service for text detection and moderation.
- Write the project plan, rule set and architecture.
- Verify the AWS account before building the system.
- Start writing code.
- Learn the report template.

### Tasks to be carried out this week:
| Day | Task | Start Date | Completion Date | Reference Material |
| --- | --- | --- | --- | --- |
| 2 | - Studied architecture diagrams from cohort projects that mentors rated well <br> - Tried the Amazon Bedrock Playground and got ThrottlingException (quota 0), so I chose Amazon Rekognition instead of Bedrock for text detection and moderation | 11/23/2026 | 11/23/2026 | <https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html> <br> <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> |
| 3 | - Wrote the project plan: problem, scope, serverless architecture, cost estimate, schedule <br> - Read Shopee's listing rules and Shopee Uni image articles and turned them into 13 sourced checks (resolution, aspect ratio, sharpness, background, product area, phone numbers and links in the image…) <br> - Read the FCAJ submission rules and scoring rubric | 11/24/2026 | 11/26/2026 | <https://help.shopee.vn/portal/4/article/77246> <br> <https://banhang.shopee.vn/edu/article/238> <br> <https://hcm-rules.awsfcaj.com/> |
| 6 | - Verified the AWS account: <br> &emsp;+ Tried Rekognition (DetectText, DetectModerationLabels) in the console <br> &emsp;+ Set up S3 → SQS event notifications: the console showed Unknown Error, the AWS CLI in CloudShell worked <br> &emsp;+ Deployed a small AWS SAM test stack and set up a 10 USD monthly AWS Budgets budget <br> - Found that the account can only use the Sydney Region (ap-southeast-2) because of an SCP, and moved the whole design to Sydney <br> - Reviewed the image-measuring algorithms (sharpness, background, product area, duplicates) in Python on synthetic images | 11/27/2026 | 11/27/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/text-detection.html> <br> <https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html> <br> <https://000049.awsfcaj.com/> <br> <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> |
| 7 | - Drew a reference architecture diagram in draw.io with AWS Architecture Icons, compared it with praised cohort diagrams and the five Well-Architected pillars <br> - Updated the project plan to version 1.10 | 11/28/2026 | 11/28/2026 | <https://aws.amazon.com/architecture/icons/> <br> <https://docs.aws.amazon.com/wellarchitected/latest/framework/welcome.html> |
| Sun | - Wrote the first slice of the system with AWS SAM: image bucket, SQS with a DLQ, a Lambda layer with numpy and Pillow, the check_image function calling DetectText <br> - Learned the Hugo report template and GitHub Pages, wrote the worklog | 11/29/2026 | 11/29/2026 | <https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html> <br> <https://github.com/thienluhoan/fcj-workshop-template> |

### Week 10 Achievements:
- Chose Amazon Rekognition instead of Bedrock for text detection and moderation.
- Have a project plan, 13 sourced rules and a reference architecture diagram.
- Verified the needed services on the account and learned it is limited to the Sydney Region.
- Have code for the first part of the system.
- Looked into the Hugo report template and GitHub Pages.
