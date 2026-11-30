---
title: "Event 1"
date: 2026-10-02
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---

# Summary Report: “Fireside Chat with Dr. Werner Vogels”

### Event Objectives

- Hear Amazon's CTO and Vice President talk about cloud and AI trends in a session held in Vietnam
- Understand how AWS technology leadership thinks about system design, cost and the role of developers in the AI era

### Speakers

- **Dr. Werner Vogels** – CTO and Vice President of Amazon

### Key Highlights

Main points of the talk, taken from the public recording of the Fireside Chat.

- **DynamoDB came from a real need:** Amazon saw that most queries were simple key-value lookups, so it built a database that fits that kind of query
- **Game days:** deliberately taking a whole data center offline to test how the system tolerates failure
- **Pay for what you use** instead of paying a large amount up front
- **Renaissance developer:** engineers should be curious, think in systems, communicate well, own what they build and have broad knowledge
- **Using AI to generate code:** the user is still responsible for the result, and should not hand everything to AI
- **Choose technology by the problem:** for example, Amazon Rekognition is cheap and good enough for image recognition
- **Availability set by how critical** each function is

### Key Takeaways

- Choose technology by the problem and by cost, for example DynamoDB for key-value queries and Amazon Rekognition as "cheap and good enough" for image recognition
- When AI generates code, the user is still responsible for the result
- Design for failure and set availability by how critical each function is

### Applying to Work

- **Choose the service that is enough:** the Seller Photo QC project uses Amazon Rekognition to read text and moderate product photos
- **Design for failure:** images that fail processing go to a dead-letter queue (DLQ) so they are not lost
- **Cost by usage:** the system uses Lambda, SQS and DynamoDB on a pay-per-use model, with no always-on resources

### Event Experience

I registered for the Fireside Chat through Luma and attended it on the morning of Friday 02/10/2026 (starting at 08:30). The group photo of the event and a close-up of me in it are below.

#### Some event photos

![Group photo of all attendees of the Fireside Chat at the AWS office](/images/4-EventParticipated/event1-group.jpg)

*Group photo of the Fireside Chat.*

![Close-up of me in the group photo (middle row, black shirt, glasses)](/images/4-EventParticipated/event1-me-crop.jpg)

*Me in the group photo (zoomed in from the photo above).*
