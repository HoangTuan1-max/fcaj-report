---
title: "Blog 1"
date: 2026-12-06
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# One Photo Costs 0.0024 USD on a Pay-Per-Call AI API: 5 Ways to Keep a Serverless Bill Small and the AWS Budgets Trap When Your Account Has Credits

Suppose you build an application where users upload photos, and every photo calls Amazon Rekognition twice (DetectText to read text, DetectModerationLabels to check content). Serverless infrastructure is almost free when nobody is around; the AI API billed per call is the big item. This post estimates the cost, shows 5 ways to keep the bill small and one AWS Budgets trap that anyone using credits can fall into.

A warning up front: the scenario is my own assumption, and every number is an estimate from AWS price lists (Sydney Region, ap-southeast-2, AWS Price List version of 11 September 2026), not a real invoice. Prices change, so check the pricing pages again before you budget for real.

![Cost of a pay-per-call AI API and 5 ways to keep the bill small](/images/3-BlogsPosted/blog1-cost.png)

## [1] Where does the money go?

- In Sydney, Rekognition costs 0.0012 USD per image (first 1 million images per month) for both DetectText and DetectModerationLabels. Every new photo calls 2 APIs, so it costs 0.0024 USD.
- 10,000 photos per month is 20,000 calls, that is 20,000 × 0.0012 = 24 USD.
- Compute is much cheaper. If each photo runs Lambda for 3 seconds with 2 GB of memory, 10,000 photos is 10,000 × 3 × 2 = 60,000 GB-seconds, 15% of the free tier of 400,000 GB-seconds per month (the free tier also includes 1 million requests per month).

Conclusion: most of the bill is the number of AI API calls, so reducing the number of calls comes first.

## [2] 5 ways to keep the bill small

### Way 1: pay once per photo (cache by hash)

Hash the exact data you send to the API with SHA-256, store the result in DynamoDB with a TTL, and reuse it when the same hash shows up. Re-running 1,000 photos already processed: without a cache it costs 1,000 × 2 × 0.0012 = 2.40 USD, with a cache close to 0. Write a test: upload the same photo twice and check that the second time makes no API call.

### Way 2: do not send the fixed copy back

If your application fixes photos (crop, pad, strip metadata) and checks them again, do not send the fixed copy to the billed API when the results of the original are still usable, such as the text in the picture and the moderation labels. Check the fixed copy with measurements that run locally. If you send it again, each photo costs 4 calls instead of 2: 10,000 photos is 48 USD instead of 24 USD (worst case, when every photo is fixed).

### Way 3: put a ceiling on the spending rate

If sign-up is open to anyone, block at several layers:
- Limit the number of photos per upload and the size of each photo.
- API Gateway throttles requests with a token bucket algorithm (rate and burst). Beyond the limit, clients get a 429 Too Many Requests error. You can set it per stage or per route.
- MaximumConcurrency on the Lambda that reads SQS: values from 2 to 1,000, with no extra charge.

A quick calculation: if each photo takes t seconds, n workers process at most n × 3,600 / t photos per hour. With t = 3 seconds (an assumption) and n = 2, that is 2,400 photos per hour, at most about 2,400 × 0.0024 ≈ 5.76 USD of API cost per hour, even under a flood of uploads. Without MaximumConcurrency the ceiling is only the account's concurrent execution quota (see Service Quotas), so the spending rate is many times higher under the same calculation.

### Way 4: data and logs expire by themselves

- S3 Lifecycle deletes temporary files after a few days. The documentation notes there may be a delay between the expiration date and the moment S3 removes the object.
- DynamoDB TTL deletes expired items late, typically within a few days. So the read code should treat an item whose ttl is less than or equal to now as gone.
- CloudWatch Logs keeps log data indefinitely by default. Set a retention period on every log group, and declare the log group in your template so Lambda does not create a default log group that never expires.

### Way 5: nothing runs when nobody uses it

Pick pay-per-use services (Lambda, SQS, DynamoDB on-demand) and avoid hourly-billed resources such as a NAT Gateway or an always-on server for a small load. When nothing is billed while nobody is around, the monthly bill falls naturally.

## [3] The AWS Budgets trap when your account has credits

Suppose your account has 200 USD of credit and you set an AWS Budgets monthly budget of 10 USD with email alerts at 50%, 80% and 100%.

According to the AWS Budgets documentation, a cost budget can include or exclude items such as credits, refunds, taxes and support charges, and "net unblended" cost is the actual cost after all discounts and credits are applied. If credits are part of what is counted, the number Budgets compares with your threshold is the cost after credits. While credits last, that is close to 0, so a 10 USD threshold is hard to reach and the alert email may not arrive until the credits run out, which is exactly when real money starts being charged.

The fix is to untick Credits under Charge types (an advanced option when you create the budget) so the budget tracks real usage cost, before credits. If your account has credits, review this setting when you create a budget.

## [4] How to read the numbers in this post

- The scenario of 10,000 photos per month and 3 seconds per photo is my assumption, not measured on a real system.
- These are estimates from price lists, not compared with Cost Explorer for a real month.
- Prices are for the Sydney Region, AWS Price List of 11 September 2026. Check again before budgeting.
- The savings (30% duplicate photos cached, sending the fixed copy again) are comparison examples, not measurements.

## [5] Conclusion

In a serverless architecture a small bill does not come from picking cheap services. It comes from not making redundant calls (cache, not re-sending the fixed copy), putting a ceiling on the rate (MaximumConcurrency, API limits), letting data expire, and not keeping anything running when it is not used. And when you have credits, make sure your alerts really count real usage cost.

How do you set up cost alerts, especially when your account still has credits? I would like to learn more.

## [6] References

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

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #CostOptimization #AmazonRekognition #AWSBudgets #Serverless