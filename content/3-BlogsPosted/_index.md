---
title: "Blogs Posted"
date: 2026-12-06
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

This section lists and introduces the 3 blogs I wrote to share in the [AWS Study Group](https://www.facebook.com/groups/awsstudygroupfcj).

### [Blog 1 - You opened the port but still cannot reach your EC2 instance? How Security Groups and Network ACLs differ, and how to find the layer that blocks you](3.1-blog1/)
A guide to solving a real problem: you opened a port in the Security Group but still cannot reach the instance. How a Security Group (stateful, allow rules only) differs from a Network ACL (stateless, allow and deny rules evaluated by number), three common traps (ephemeral ports on the return path, rule order, a missing route or public IP) and how to find the blocking layer with Reachability Analyzer and VPC Flow Logs.

### [Blog 2 - Uploading 9 photos at once when each one takes seconds to process: splitting the work with S3, SQS and Lambda, and 6 settings that are easy to get wrong](3.2-blog2/)
A guide to solving a real problem: uploading files straight to S3 with a presigned POST, processing them in the background with SQS and Lambda, and 6 settings that are easy to get wrong (size limit, the S3-to-SQS notification, visibility timeout, MaximumConcurrency, DLQ, duplicate processing).

### [Blog 3 - ID token or access token? Does API Gateway tell the two Cognito tokens apart on its own?](3.3-blog3/)
A guide to solving a real problem: Cognito returns an ID token and an access token, what the HTTP API JWT authorizer checks and whether it tells the two apart, plus 3 ways to make the API accept only access tokens (route scopes, a token_use check in code) and how to test it yourself.
