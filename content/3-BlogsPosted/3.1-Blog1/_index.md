---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# How cheap is serverless? Each Rekognition photo costs 0.0024 USD, and the AWS Budgets trap when your account has credits

Many people think serverless means a small bill because you "pay only for what you use". But with an AI API that bills per call, the money is in the number of calls, not in Lambda or S3. In this post I put together, from the price list and the AWS documentation, what one photo costs, 5 ways to keep the bill small, and one AWS Budgets trap when an account has credits.

A word up front: the examples below are assumptions, and the numbers are calculated from the price list (Amazon Rekognition in the Sydney Region, AWS Price List version of 11 September 2026), not from a real invoice. Prices change, so please check the pricing page again.

![Cost of a pay-per-call AI API and 5 ways to keep the bill small](/images/3-BlogsPosted/blog1-cost.png)

**Where does the money go?**

Rekognition in Sydney charges 0.0012 USD per image for each API (first 1 million images per month). Suppose every photo calls two APIs: DetectText to read the text in the picture and DetectModerationLabels to check the content. So one photo costs 0.0024 USD. It sounds tiny, but 10,000 photos a month is 20,000 calls, which is 24 USD.

And Lambda? Say each photo runs for 3 seconds with 2 GB of memory: 10,000 photos is 60,000 GB-seconds, only 15% of the free tier (400,000 GB-seconds per month). So the most useful thing to do is to reduce the number of API calls.

**5 ways to keep the bill small**

**1. Pay once per photo**

Hash exactly the data you send to the API with SHA-256, store the result in DynamoDB with a TTL, and reuse it when the same hash shows up. Re-running 1,000 photos already processed: without a cache it costs 1,000 × 2 × 0.0012 = 2.40 USD, with a cache close to 0. If 3 out of every 10 photos are duplicates, 10,000 photos cost only 70% × 24 = 16.80 USD.

**2. Do not send the fixed copy back**

If you crop or adjust a photo and check it again, the text in the picture and the moderation labels still belong to the original photo, so reuse the old results. Sending the fixed copy to the API again turns every photo into 4 calls: 10,000 photos would be 48 USD instead of 24 USD (worst case).

**3. Put a ceiling on the spending rate**

If anyone can sign up, allow for someone (or a buggy loop) uploading non-stop. There are a few layers: limit the number and size of photos per upload; limit the request rate in API Gateway (beyond it clients get a 429 error); and for a Lambda that reads SQS, set MaximumConcurrency (2 to 1,000, no extra charge).

For example, with 2 and 3 seconds per photo, you process at most 2 × 3,600 / 3 = 2,400 photos per hour, about 5.76 USD per hour, even under a flood of uploads. Without it the ceiling is only the account's concurrent execution quota.

**4. Let data and logs expire**

Use S3 Lifecycle to delete temporary files after a few days, DynamoDB TTL to delete old results, and set a retention period on CloudWatch Logs because logs are kept indefinitely by default. Two notes from the documentation: S3 may delete late after the expiration date, and DynamoDB deletes expired items typically within a few days, so the read code must treat an expired item as gone.

**5. Nothing runs when nobody uses it**

Lambda, SQS and DynamoDB bill by usage. A server that runs 24/7 bills by the hour even when nobody calls it.

**The AWS Budgets trap when your account has credits**

Suppose your account has 200 USD of credit and you set an AWS Budgets monthly budget of 10 USD with email alerts at 50%, 80% and 100%. According to the AWS Budgets documentation, a cost budget can include or exclude credits, and "net unblended" cost is the cost after all discounts and credits are applied. If credits are counted, the number Budgets compares with your threshold is the cost after credits. While credits last that is close to 0, so a 10 USD threshold is hard to reach and the alert email may not arrive until the credits run out, which is exactly when real money starts being charged.

The fix: untick Credits under Charge types (an advanced option when you create the budget) so the budget tracks real usage cost, before credits.

**Being straight about the numbers**

Every number here is an assumed example for comparison (10,000 photos, 3 seconds per photo, 30% duplicates, sending the fixed copy again), and I have not compared them with a real invoice. If you see a number that looks off, or you know a way to keep an AI API bill even smaller, please tell me.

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