# System Design Series #10: When one database isn't enough: sharding

Keyword from the video: **SPLIT**

Splitting one database across many machines when it can't keep up, and why the shard key matters most.

**Cheat sheet:** [sharding-cheat-sheet.pdf](sharding-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- When one database hits its limits
- How a shard key decides where each row lives
- Spreading load evenly and planning for growth with many small logical shards
- What gets harder after you shard, plus quick checks for picking a shard key

## Say this in your interview

> Sharding scales writes and storage; the hard part is choosing the shard key.

## Sources

- [Notion, Herding elephants: lessons learned from sharding Postgres at Notion (2021)](https://www.notion.com/blog/sharding-postgres-at-notion)
- [Notion, The Great Re-shard (2023)](https://www.notion.com/blog/the-great-re-shard)
- [Microsoft Azure Architecture Center, Sharding pattern](https://learn.microsoft.com/azure/architecture/patterns/sharding)

Simplified for a short video. Details vary by company and product.
