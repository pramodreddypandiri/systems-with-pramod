# System Design Series

Short explainers that build up the core ideas of system design, one step at a time, each with a one-page cheat sheet.

| # | Topic | Keyword | PDF |
|---|---|---|---|
| 1 | Every app starts on one server | SERVER | [01-one-server.pdf](01-one-server.pdf) |
| 2 | SQL or NoSQL: how to choose | TABLE | [02-sql-or-nosql.pdf](02-sql-or-nosql.pdf) |
| 3 | Scale up or scale out? | SCALE | [03-scale-up-or-out.pdf](03-scale-up-or-out.pdf) |
| 4 | The traffic cop: load balancers | TRAFFIC | [04-load-balancers.pdf](04-load-balancers.pdf) |
| 5 | One database writes, many read | REPLICA | [05-replication.pdf](05-replication.pdf) |
| 6 | Why the second load is faster: caching | MEMORY | [06-caching.pdf](06-caching.pdf) |
| 7 | How Netflix loads fast everywhere: CDNs | NETFLIX | [07-cdn.pdf](07-cdn.pdf) |
| 8 | Servers with no memory scale best | MONKEY | [08-stateless.pdf](08-stateless.pdf) |
| 9 | Message queues: why your upload says processing | WORKER | [09-message-queues.pdf](09-message-queues.pdf) |
| 10 | When one database isn't enough: sharding | SPLIT | [10-sharding.pdf](10-sharding.pdf) |
| 11 | Numbers every engineer should know | LATENCY | [11-latency-numbers.pdf](11-latency-numbers.pdf) |
| 12 | Estimate like an engineer in 60 seconds | ESTIMATE | [12-estimation.pdf](12-estimation.pdf) |
| 13 | The 4-step system design interview plan | PLAN | [13-interview-framework.pdf](13-interview-framework.pdf) |
| 14 | Rate limiter 1/4: why apps say "Too Many Requests" | LIMIT | [14-too-many-requests.pdf](14-too-many-requests.pdf) |
| 15 | Rate limiter 2/4: the token bucket | BUCKET | [15-token-bucket.pdf](15-token-bucket.pdf) |
| 16 | Rate limiter 3/4: four more ways, and the 2x bug | WINDOW | [16-four-ways.pdf](16-four-ways.pdf) |
| 17 | Rate limiter 4/4: one limit across 100 servers | ATOMIC | [17-many-servers.pdf](17-many-servers.pdf) |

## #1: Every app starts on one server

Keyword from the video: **SERVER** · Cheat sheet: [01-one-server.pdf](01-one-server.pdf)

The simplest possible setup: one machine runs the code and the database. It's where every app starts, and you need to know what breaks first.

What the sheet covers:

- DNS turning a name into an IP address
- One request, one server, one response
- Instagram's first day on a single machine
- Single point of failure and running out of capacity

Say this in your interview: *Start with the simplest design that works, then name what breaks first as traffic grows.*

Sources:

- [Mike Krieger, "Scaling Instagram" (Airbnb Tech Talk, 2012)](https://speakerdeck.com/player/4f86746753373601f1006e39)
- [MDN, what is a domain name](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name)
- [MDN, an overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [AWS, install a LAMP server on one instance](https://docs.aws.amazon.com/linux/al2023/ug/ec2-lamp-amazon-linux-2023.html)
- [Google Cloud, single points of failure](https://docs.cloud.google.com/architecture/infra-reliability-guide/design)

## #2: SQL or NoSQL: how to choose

Keyword from the video: **TABLE** · Cheat sheet: [02-sql-or-nosql.pdf](02-sql-or-nosql.pdf)

How relational and non-relational databases differ, and a simple rule for picking one in an interview.

What the sheet covers:

- Tables, schemas, joins and transactions
- The main kinds of NoSQL store: key-value, document, wide-column and graph
- Designing a NoSQL store around your queries (the Discord example)
- When to start with SQL and when NoSQL fits better

Say this in your interview: *I'd pick SQL unless scale or the access pattern gives me a clear reason not to.*

Sources:

- [Discord, how Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)
- [GitHub, upgrading GitHub.com to MySQL 8.0](https://github.blog/engineering/infrastructure/upgrading-github-com-to-mysql-8-0/)
- [PostgreSQL docs, transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [AWS, what is NoSQL](https://aws.amazon.com/nosql/)
- [Amazon DynamoDB, NoSQL design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html)

## #3: Scale up or scale out?

Keyword from the video: **SCALE** · Cheat sheet: [03-scale-up-or-out.pdf](03-scale-up-or-out.pdf)

Bigger machine or more machines? The trade-offs between vertical and horizontal scaling.

What the sheet covers:

- Scaling up and the ceiling every machine hits
- Why resizing usually means downtime
- Scaling out so one machine can fail while the rest keep going
- Why scaling out needs a load balancer next

Say this in your interview: *Scale up to start, then scale out for high availability and room to grow.*

Sources:

- [AWS, U7inh instance with 32 TB of memory and 1,920 vCPUs](https://aws.amazon.com/blogs/aws/new-amazon-ec2-high-memory-u7inh-instance-on-hpe-server-for-large-in-memory-databases/)
- [AWS EC2, change the instance type](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/change-instance-type-of-ebs-backed-instance.html)
- [Microsoft Learn, vertical vs horizontal scaling](https://learn.microsoft.com/en-us/training/modules/configure-virtual-machine-availability/6-compare-vertical-horizontal-scaling)
- [AWS Well-Architected, reliability design principles](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/design-principles.html)

## #4: The traffic cop: load balancers

Keyword from the video: **TRAFFIC** · Cheat sheet: [04-load-balancers.pdf](04-load-balancers.pdf)

How one public address spreads requests across a pool of machines, and how it notices a dead one.

What the sheet covers:

- Round robin and least outstanding requests
- Health checks and taking a sick machine out of rotation
- Adding machines without downtime
- Why the load balancer needs a backup too

Say this in your interview: *A load balancer removes the web tier as a single point of failure.*

Sources:

- [Google, Maglev: A Fast and Reliable Software Network Load Balancer (NSDI 2016)](https://research.google/pubs/pub44824/)
- [AWS, what is an Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
- [AWS, routing algorithms](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/edit-target-group-attributes.html)
- [AWS, health checks](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/target-group-health-checks.html)

## #5: One database writes, many read

Keyword from the video: **REPLICA** · Cheat sheet: [05-replication.pdf](05-replication.pdf)

Primary and read replicas: how apps spread read traffic, and why your comment can vanish when you refresh.

What the sheet covers:

- One primary for writes, many replicas for reads
- Replica lag and stale reads
- Read-your-own-writes
- Failover by promoting a replica

Say this in your interview: *Replication gives me read scaling and failover, at the cost of slightly stale reads.*

Sources:

- [MySQL manual, using replication for scale-out](https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-scaleout.html)
- [AWS, Amazon RDS read replicas](https://aws.amazon.com/rds/features/read-replicas/)
- [Amazon RDS, monitoring read replication (replica lag)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html)
- [Werner Vogels, Eventually Consistent](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)

## #6: Why the second load is faster: caching

Keyword from the video: **MEMORY** · Cheat sheet: [06-caching.pdf](06-caching.pdf)

Keeping hot data in memory so most reads never touch the database.

What the sheet covers:

- The cache-aside read path: hit, miss, fill
- Deleting cached copies on write
- Expiry (TTL) and eviction (LRU)
- Stale reads, thundering herds and cache node failures

Say this in your interview: *Cache data that's read often and changes rarely, and explain expiry and eviction.*

Sources:

- [Nishtala et al., "Scaling Memcache at Facebook" (USENIX NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [AWS, database caching strategies (lazy loading, TTL)](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- [AWS, caching overview](https://aws.amazon.com/caching/)
- [Redis docs, key eviction](https://redis.io/docs/latest/develop/reference/eviction/)

## #7: How Netflix loads fast everywhere: CDNs

Keyword from the video: **NETFLIX** · Cheat sheet: [07-cdn.pdf](07-cdn.pdf)

Copies of files and video kept close to viewers, so they rarely travel far.

What the sheet covers:

- Origin, edge and what a CDN is
- Pull CDNs that fill on demand versus push CDNs that fill ahead (Netflix Open Connect)
- How a viewer gets steered to a nearby copy
- Expiry, invalidation and the costs to watch for

Say this in your interview: *Put static files on a CDN, so the origin only handles dynamic requests.*

Sources:

- [Netflix, how Netflix works with ISPs (2016)](https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience)
- [Netflix, Open Connect Overview](https://openconnect.netflix.com/Open-Connect-Overview.pdf)
- [AWS, how CloudFront delivers content](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [AWS, CloudFront cache expiration](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
- [Akamai, what is a CDN](https://akamai.com/glossary/what-is-a-cdn)

## #8: Servers with no memory scale best

Keyword from the video: **MONKEY** · Cheat sheet: [08-stateless.pdf](08-stateless.pdf)

Why web servers should keep no session data of their own, and how Netflix tests that by shutting machines down on purpose.

What the sheet covers:

- Stateful servers and sticky sessions
- Moving session state to a shared store
- Autoscaling and losing a server without logging anyone out
- Chaos Monkey, and the shared store as a new weak spot

Say this in your interview: *Keep the web layer stateless, and put session data in a shared store.*

Sources:

- [Netflix Tech Blog, The Netflix Simian Army (2011)](https://techblog.netflix.com/2011/07/netflix-simian-army.html)
- [AWS Well-Architected, make systems stateless where possible](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp06.html)
- [The Twelve-Factor App, processes](https://12factor.net/processes)
- [AWS, choosing a stickiness strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/load-balancer-stickiness/welcome.html)

## #9: Message queues: why your upload says processing

Keyword from the video: **WORKER** · Cheat sheet: [09-message-queues.pdf](09-message-queues.pdf)

How a queue lets slow work happen in the background, so the app answers right away.

What the sheet covers:

- Producers, queues and consumers (workers)
- Jobs waiting safely until a worker is free
- Scaling workers on the size of the backlog
- Failures, retries and what to watch for

Say this in your interview: *A queue decouples components, so each can fail and scale on its own.*

Sources:

- [YouTube Help, processing times](https://support.google.com/youtube/answer/71674?hl=en)
- [AWS, what is Amazon SQS](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/Welcome.html)
- [AWS, SQS visibility timeout](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html)
- [AWS, scaling on SQS backlog per instance](https://docs.aws.amazon.com/autoscaling/latest/userguide/as-using-sqs-queue.html)
- [AWS, SQS FAQs](https://aws.amazon.com/sqs/faqs/)

## #10: When one database isn't enough: sharding

Keyword from the video: **SPLIT** · Cheat sheet: [10-sharding.pdf](10-sharding.pdf)

Splitting one database across many machines when it can't keep up, and why the shard key matters most.

What the sheet covers:

- When one database hits its limits
- How a shard key decides where each row lives
- Spreading load evenly and planning for growth with many small logical shards
- What gets harder after you shard, plus quick checks for picking a shard key

Say this in your interview: *Sharding scales writes and storage; the hard part is choosing the shard key.*

Sources:

- [Notion, Herding elephants: lessons learned from sharding Postgres at Notion (2021)](https://www.notion.com/blog/sharding-postgres-at-notion)
- [Notion, The Great Re-shard (2023)](https://www.notion.com/blog/the-great-re-shard)
- [Microsoft Azure Architecture Center, Sharding pattern](https://learn.microsoft.com/azure/architecture/patterns/sharding)

## #11: Numbers every engineer should know

Keyword from the video: **LATENCY** · Cheat sheet: [11-latency-numbers.pdf](11-latency-numbers.pdf)

Rough latency numbers for memory, disk and network, and the design choices they lead to.

What the sheet covers:

- Why hot data belongs in memory
- Avoiding disk seeks
- Keeping data close to users
- Sending less over the network

Say this in your interview: *I use latency numbers to decide what goes in memory, on disk, or near users.*

Sources:

- [Jeff Dean, LADIS 2009 keynote (Numbers Everyone Should Know)](https://research.cs.cornell.edu/ladis2009/talks/dean-keynote-ladis2009.pdf)
- [Microsoft Learn, Azure network round-trip latency statistics](https://learn.microsoft.com/en-us/azure/networking/azure-network-latency)
- [Seagate Nytro 5550/5350 SSD data sheet](https://www.seagate.com/content/dam/seagate/migrated-assets/www-content/datasheets/pdfs/nytro-5550-5350-ssd-DS2099-1-2204US-en_US.pdf)
- [AWS, EC2 I4i instances](https://aws.amazon.com/ec2/instance-types/i4i/)

## #12: Estimate like an engineer in 60 seconds

Keyword from the video: **ESTIMATE** · Cheat sheet: [12-estimation.pdf](12-estimation.pdf)

A quick way to do back-of-the-envelope maths in an interview without getting lost.

What the sheet covers:

- Stating your assumptions first
- Rounding hard and labelling every unit
- Remembering the extras, like copies for safety
- A short list of handy numbers

Say this in your interview: *Clear assumptions and rounded numbers beat a precise answer.*

Sources:

- [NIST, SI prefixes](https://www.nist.gov/pml/owm/metric-si-prefixes)
- [Apache Hadoop, HDFS architecture (replicas for fault tolerance)](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)
- [Jeff Dean, LADIS 2009 keynote (back of the envelope calculations)](https://research.cs.cornell.edu/ladis2009/talks/dean-keynote-ladis2009.pdf)

## #13: The 4-step system design interview plan

Keyword from the video: **PLAN** · Cheat sheet: [13-interview-framework.pdf](13-interview-framework.pdf)

How to spend a 45-minute design interview so you never start drawing before you know what to build.

What the sheet covers:

- Clarify (about 5 minutes)
- Sketch the high-level design (about 10 minutes)
- Deep dive (about 20 minutes)
- Wrap up (about 5 minutes), plus questions to ask in step 1

Say this in your interview: *Clarify, sketch, deep dive, wrap up. Never design before you know the requirements.*

Sources:

- [Meta Careers, Preparing for your software engineering interview at Meta](https://www.metacareers.com/blog/preparing-for-your-software-engineering-interview-at-meta/)
- [Amazon, SDE II interview prep](https://amazon.jobs/content/en/how-we-hire/sde-ii-interview-prep)

## #14: Rate limiter 1/4: why apps say "Too Many Requests"

Keyword from the video: **LIMIT** · Cheat sheet: [14-too-many-requests.pdf](14-too-many-requests.pdf)

The first of four parts on rate limiters, built around one example: a login screen's "Resend code" button, limited to 5 codes per phone number every 10 minutes.

What the sheet covers:

- Why apps limit at all: cost (SMS pumping), security and fairness
- The 429 Too Many Requests reply and the Retry-After header
- Running the limiter in the API gateway
- Choosing what to limit by: phone number, account, API key or IP address

Say this in your interview: *I'd put rate limiting in the API gateway, so every service gets it for free.*

Sources:

- [RFC 6585, Additional HTTP Status Codes, section 4](https://datatracker.ietf.org/doc/html/rfc6585)
- [Twilio Verify, service rate limits](https://twilio.com/docs/verify/api/programmable-rate-limits)
- [Twilio, what is SMS pumping fraud?](https://twilio.com/docs/glossary/what-is-sms-pumping-fraud)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [MDN, Retry-After](https://developer.mozilla.org/docs/Web/HTTP/Headers/Retry-After)
- [AWS, throttling requests to HTTP APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)
- [Stripe, Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Cloudflare, rate limiting best practices](https://developers.cloudflare.com/waf/rate-limiting-rules/best-practices/)

## #15: Rate limiter 2/4: the token bucket

Keyword from the video: **BUCKET** · Cheat sheet: [15-token-bucket.pdf](15-token-bucket.pdf)

How most APIs count: a bucket of tokens per key that refills at a steady rate.

What the sheet covers:

- One bucket per key, and each request spending a token
- Refilling with no timer: two numbers per key, worked out on the next request
- Why bursts are allowed, and the long-run rate
- Bucket size and refill rate, tuned per endpoint

Say this in your interview: *Token bucket allows bursts with tiny memory. I'd set size and refill per endpoint.*

Sources:

- [AWS, throttling requests to HTTP APIs in API Gateway](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-throttling.html)
- [Stripe, Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Redis, token bucket rate limiter with redis-py](https://redis.io/docs/latest/develop/use-cases/rate-limiter/redis-py/)
- [Redis, build 5 rate limiters with Redis](https://redis.io/tutorials/howtos/ratelimiting/)

## #16: Rate limiter 3/4: four more ways, and the 2x bug

Keyword from the video: **WINDOW** · Cheat sheet: [16-four-ways.pdf](16-four-ways.pdf)

The other four rate limiting methods, and the boundary bug that lets through double the limit.

What the sheet covers:

- Fixed window and its 2x burst at the boundary
- Sliding window log: exact, but memory grows with traffic
- Sliding window counter, and Cloudflare's accuracy numbers
- Leaky bucket (NGINX limit_req), plus a quick guide to picking one

Say this in your interview: *The trade-off is accuracy, memory, and whether bursts are allowed.*

Sources:

- [Redis, build 5 rate limiters with Redis](https://redis.io/tutorials/howtos/ratelimiting/)
- [Cloudflare, how we built rate limiting capable of scaling to millions of domains (2017)](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- [NGINX, ngx_http_limit_req_module](https://nginx.org/r/limit_req)

## #17: Rate limiter 4/4: one limit across 100 servers

Keyword from the video: **ATOMIC** · Cheat sheet: [17-many-servers.pdf](17-many-servers.pdf)

Keeping one true count when the app runs on many servers.

What the sheet covers:

- One shared counter in Redis that every server checks
- The race condition when two servers read the same count
- Atomic check-and-increment with INCR or a Lua script
- Limits in a config file, and rate limit headers for clients

Say this in your interview: *Centralize counters in Redis and make check-and-increment atomic.*

Sources:

- [Cloudflare, introducing global rate limiting](https://blog.cloudflare.com/global-rate-limiting/)
- [GitHub Engineering, how we scaled the GitHub API with a sharded, replicated rate limiter in Redis](https://github.blog/engineering/infrastructure/how-we-scaled-github-api-sharded-replicated-rate-limiter-redis/)
- [Stripe, Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters)
- [Redis, build 5 rate limiters with Redis](https://redis.io/tutorials/howtos/ratelimiting/)
- [Redis, INCR](https://redis.io/docs/commands/incr/)
- [envoyproxy/ratelimit](https://github.com/lyft/ratelimit)
- [GitHub Docs, rate limits for the REST API](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api)

Simplified for short videos. Details vary by company and product.
