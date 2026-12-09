---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Uploading 9 photos at once when each one takes seconds to process: splitting the work with S3, SQS and Lambda, and 6 settings that are easy to get wrong

*Posted in the AWS Study Group VN community:* https://www.facebook.com/groups/awsstudygroupfcj/posts/2365704274194531/

Picture a user selecting 9 photos and uploading them at the same moment, each needing two API calls and a few seconds of processing. If the API receives the photos and processes them inside the same request, the browser has to wait, one bad photo drags the whole batch down, and many users clicking at once multiply the number of calls (and the money).

A common way to split the work: photos go straight to S3, S3 notifies an SQS queue, and Lambda takes the messages out one by one. In this post I put together, from the AWS documentation, 6 settings that are easy to get wrong when building that chain. The numbers are example settings in the Sydney Region (ap-southeast-2); the 12- and 18-minute marks in spot 3 are calculated from the example settings, not measured.

![Photo uploaded straight to S3, through SQS to Lambda, with 6 settings that are easy to get wrong](/images/3-BlogsPosted/blog2-pipeline.png)

**The flow (numbers match the diagram)**

1. The browser asks the backend for a presigned POST, sending the sign-in token.
2. The browser uploads the photo straight to S3. It never passes through the API or Lambda.
3. S3 sends an ObjectCreated event (filtered by prefix) to SQS.
4. Lambda takes messages from SQS, one at a time, with a limit on how many copies run at once.
5. Lambda reads the photo, calls the processing service and writes the result to DynamoDB.
6. The browser asks the backend for the result.
7. A message that fails more than the allowed number of times moves to the dead-letter queue (DLQ), and a CloudWatch alarm emails through SNS.

**Spot 1: photos go straight to S3, not through Lambda**

A synchronous Lambda invocation accepts at most 6 MB, and a 5 MB photo encoded as base64 is already about 7 MB. With a presigned POST the browser sends the file directly to S3 and you attach conditions to the policy: a size from 1 byte to 5 MB (content-length-range), the content type, a single key, valid for a few minutes. boto3's generate_presigned_post takes a list of Conditions that can contain ["content-length-range", min, max]. It helps to put the userId from the authenticated token in the key (uploads/{userId}/...) so the worker can check who owns the photo.

**Spot 2: why SQS sits in the middle**

A queue gives you three things for free: a buffer when many photos arrive together, retries with a counter plus a DLQ, and a knob to limit how many workers run in parallel (MaximumConcurrency). Connecting S3 to SQS has one thing to watch: when the notification configuration is saved, S3 sends a test message (s3:TestEvent) to the queue. The worker must ignore it, otherwise it is treated as a bad photo, retried several times and lands in the DLQ. The queue policy should allow only your own bucket to send messages (aws:SourceArn and aws:SourceAccount conditions).

**Spot 3: visibility timeout of 6 times the function timeout**

Think of a restaurant holding a table for 15 minutes: if the guest does not show up, the table goes to someone else. Visibility timeout works the same way. When a worker takes a message, SQS hides it for this long. If the worker has not finished when time runs out, the message reappears and another worker takes it, so the photo is processed twice.

For example, a function with a 60-second timeout gets a visibility timeout of 360 seconds. The Lambda documentation recommends at least six times the function timeout (plus MaximumBatchingWindowInSeconds if you use a batching window), and the function timeout must not exceed the visibility timeout.

The price of a big number: a failing message returns to the queue only after 360 seconds each time. If a message can be received at most n times, a broken photo stays in the system for about (n − 1) × 360 seconds before you record an error status, and about n × 360 seconds before it moves to the DLQ. With n = 3 that is about 12 and 18 minutes; with n = 5 (the value the documentation recommends, see spot 5) it is about 24 and 30 minutes.

**Spot 4: batch size and MaximumConcurrency**

If each photo is heavy to process, use batch size 1: a bad photo does not drag others down. MaximumConcurrency limits how many copies of the function a queue may invoke at once. Allowed values are 2 to 1,000 and there is no extra charge; set low, it puts a ceiling on the rate of calls to the processing API (and on spending). The documentation notes: do not set MaximumConcurrency higher than the function's reserved concurrency, and once MaximumConcurrency is set, reserved concurrency must be greater than or equal to the total maximum concurrency of all SQS event sources on the function, or Lambda may throttle your messages.

**Spot 5: when things fail**

The Lambda documentation recommends a maxReceiveCount of at least 5, so Lambda gets a few tries before the message goes to the DLQ. The worker can read the ApproximateReceiveCount attribute to know it is the last receive and write an error status before raising the error, so the user interface never hangs on "processing" forever.

The DLQ should keep messages longer than the source queue: in a standard queue the retention clock starts when the message is first sent and is not reset when it moves to the DLQ. If you later raise the batch size above 1, also enable ReportBatchItemFailures so the function returns the itemIdentifier of only the failed messages and successful ones are not processed again. The documentation advises returning batchItemFailures for a partial failure instead of raising an exception, because an exception makes the whole batch count as failed. When the whole batch fails (always the case with batch size 1), raise an exception so Lambda's Errors metric increases and the alarm fires.

**Spot 6: running twice must still be correct**

Both S3 and SQS Standard promise delivery at least once, so a photo can be processed twice. Three ways to keep the result correct:

- Write results with a conditional PutItem: only when there is no record yet, or the old one is an error, or the old one has expired.
- Name the output file after a hash of that file's own content, so two parallel runs never overwrite each other's result.
- Cache the result of the billed API by the hash of the data sent, with a TTL. DynamoDB deletes expired items late (according to the documentation, typically within a few days), so the read code treats an item whose ttl is less than or equal to now as gone.

**What to try when testing**

Upload the same photo twice to make sure the second time makes no API call. Send a deliberately broken message into the queue to watch it go through the receives, the error status, the DLQ and the alert email. Upload a file over the size limit or of the wrong type to make sure S3 rejects it. This post has no measurements under many simultaneous users; if you have tuned these settings, please share it with me.

**References:**

- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (6 MB payload): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- Amazon S3 event types and destinations (s3:TestEvent): https://docs.aws.amazon.com/AmazonS3/latest/userguide/notification-how-to-event-types-and-destinations.html
- Granting permissions to publish event notifications to a destination (queue policy): https://docs.aws.amazon.com/AmazonS3/latest/userguide/grant-destinations-permissions-to-s3.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html
- DynamoDB condition expressions: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Expressions.ConditionExpressions.html

#AWS #AWSStudyGroup #FCAJ #AmazonSQS #AWSLambda #AmazonS3 #Serverless