# System Design Series #4: The traffic cop: load balancers

Keyword from the video: **TRAFFIC**

How one public address spreads requests across a pool of machines, and how it notices a dead one.

**Cheat sheet:** [load-balancers-cheat-sheet.pdf](load-balancers-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Round robin and least outstanding requests
- Health checks and taking a sick machine out of rotation
- Adding machines without downtime
- Why the load balancer needs a backup too

## Say this in your interview

> A load balancer removes the web tier as a single point of failure.

## Sources

- [Google, Maglev: A Fast and Reliable Software Network Load Balancer (NSDI 2016)](https://research.google/pubs/pub44824/)
- [AWS, what is an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [AWS, routing algorithms](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [AWS, health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

Simplified for a short video. Details vary by company and product.
