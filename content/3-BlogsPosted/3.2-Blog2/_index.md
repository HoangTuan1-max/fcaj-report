---
title: "Blog 2"
date: 2026-12-06
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Users Upload Photos in Bursts and Each One Needs Heavy Processing? Upload Straight to S3 with a Presigned POST, Process in the Background with SQS and Lambda, and 6 Settings That Are Easy to Get Wrong

Many applications let users upload photos or documents and only then process them: compress, create thumbnails, scan content, call an AI API billed per call. Three familiar approaches tend to break: sending the file through the API or Lambda, processing it while the user waits, and letting everything run in parallel without limits.

This post compiles from the official AWS documentation the model "upload straight to S3, S3 notifies SQS, Lambda processes" and 6 settings that are easy to get wrong. The example numbers are the configuration I used in my FCAJ workshop in the Sydney Region (ap-southeast-2). The 12- and 18-minute marks in Decision 3 are calculated from the configuration, not measured.

![Photo uploaded straight to S3, through SQS to Lambda, with the 6 settings](/images/3-BlogsPosted/blog2-pipeline.png)

## [1] The flow (numbers match the diagram)

1. The browser asks the backend (API Gateway and Lambda) for a presigned POST, sending the sign-in token. The backend creates a session and returns the URL and form fields.
2. The browser uploads the file straight to S3. The file never passes through the API or Lambda.
3. S3 sends an ObjectCreated event (filtered by prefix) to an SQS queue.
4. A Lambda worker receives messages from SQS through an event source mapping, with a limited batch size and a limited number of copies running at once.
5. The worker reads the file from S3, calls a processing service (for example an AI API billed per call) and writes the result to DynamoDB.
6. The browser asks the backend for the result.
7. A message that fails more than the maximum number of receives moves to the dead-letter queue (DLQ); a CloudWatch alarm emails through SNS.

## [2] The 6 settings

### Decision 1: upload straight to S3 with a presigned POST

Sending files through Lambda does not work: a synchronous Lambda invocation accepts at most 6 MB, and a 5 MB photo encoded as base64 is already about 7 MB. With a presigned POST the browser sends the file directly to S3 and you attach conditions to the policy:

- A size range, for example 1 byte to 5 MB (content-length-range).
- The content type (JPEG or PNG).
- A single key, valid for a short time (for example 300 seconds).
- A key shaped like uploads/{userId}/{sessionId}/{fileId}.jpg, with userId taken from the authenticated token, so the worker can check who owns the session.

The content-length-range condition is the reason to choose POST. boto3's generate_presigned_post takes a list of Conditions that can contain ["content-length-range", min, max].

### Decision 2: S3 → SQS → Lambda, not S3 → Lambda

A queue gives you three things for free: a buffer when many files arrive together; retries with a counter plus a DLQ; and a knob to limit how many workers run in parallel (MaximumConcurrency on the event source mapping).

Connecting S3 to SQS has two snags:

- When the notification configuration is saved, S3 sends a test message (s3:TestEvent) to the queue. The worker must ignore it; otherwise it is treated as a bad file, retried several times and lands in the DLQ.
- The queue policy should allow only your own bucket to send messages (aws:SourceArn and aws:SourceAccount conditions). I once created the S3 → SQS notification in the console and got an "unknown error"; the same configuration worked through the AWS CLI, so I put it in the IaC template.

### Decision 3: visibility timeout of 6 times the function timeout

For example, if the function timeout is 60 seconds, set the queue's visibility timeout to 360 seconds. The Lambda documentation recommends a visibility timeout of at least six times the function timeout, and the function timeout must not exceed the visibility timeout. If it is shorter, the message becomes visible again while the function is still working and the file is processed twice.

The price of a big number: a failing message returns to the queue only after 360 seconds each time. If a message can be received at most n times, a broken file stays in the system for about (n − 1) × 360 seconds before you record an error status, and about n × 360 seconds before it moves to the DLQ. With n = 3 that is about 12 and 18 minutes; with n = 5 (the value the documentation recommends, see Decision 5) it is about 24 and 30 minutes.

### Decision 4: batch size and MaximumConcurrency

If each file is heavy to process, use batch size 1 so one bad file does not drag others down.

MaximumConcurrency limits how many copies of the function a queue may invoke at once. Allowed values are 2 to 1,000 and there is no extra charge. Setting it low puts a ceiling on both load and money: when someone uploads in a burst, the rate of calls to the processing API (and the rate of spending, if the API is billed per call) cannot exceed that ceiling. Two warnings from the documentation: do not set MaximumConcurrency higher than the function's reserved concurrency, or Lambda may throttle your messages; and if you set reserved concurrency, use at least 5 to reduce the chance of throttling.

### Decision 5: the failure path

- maxReceiveCount with a DLQ. The Lambda documentation recommends at least 5, so Lambda gets a few tries before the message goes to the DLQ. In my workshop I used 3; if your function can be throttled, follow the recommendation of 5. Tell the worker that number (for example through a MAX_RECEIVES environment variable) so that on the last receive it writes an error status to DynamoDB and then raises the error. The user interface never hangs on "processing" forever.
- Keep the DLQ longer than the source queue (for example 14 days versus 1 day). In a standard queue the retention clock starts when the message is first sent and is not reset when it moves to the DLQ; the documentation recommends a longer retention on the DLQ than on the source queue.
- Enable ReportBatchItemFailures: the function returns the itemIdentifier of only the failed messages so successful ones are not processed again. With batch size 1 this changes nothing today, but it is ready if you raise the batch size. When the whole batch fails, still raise an exception so Lambda's Errors metric increases and the alarm fires.
- Set alarms for "DLQ has messages" and "function errors".

### Decision 6: survive duplicate processing

Both S3 and SQS Standard promise delivery at least once, so a file can be processed twice.

- Write results with a conditional PutItem: only when there is no record yet, or the old one is an error, or the old one has expired. Two duplicate runs cannot overwrite each other's result.
- Name output files by the hash of their content, so two parallel runs never overwrite each other.
- Cache the result of the billed API keyed by the hash of the data sent, with a TTL. DynamoDB deletes expired items late (according to the documentation, typically within a few days), so the read code must treat an item whose ttl is less than or equal to the current time as gone.

## [3] How I recommend testing it

- Upload the same file twice and check whether you get a duplicate write or two billed API calls.
- Make the worker fail on purpose to watch the message go through the receives, the error status, the DLQ and the alert email.
- Try a file over the size limit or of the wrong type to make sure S3 rejects it.
- Measure the real processing time per file and tune the function timeout; do not keep a "generous guess" forever.

What visibility timeout and MaximumConcurrency do you use on your queues, and what do you base them on? I would like to hear more so I can adjust mine.

## [4] References

- Using Lambda with Amazon SQS: https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html
- Configuring queue and batch settings for SQS event sources (visibility timeout): https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html
- Configuring scaling behavior and maximum concurrency: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-scaling.html
- Handling errors, partial batch response: https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-errorhandling.html
- Lambda quotas (6 MB payload): https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html
- Amazon SQS dead-letter queues (retention): https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- Amazon S3 event notifications (test message, at-least-once): https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.html
- boto3 generate_presigned_post: https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/s3/client/generate_presigned_post.html
- DynamoDB Time to Live: https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonSQS #AWSLambda #AmazonS3 #Serverless #EventDriven