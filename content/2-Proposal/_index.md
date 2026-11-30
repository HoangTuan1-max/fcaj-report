---
title: "Proposal"
date: 2026-11-24
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Seller Photo QC
## Checking product photos against Shopee's listing rules with AWS Serverless

### 1. Executive Summary
Seller Photo QC is a web app that helps individual sellers and small shops on Shopee check product photos before listing. A seller uploads up to 9 photos; the system measures each one against 13 rules taken from Shopee's official documents, reads the text in the image to catch phone numbers and links, then returns a Pass / Warning / Error table with the reason and the rule source. Mechanical problems such as a wrong ratio, a product that is too small or leftover GPS coordinates are fixed automatically (crop around the product, pad the borders or remove GPS) and the fix is re-checked; the seller sees before and after, then downloads the fixed photo. The seller can also rename a batch, rename or delete single photos and reopen earlier batches. The system runs fully serverless on AWS in the Sydney Region. The project is done by one person (a one-person team).

### 2. Problem Statement
*Current problem*
Shopee has mandatory rules and quality guidelines for images, but they are spread across several pages and use different numbers (for example the product must cover at least 40% of the image under the mandatory rule, while the cover-photo guide suggests 70%). Small sellers must check every photo by hand. Photo editors such as Photoroom and Canva only make photos look better and do not check the marketplace rules. Pasting photos one by one into a chatbot cannot check a batch and gives results that are not repeatable.

*Solution*
A web app that checks a batch of photos against a sourced rule set. Photos go straight from the browser to Amazon S3 using a presigned URL, S3 sends an event to Amazon SQS, AWS Lambda checks each photo, calls Amazon Rekognition to read text and moderate content, stores the fixed photo in S3 and the result in Amazon DynamoDB. AI (Rekognition) only reads text and moderates content; the rules and measurements decide whether a photo has a problem. A fix is only a suggestion the seller may choose to use.

*Benefits*
- Sellers see what is wrong and under which rule, instead of guessing.
- Results come with measurements (resolution, ratio, sharpness, product area percentage) so they are repeatable.
- Photos stay in the project's AWS account, are deleted after 1 to 7 days, and GPS coordinates are removed from fixed copies.
- Low running cost thanks to the pay-per-use model (see section 6).

### 3. Solution Architecture
The system is a serverless, event-driven architecture in one Region (ap-southeast-2, Sydney).

[TO ADD: the architecture diagram I draw myself in draw.io, put the image file in static/images/2-Proposal/ and insert it with `![Seller Photo QC architecture](/images/2-Proposal/architecture.png)`]

*AWS services used*
- *Amazon CloudFront and Amazon S3*: serve the static web; the bucket stays private and only CloudFront can read it through Origin Access Control. CloudFront adds security headers (a strict Content-Security-Policy, no framing, no referrer); both buckets block public access, use AES256 encryption and refuse non-HTTPS connections.
- *Amazon Cognito*: email sign-in with the PKCE flow; users create their own accounts.
- *Amazon API Gateway (HTTP API)*: create a session, read results, rename a batch, rename and delete single photos; validates Cognito JWTs.
- *AWS Lambda*: three functions: create session, get results (with rename, delete and fixed-photo download links) and check image (measure, fix, re-check the fix).
- *Amazon S3 (images)*: stores original photos (kept 1 day), fixed photos and small preview thumbnails (kept 7 days).
- *Amazon SQS and a dead-letter queue (DLQ)*: separates processing from the user's request; a message is received at most 3 times and then moves to the DLQ (kept 14 days), so photos that fail processing are not lost. The worker runs at most 2 copies in parallel.
- *Amazon DynamoDB*: one on-demand table with TTL to delete old data automatically.
- *Amazon Rekognition*: DetectText to read text, DetectModerationLabels to moderate content; results are cached for 7 days by the photo's SHA-256 hash so identical photos are not sent again.
- *Amazon CloudWatch and Amazon SNS*: logs, metrics, 4 alarms (worker errors, messages in the dead-letter queue, API 5xx errors, p95 run time above 20 seconds), one dashboard and email alerts. The project also has its own metrics: photos checked, Pass / Warning / Error results, Rekognition calls and cache hits.
- *AWS CloudTrail, AWS IAM, AWS Budgets*: action history, least-privilege permissions, cost alerts.
- *AWS SAM and AWS CloudFormation*: build and delete the whole infrastructure from code.

*Main flow*
1. The seller signs in through Cognito, creates a check session and picks photos.
2. The browser uploads photos straight to S3 using presigned URLs.
3. S3 sends an event to SQS; the `check_image` Lambda takes the photo and measures it against the rule set.
4. The Lambda calls Rekognition to read text and moderate content. If a photo has a ratio problem (R04), a product that is too small (R08) or leftover GPS (R12), the Lambda builds a fix in one of three ways: crop around the product (CROP), pad the borders with the background colour (PAD) or only remove GPS (CLEAN), then re-runs the checks on the fixed photo without calling Rekognition again. Other problems such as blur, overlaid text or a dark photo are not fixed automatically; they come with advice for the seller.
5. Results are saved in DynamoDB; the web reads them through the API and shows the Pass / Warning / Error table.

### 4. Technical Implementation
*Implementation phases*
1. *Learning and choosing the topic*: study core services through the FCJ labs, settle the topic and read Shopee's image rules.
2. *Planning and design*: a sourced set of 13 rules, the architecture, a cost estimate.
3. *Account and service checks*: try Rekognition, configure S3 events into SQS, try a SAM deployment.
4. *Build and deploy*: write the infrastructure and Lambdas with AWS SAM, deploy from AWS CloudShell, run end to end.
5. *Finishing*: monitoring with CloudWatch, draw the diagram, calculate cost, record the demo video, write the report.

*Technical requirements*
- Lambda uses Python 3.13; numpy and Pillow are packaged as a Lambda layer.
- The web is plain HTML and JavaScript.
- The rule set lives in `rules_shopee.json` (code, threshold, level, source) so thresholds change without editing code.
- The account can only use the Sydney Region (ap-southeast-2) because of an account policy.
- No long-term access keys in code; IAM permissions follow least privilege.

### 5. Timeline and Milestones
- *22/09 to end of 10/2026*: get to know the program, create the AWS account, study core services, settle the topic (30/10).
- *Early to mid 11/2026*: self-study Lambda, DynamoDB, CloudFront with S3, CloudWatch, Cognito; work through the Serverless lab series and AWS SAM.
- *24/11 to 26/11*: plan, rule set and architecture.
- *27/11 to 29/11*: check the account, write the first code, draw the diagram.
- *30/11*: build the system, finish the report and submit.

### 6. Budget Estimation
The figures below are estimates for demo volume; I will cross-check them with the AWS Pricing Calculator (Asia Pacific (Sydney) Region).

[TO FILL: AWS Pricing Calculator link once the estimate is built]

*Demo volume assumption*: about 30 sessions × 9 photos plus about 210 evaluation photos, roughly 500 photos, two Rekognition calls per photo, about 10 users.

| Service | Estimate per month |
| --- | --- |
| Amazon Rekognition (about 1,000 calls) | about 1 USD |
| AWS Lambda | about 0 USD (within the free level) |
| Amazon API Gateway (HTTP API) | under 0.01 USD |
| Amazon S3 | under 0.1 USD |
| DynamoDB, SQS, CloudFront, SNS, Cognito | about 0 USD |
| CloudWatch | 0 to 1 USD |
| **Total (demo month)** | **about 1 to 3 USD** |

*In real use*: with 200 shops, each checking 50 photos a month (10,000 photos), the cost is about 22 USD a month, or about 0.002 USD per photo, mostly Rekognition.

The account has 200 USD of credit valid for 3 months, enough for the project. AWS Budgets is set at 10 USD a month with email alerts at 50%, 80% and 100%.

### 7. Risk Assessment
*Risk matrix*
- Rekognition blocked or limited: high impact, low probability.
- False alarms or missed photo problems: medium impact, medium probability.
- Credit runs out or unexpected cost: medium impact, low probability.
- Not enough time because I work alone: high impact, medium probability.
- Open sign-up may be abused and cost Rekognition fees: medium impact, low probability.

*Mitigation strategies*
- Rekognition: fall back to Tesseract.js in the browser for reading text.
- False alarms: thresholds live in a config file, are tuned with a controlled test image set, and every result cites its rule source; the limits of version 1 are stated clearly.
- Cost: AWS Budgets, data deleted automatically, resources created only when needed and removed with `sam delete`.
- Time: keep it small, make it run first, polish later.
- Abuse: at most 9 photos per batch and 5 MB per photo, sign-in required, API limited to 10 requests per second (burst 20), Rekognition results cached, AWS Budgets cost alerts; if needed the pool can go back to administrator-created accounts only.
- Measurement thresholds: the sharpness threshold (R05) was tuned with 9 real photos instead of using a starting guess, and an automated test suite (179 tests) runs on my machine before each package is built.

*Contingency plan*
- Use AWS SAM to rebuild the whole system from code when needed.
- Keep the demo video in case the resources have been deleted.

### 8. Expected Outcomes
*Technical improvements*: a real web app running on AWS that checks a batch of 9 photos in about 30 seconds (a target, to be measured), with logs, metrics, alarms and email alerts, built and removed entirely by command.
*Long-term value*: the rule set is stored as data and can be extended to other marketplaces (TikTok Shop, Lazada) once official rule sources are available.
