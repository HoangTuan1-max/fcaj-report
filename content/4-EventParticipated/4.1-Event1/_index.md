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
- [TO FILL: host or other guests, if any]

### Key Highlights

[TO REVIEW: the points below are suggestions taken from the public recording of the talk. Keep what I really remember hearing, delete what I do not, and rewrite it in my own words.]

- **DynamoDB came from a real need:** Amazon saw that most queries were simple key-value lookups, so it built a database that fits that kind of query
- **Game days:** deliberately taking a whole data center offline to test how the system tolerates failure
- **Pay for what you use** instead of paying a large amount up front
- **Renaissance developer:** engineers should be curious, think in systems, communicate well, own what they build and have broad knowledge
- **Using AI to generate code:** the user is still responsible for the result, and should not hand everything to AI
- **Choose technology by the problem:** for example, Amazon Rekognition is cheap and good enough for image recognition
- **Availability set by how critical** each function is

### Key Takeaways

[TO FILL: 3 to 4 points I took away for myself, for example choosing services by the problem, responsibility when using AI, designing for failure]

### Applying to Work

- **Choose the service that is enough:** the Seller Photo QC project uses Amazon Rekognition to read text and moderate product photos
- **Design for failure:** images that fail processing go to a dead-letter queue (DLQ) so they are not lost
- **Cost by usage:** the system uses Lambda, SQS and DynamoDB on a pay-per-use model, with no always-on resources

### Event Experience

[TO FILL: 3 to 5 sentences about my real experience: when I arrived, where I sat, what I remember most about the talk, whether I asked or noted anything]

#### Some event photos

![Group photo of all attendees of the Fireside Chat at the AWS office](/images/4-EventParticipated/event1-group.jpg)

*Group photo of the Fireside Chat.*

![Close-up of me in the group photo (middle row, black shirt, glasses)](/images/4-EventParticipated/event1-me-crop.jpg)

*Me in the group photo (zoomed in from the photo above).*
