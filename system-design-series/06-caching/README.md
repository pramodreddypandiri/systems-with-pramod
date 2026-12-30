# System Design Series #6: Why the second load is faster: caching

Keyword from the video: **MEMORY**

Keeping hot data in memory so most reads never touch the database.

**Cheat sheet:** [caching-cheat-sheet.pdf](caching-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- The cache-aside read path: hit, miss, fill
- Deleting cached copies on write
- Expiry (TTL) and eviction (LRU)
- Stale reads, thundering herds and cache node failures

## Say this in your interview

> Cache data that's read often and changes rarely, and explain expiry and eviction.

## Sources

- [Nishtala et al., "Scaling Memcache at Facebook" (USENIX NSDI 2013)](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala)
- [AWS, database caching strategies (lazy loading, TTL)](https://docs.aws.amazon.com/whitepapers/latest/database-caching-strategies-using-redis/caching-patterns.html)
- [AWS, caching overview](https://aws.amazon.com/caching/)
- [Redis docs, key eviction](https://redis.io/docs/latest/develop/reference/eviction/)

Simplified for a short video. Details vary by company and product.
