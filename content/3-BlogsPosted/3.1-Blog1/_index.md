---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# How cheap is serverless? Each Rekognition photo costs 0.0024 USD, and the AWS Budgets trap when your account has credits

Before running my FCAJ workshop for real, I calculated its cost in the AWS Pricing Calculator. The scenario I assumed: 200 shops, each checking 50 photos a month, so 10,000 photos. The result was about 28 USD a month: Rekognition 24 USD, CloudWatch 3.47 USD, and Lambda, S3, DynamoDB and SQS each under 1 USD.

Two things in the preparation week decided how I calculated. On 23 November I tried the Amazon Bedrock Playground and got a ThrottlingException (the account's quota was 0), so I chose Rekognition to read text and moderate photos. On 27 November I found out the account can only use the Sydney Region (the other Regions are blocked by a service policy), so every number below is a Sydney price.

So for this kind of system the money is not in the "serverless" part, it is in an AI API that bills per call. This post writes down 5 things I did to keep the number of calls from growing, and one AWS Budgets trap that anyone using an account with credits should know about.

A word up front to avoid misunderstanding: the scenario is my assumption and every number is an estimate from price lists (I checked the Rekognition price against the AWS Price List for the Sydney Region, version of 11 September 2026), not a real invoice. Prices change, so please check the pricing pages again before you calculate for your own project.

![Cost of a pay-per-call AI API and 5 ways to keep the bill small](/images/3-BlogsPosted/blog1-cost.png)

**Where does the money go?**

Rekognition in Sydney charges 0.0012 USD per image for each API (first 1 million images per month). For every new photo I call two APIs: DetectText to read the text in the picture and DetectModerationLabels to check the content. So one photo costs 0.0024 USD. It sounds tiny, but 10,000 photos is 20,000 calls, which is 24 USD.

And Lambda? Say each photo runs for 3 seconds with 2 GB of memory: 10,000 photos is 60,000 GB-seconds, only 15% of the free tier (400,000 GB-seconds per month). So I only needed to focus on one thing: reducing the number of API calls.

**5 things I did to keep the bill from growing**

**1. Pay once per photo**

Users uploading the exact same photo again is very common. I hash exactly the data sent to Rekognition with SHA-256, store the result in DynamoDB with a 7-day TTL, and reuse it when the same hash shows up.

Re-running 1,000 photos already processed: without a cache it costs 1,000 × 2 × 0.0012 = 2.40 USD, with a cache close to 0. If 3 out of every 10 photos are duplicates, 10,000 photos cost only 70% × 24 = 16.80 USD.

My automated tests have a case for this: upload the same photo twice, and the second time must not call the API.

**2. Do not send the fixed copy back**

My system fixes photos (crop, add padding, remove GPS coordinates) and checks them again. The text in the picture and the moderation labels still belong to the original photo, so I reuse the old results and check the fixed copy with measurements that run inside Lambda.

If I sent it to Rekognition again, every photo would become 4 calls: 10,000 photos would be 48 USD instead of 24 USD (worst case, when every photo is fixed).

**3. Put a ceiling on the spending rate**

Sign-up on my web app is open to anyone, so I had to allow for someone (or a buggy loop) uploading non-stop. I block at several layers: at most 9 photos per upload and 5 MB per photo; API Gateway limits requests to 10 per second (burst 20) and clients get a 429 error beyond that; the Lambda that reads SQS runs at most 2 copies at once (MaximumConcurrency 2).

A quick calculation: if each photo takes 3 seconds, 2 workers process at most 2 × 3,600 / 3 = 2,400 photos per hour, which is about 5.76 USD of Rekognition per hour, even under a flood of uploads. Without MaximumConcurrency the ceiling would only be the account's concurrent execution quota (400 on my account), so the spending rate would be much higher under the same calculation.

**4. Let data and logs expire**

Original files on S3 are deleted after 1 day, fixed copies and thumbnails after 7 days (S3 Lifecycle). DynamoDB has a 7-day TTL. CloudWatch Logs keeps logs indefinitely by default, so I set 7 days on all 3 log groups right in the template.

Two notes from the documentation: S3 may delete late after the expiration date, and DynamoDB deletes expired items typically within a few days. So the read code must treat an expired item as gone instead of waiting for it to vanish.

**5. Nothing runs when nobody uses it**

The system has no VPC, NAT Gateway or always-on server, so when nobody is around it costs almost nothing.

**The AWS Budgets trap when your account has credits**

I learned AWS Budgets from The First Cloud Journey lab in October (creating a budget from the Monthly cost budget template, setting alert thresholds and an email). On 27 November I set a monthly budget of 10 USD for the project, with email alerts at 50%, 80% and 100%. My account has 200 USD of credit (100 USD when I signed up, another 100 USD for completing 5 tasks in the account-creation lab), and that is where you need to be careful.

According to the AWS Budgets documentation, a cost budget can include or exclude credits, and "net unblended" cost is the cost after all discounts and credits are applied. If credits are counted, the number Budgets compares with your threshold is the cost after credits. While credits last that is close to 0, so a 10 USD threshold is hard to reach and the alert email may not arrive until the credits run out, which is exactly when real money starts being charged.

I unticked Credits under Charge types (an advanced option when you create the budget), so the budget tracks real usage cost, before credits. If your account has credits, review this setting when you create a budget.

**Being straight about the numbers**

The scenario of 10,000 photos and 3 seconds per photo is my assumption. The calculator also does not subtract the CloudWatch free tier, so the real bill may be closer to 25 USD. I do not have a real invoice from a month of running to compare with Cost Explorer, and the "30% duplicate photos" and "sending the fixed copy again" figures are only comparison examples.

If you see a number that looks off, or you know a way to keep the Rekognition bill even smaller, please tell me.

**What I read:**

- The First Cloud Journey lab, Getting Started with AWS Budget: https://000007.awsfcaj.com/
- Amazon Rekognition pricing: https://aws.amazon.com/rekognition/pricing/
- AWS Price List (ap-southeast-2, version of 11 Sep 2026): https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonRekognition/current/ap-southeast-2/index.json
- AWS Lambda pricing (free tier): https://aws.amazon.com/lambda/pricing/
- Lambda scaling and maximum concurrency for SQS: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Throttle requests to your HTTP API: https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html
- S3 Lifecycle, expiration and delay: https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-expire-general-considerations.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- CloudWatch Logs, log retention: https://docs.aws.amazon.com/AmazonCloudWatch/latest/logs/Working-with-log-groups-and-streams.html
- AWS Budgets, best practices (credits, net costs): https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-best-practices.html
- Creating a cost budget: https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html

#AWS #AWSStudyGroup #FCAJ #CostOptimization #AmazonRekognition #AWSBudgets