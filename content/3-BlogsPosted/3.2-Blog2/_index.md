---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Uploading 9 photos at once when each one takes seconds to process: how I split the work with S3, SQS and Lambda, and 6 settings that are easy to get wrong

Picture a user selecting 9 photos and uploading them at the same moment. Each photo needs two API calls and a few seconds of processing. If the API receives the photos and processes them inside the same request, the browser has to wait, one bad photo drags the whole batch down, and many users clicking at once multiply the number of calls (and the money).

In my FCAJ workshop I split the job into three steps: photos go straight to S3, S3 notifies an SQS queue, and Lambda takes the messages out one by one. This post walks through the 6 settings I had to choose while building it, with the reasons from the AWS documentation. The example numbers are the configuration I used in the Sydney Region (ap-southeast-2). The 12- and 18-minute marks in spot 3 are calculated from the configuration, not measured.

![Photo uploaded straight to S3, through SQS to Lambda, with 6 settings that are easy to get wrong](/images/3-BlogsPosted/blog2-pipeline.png)

**The flow (numbers match the diagram)**

1. The browser asks the backend for a presigned POST, sending the sign-in token.
2. The browser uploads the photo straight to S3. It never passes through the API or Lambda.
3. S3 sends an ObjectCreated event (filtered by prefix) to SQS.
4. A Lambda worker takes messages from SQS, one at a time, at most 2 copies running at once.
5. The worker reads the photo, calls the processing service (Rekognition in my workshop) and writes the result to DynamoDB.
6. The browser asks the backend for the result.
7. A message that fails more than the allowed number of times moves to the dead-letter queue (DLQ), and a CloudWatch alarm emails through SNS.

**Spot 1: photos go straight to S3, not through Lambda**

Sending photos through Lambda sounds neat, but a synchronous Lambda invocation accepts at most 6 MB, and a 5 MB photo encoded as base64 is already about 7 MB. So I use a presigned POST: the browser sends the file directly to S3 and I attach conditions to the policy. A size from 1 byte to 5 MB (content-length-range), the content type (JPEG or PNG), a single key, valid for 300 seconds.

The key looks like uploads/{userId}/{sessionId}/{imageId}.jpg, with userId taken from the authenticated token, so the worker can check who owns the session. The content-length-range condition is the reason I chose POST: boto3's generate_presigned_post takes a list of Conditions that can contain ["content-length-range", min, max].

**Spot 2: why SQS sits in the middle**

I wanted three things a queue gives for free: a buffer when many photos arrive together, retries with a counter plus a DLQ, and a knob to limit how many workers run in parallel (MaximumConcurrency). Connecting S3 to SQS has two snags.

First, when the notification configuration is saved, S3 sends a test message (s3:TestEvent) to the queue. The worker must ignore it, otherwise it is treated as a bad photo, retried several times and lands in the DLQ.

Second, on 27 November I created the S3 → SQS notification in the console and got an "Unknown Error". The same configuration worked through the AWS CLI in CloudShell, so I put it in the AWS SAM template. The queue policy allows only my own bucket to send messages (aws:SourceArn and aws:SourceAccount conditions).

**Spot 3: visibility timeout of 6 times the function timeout**

Think of a restaurant holding a table for 15 minutes: if the guest does not show up, the table goes to someone else. Visibility timeout works the same way. When a worker takes a message, SQS hides it for this long. If the worker has not finished when time runs out, the message reappears and another worker takes it, so the photo is processed twice.

My function has a 60-second timeout, so I set the visibility timeout to 360 seconds. The Lambda documentation recommends at least six times the function timeout, and the function timeout must not exceed the visibility timeout.

The price of a big number: a failing message returns to the queue only after 360 seconds each time. If a message can be received at most n times, a broken photo stays in the system for about (n − 1) × 360 seconds before I record an error status, and about n × 360 seconds before it moves to the DLQ. With n = 3 that is about 12 and 18 minutes; with n = 5 (the value the documentation recommends, see spot 5) it is about 24 and 30 minutes.

**Spot 4: batch size 1 and MaximumConcurrency 2**

Each photo is fairly heavy to process (a 2048 MB function), so taking one message at a time makes sense: a bad photo does not drag others down.

MaximumConcurrency limits how many copies of the function a queue may invoke at once. Allowed values are 2 to 1,000 and there is no extra charge. I set the lowest value, 2: when someone uploads in a burst, the rate of calls to the processing API (and the rate of spending) has a ceiling. The documentation has two warnings: do not set MaximumConcurrency higher than the function's reserved concurrency, or Lambda may throttle your messages; and if you set reserved concurrency, use at least 5 to reduce the chance of throttling.

**Spot 5: when things fail**

The Lambda documentation recommends a maxReceiveCount of at least 5, so Lambda gets a few tries before the message goes to the DLQ. In my workshop I used 3. If your function can be throttled, follow the recommendation of 5.

I tell the worker that number (through a MAX_RECEIVES environment variable) so that on the last receive it writes an error status to DynamoDB and then raises the error. The user interface never hangs on "processing" forever.

The DLQ should keep messages longer than the source queue (14 days versus 1 day in mine). In a standard queue the retention clock starts when the message is first sent and is not reset when it moves to the DLQ, so the documentation recommends a longer retention on the DLQ.

I also enabled ReportBatchItemFailures: the function returns the itemIdentifier of only the failed messages so successful ones are not processed again. With batch size 1 this changes nothing today, but it is ready if I raise the batch size. When the whole batch fails I still raise an exception so Lambda's Errors metric increases and the alarm fires.

**Spot 6: running twice must still be correct**

Both S3 and SQS Standard promise delivery at least once, so a photo can be processed twice. I handle it in three places:

- I write results with a conditional PutItem: only when there is no record yet, or the old one is an error, or the old one has expired. Two duplicate runs cannot overwrite each other's result.
- The key of a fixed image contains the SHA-256 of its content, so two parallel runs never overwrite each other.
- The cache of the billed API is keyed by the hash of the data sent, with a 7-day TTL. DynamoDB deletes expired items late (according to the documentation, typically within a few days), so the read code treats an item whose ttl is less than or equal to now as gone.

**How I test it**

After every deploy, my smoke test has a case that uploads the same photo twice, to make sure the second time makes no API call.

For the failure path, the workshop has a dedicated test-retry command. It sends one deliberately broken message (missing the Records field) into the queue so the worker fails right away. I look in the log for the failure lines at receives 1, 2 and 3, then wait for the DLQ alarm. The project documentation says this usually takes about 18 minutes, which matches the calculation in spot 3.

I have not tried uploading a file over the size limit or of the wrong type to see S3 reject it, so if you try it please let me know the result. This post also has no measurements under many simultaneous users, and the 60-second timeout is a configuration value I set for photos up to 5 MB, not a measured processing time.

If you have experience tuning these settings, please share it with me.

**What I read:**

- The First Cloud Journey lab, Getting Started with AWS CloudShell: https://000049.awsfcaj.com/
- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (6 MB payload): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (test message, at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

#AWS #AWSStudyGroup #FCAJ #AmazonSQS #AWSLambda #AmazonS3 #Serverless