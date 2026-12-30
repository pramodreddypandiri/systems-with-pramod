# System Design Series #8: Servers with no memory scale best

Keyword from the video: **MONKEY**

Why web servers should keep no session data of their own, and how Netflix tests that by shutting machines down on purpose.

**Cheat sheet:** [stateless-cheat-sheet.pdf](stateless-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Stateful servers and sticky sessions
- Moving session state to a shared store
- Autoscaling and losing a server without logging anyone out
- Chaos Monkey, and the shared store as a new weak spot

## Say this in your interview

> Keep the web layer stateless, and put session data in a shared store.

## Sources

- [Netflix Tech Blog, The Netflix Simian Army (2011)](https://techblog.netflix.com/2011/07/netflix-simian-army.html)
- [AWS Well-Architected, make systems stateless where possible](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp06.html)
- [The Twelve-Factor App, processes](https://12factor.net/processes)
- [AWS, choosing a stickiness strategy](https://docs.aws.amazon.com/prescriptive-guidance/latest/load-balancer-stickiness/welcome.html)

Simplified for a short video. Details vary by company and product.
