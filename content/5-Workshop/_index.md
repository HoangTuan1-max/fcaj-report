---
title: "Workshop"
date: 2026-11-30
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop: Seller Photo QC

Seller Photo QC is a serverless web app on AWS that checks product photos against Shopee's listing rules, fixes mechanical problems (ratio, product size, GPS) and re-checks the fix.

**Live demo:** <https://d3fe1ykemmnhkq.cloudfront.net/> (sign-in required; new users can create a free account on the sign-in page).

**Source code:** <https://github.com/HoangTuan1-max/seller-photo-qc> (the deployed package, with tests and an operations guide).

[Recorded demo](https://youtu.be/C3fE2VKItGI)

### 1. Prerequisites
- An AWS account on the Free plan; this account can only use the Sydney Region (ap-southeast-2).
- AWS CloudShell in Sydney (AWS SAM CLI and Python 3.13 are already there).
- An email address to receive CloudWatch alerts through SNS.
- Git access to the public source repository. Commit `fd7eccae` contains package 6m, the version running on the live demo.

### 2. Architecture and data flow
![Seller Photo QC architecture](/images/architecture.png)

Services: CloudFront and S3 (web), Cognito, API Gateway (HTTP API), three Lambda functions, S3 (images), SQS with a dead-letter queue, DynamoDB, Rekognition, CloudWatch with SNS, CloudTrail event history, IAM, Budgets, and AWS SAM with CloudFormation for deployment.

1. The seller opens the web app through CloudFront and signs in with Cognito (authorization code + PKCE).
2. The web app calls `POST /sessions`; `create_session` saves the session in DynamoDB and returns one presigned POST per image.
3. The browser uploads each image straight to S3 `uploads/` (JPEG or PNG, at most 5 MB, link valid 5 minutes).
4. S3 sends an event to SQS; SQS invokes `check_image` (one message at a time, at most 2 in parallel; after 3 failed receives the message goes to the dead-letter queue).
5. The worker reads the image and gets text and moderation results from the cache or Rekognition. It checks the photo, creates a fixed copy where possible and writes the result to DynamoDB. The API checks for duplicates once the batch is complete.
6. The web app calls `GET /sessions/{id}` and shows a Pass / Warning / Error table; `get_session` also signs 5-minute download links. The seller can rename a batch, rename or delete a photo with `PATCH` and `DELETE`.
7. CloudWatch logs, metrics and four alarms report problems by email through SNS; AWS Budgets warns when cost crosses the threshold.

### 3. Step-by-step deployment
1. Open AWS CloudShell in Sydney.
2. Clone the source, select the workshop version and run its deployment script:

```bash
git clone https://github.com/HoangTuan1-max/seller-photo-qc.git && cd seller-photo-qc && git checkout --detach fd7eccae && bash tools/run-sydney.sh
```

3. Enter the alert email when asked and confirm the deployment. The script updates the stack `spqc`, publishes the web files, prints `WebUrl` and `UserPoolId`, and runs a smoke test with a temporary Cognito user.
4. The deployment is finished when the script prints `PASS xử lý ảnh`.
5. Open the confirmation email from SNS (`spqc-alerts`) and click Confirm subscription.
6. Open `WebUrl`, choose **Tạo tài khoản miễn phí** (create a free account), verify the email code and sign in.

### 4. Testing and validation
- Create a batch with a photo whose ratio is wrong (for example `tools/sample.jpg`, 900×400). The result shows the rule that failed and its source; **Xem ảnh đã sửa** (view the fixed photo) opens a before/after view and the download button.
- Open the CloudWatch dashboard `spqc-ap-southeast-2`: alarm states, photos processed, Pass / Warning / Error rate, run time, queue and cache.
- Check the monitoring setup and the alert email from CloudShell: `python3 tools/smoke-sydney.py monitor inspect spqc` and `python3 tools/smoke-sydney.py monitor test-email spqc`.
- Test the retry path: `python3 tools/smoke-sydney.py monitor test-retry spqc` sends one synthetic message; the log shows receives 1, 2 and 3, then the message reaches the dead-letter queue.

### 5. Clean-up
After the demo, empty the two buckets and delete the stack, then remove the packaging bucket and old Lambda layer versions if they are no longer needed.

```bash
# Read the bucket names from the stack outputs, empty both buckets, then delete the stack
out() { aws cloudformation describe-stacks --stack-name spqc --region ap-southeast-2 --query "Stacks[0].Outputs[?OutputKey=='$1'].OutputValue" --output text; }
aws s3 rm "s3://$(out WebBucketName)" --recursive
aws s3 rm "s3://$(out ImagesBucketName)" --recursive
sam delete --stack-name spqc --region ap-southeast-2
```

### 6. Troubleshooting and lessons learned
- Amazon Bedrock returned a throttling error (quota 0) in this account, so text reading and moderation use Amazon Rekognition.
- The account can only use the Sydney Region (blocked elsewhere by a service control policy), so the whole design runs in ap-southeast-2.
- The S3 event to SQS failed in the console with an unknown error; the same configuration worked through the AWS CLI and now lives in the SAM template.
- A sharpness rule first flagged sharp white shirts as blurry; its thresholds were tuned with 9 real photos.
