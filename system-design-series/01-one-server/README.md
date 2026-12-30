# System Design Series #1: Every app starts on one server

Keyword from the video: **SERVER**

The simplest possible setup: one machine runs the code and the database. It's where every app starts, and you need to know what breaks first.

**Cheat sheet:** [one-server-cheat-sheet.pdf](one-server-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- DNS turning a name into an IP address
- One request, one server, one response
- Instagram's first day on a single machine
- Single point of failure and running out of capacity

## Say this in your interview

> Start with the simplest design that works, then name what breaks first as traffic grows.

## Sources

- [Mike Krieger, "Scaling Instagram" (Airbnb Tech Talk, 2012)](https://speakerdeck.com/player/4f86746753373601f1006e39)
- [MDN, what is a domain name](https://developer.mozilla.org/en-US/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_domain_name)
- [MDN, an overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview)
- [AWS, install a LAMP server on one instance](https://docs.aws.amazon.com/linux/al2023/ug/ec2-lamp-amazon-linux-2023.html)
- [Google Cloud, single points of failure](https://docs.cloud.google.com/architecture/infra-reliability-guide/design)

Simplified for a short video. Details vary by company and product.
