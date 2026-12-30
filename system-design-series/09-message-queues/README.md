# System Design Series #9: Message queues: why your upload says processing

Keyword from the video: **WORKER**

How a queue lets slow work happen in the background, so the app answers right away.

**Cheat sheet:** [message-queues-cheat-sheet.pdf](message-queues-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Producers, queues and consumers (workers)
- Jobs waiting safely until a worker is free
- Scaling workers on the size of the backlog
- Failures, retries and what to watch for

## Say this in your interview

> A queue decouples components, so each can fail and scale on its own.

## Sources

- [YouTube Help, processing times](https://support.google.com/youtube/answer/71674?hl=en)
- [AWS, what is Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/Welcome.html)
- [AWS, SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html)
- [AWS, scaling on SQS backlog per instance](https://docs.aws.amazon.com/autoscaling/latest/userguide/as-using-sqs-queue.html)
- [AWS, SQS FAQs](https://aws.amazon.com/sqs/faqs/)

Simplified for a short video. Details vary by company and product.
