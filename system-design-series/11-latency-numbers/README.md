# System Design Series #11: Numbers every engineer should know

Keyword from the video: **LATENCY**

Rough latency numbers for memory, disk and network, and the design choices they lead to.

**Cheat sheet:** [latency-numbers-cheat-sheet.pdf](latency-numbers-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Why hot data belongs in memory
- Avoiding disk seeks
- Keeping data close to users
- Sending less over the network

## Say this in your interview

> I use latency numbers to decide what goes in memory, on disk, or near users.

## Sources

- [Jeff Dean, LADIS 2009 keynote (Numbers Everyone Should Know)](https://research.cs.cornell.edu/ladis2009/talks/dean-keynote-ladis2009.pdf)
- [Microsoft Learn, Azure network round-trip latency statistics](https://learn.microsoft.com/en-us/azure/networking/azure-network-latency)
- [Seagate Nytro 5550/5350 SSD data sheet](https://www.seagate.com/content/dam/seagate/migrated-assets/www-content/datasheets/pdfs/nytro-5550-5350-ssd-DS2099-1-2204US-en_US.pdf)
- [AWS, EC2 I4i instances](https://aws.amazon.com/ec2/instance-types/i4i/)

Simplified for a short video. Details vary by company and product.
