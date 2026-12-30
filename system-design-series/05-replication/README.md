# System Design Series #5: One database writes, many read

Keyword from the video: **REPLICA**

Primary and read replicas: how apps spread read traffic, and why your comment can vanish when you refresh.

**Cheat sheet:** [replication-cheat-sheet.pdf](replication-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- One primary for writes, many replicas for reads
- Replica lag and stale reads
- Read-your-own-writes
- Failover by promoting a replica

## Say this in your interview

> Replication gives me read scaling and failover, at the cost of slightly stale reads.

## Sources

- [MySQL manual, using replication for scale-out](https://dev.mysql.com/doc/refman/8.4/en/replication-solutions-scaleout.html)
- [AWS, Amazon RDS read replicas](https://aws.amazon.com/rds/features/read-replicas/)
- [Amazon RDS, monitoring read replication (replica lag)](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/USER_ReadRepl.Monitoring.html)
- [Werner Vogels, Eventually Consistent](https://www.allthingsdistributed.com/2008/12/eventually_consistent.html)

Simplified for a short video. Details vary by company and product.
