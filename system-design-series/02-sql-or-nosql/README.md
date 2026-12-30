# System Design Series #2: SQL or NoSQL: how to choose

Keyword from the video: **TABLE**

How relational and non-relational databases differ, and a simple rule for picking one in an interview.

**Cheat sheet:** [sql-or-nosql-cheat-sheet.pdf](sql-or-nosql-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Tables, schemas, joins and transactions
- The main kinds of NoSQL store: key-value, document, wide-column and graph
- Designing a NoSQL store around your queries (the Discord example)
- When to start with SQL and when NoSQL fits better

## Say this in your interview

> I'd pick SQL unless scale or the access pattern gives me a clear reason not to.

## Sources

- [Discord, how Discord stores trillions of messages](https://discord.com/blog/how-discord-stores-trillions-of-messages)
- [GitHub, upgrading GitHub.com to MySQL 8.0](https://github.blog/engineering/infrastructure/upgrading-github-com-to-mysql-8-0/)
- [PostgreSQL docs, transactions](https://www.postgresql.org/docs/18/tutorial-transactions.html)
- [AWS, what is NoSQL](https://aws.amazon.com/nosql/)
- [Amazon DynamoDB, NoSQL design](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html)

Simplified for a short video. Details vary by company and product.
