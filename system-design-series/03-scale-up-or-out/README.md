# System Design Series #3: Scale up or scale out?

Keyword from the video: **SCALE**

Bigger machine or more machines? The trade-offs between vertical and horizontal scaling.

**Cheat sheet:** [scale-up-or-out-cheat-sheet.pdf](scale-up-or-out-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Scaling up and the ceiling every machine hits
- Why resizing usually means downtime
- Scaling out so one machine can fail while the rest keep going
- Why scaling out needs a load balancer next

## Say this in your interview

> Scale up to start, then scale out for high availability and room to grow.

## Sources

- [AWS, U7inh instance with 32 TB of memory and 1,920 vCPUs](https://aws.amazon.com/blogs/aws/new-amazon-ec2-high-memory-u7inh-instance-on-hpe-server-for-large-in-memory-databases/)
- [AWS EC2, change the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [Microsoft Learn, vertical vs horizontal scaling](https://learn.microsoft.com/en-us/training/modules/configure-virtual-machine-availability/6-compare-vertical-horizontal-scaling)
- [AWS Well-Architected, reliability design principles](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/design-principles.html)

Simplified for a short video. Details vary by company and product.
