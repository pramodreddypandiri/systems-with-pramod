# System Design Series #7: How Netflix loads fast everywhere: CDNs

Keyword from the video: **NETFLIX**

Copies of files and video kept close to viewers, so they rarely travel far.

**Cheat sheet:** [cdn-cheat-sheet.pdf](cdn-cheat-sheet.pdf) (one page, PDF)

## What the sheet covers

- Origin, edge and what a CDN is
- Pull CDNs that fill on demand versus push CDNs that fill ahead (Netflix Open Connect)
- How a viewer gets steered to a nearby copy
- Expiry, invalidation and the costs to watch for

## Say this in your interview

> Put static files on a CDN, so the origin only handles dynamic requests.

## Sources

- [Netflix, how Netflix works with ISPs (2016)](https://about.netflix.com/en/news/how-netflix-works-with-isps-around-the-globe-to-deliver-a-great-viewing-experience)
- [Netflix, Open Connect Overview](https://openconnect.netflix.com/Open-Connect-Overview.pdf)
- [AWS, how CloudFront delivers content](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/HowCloudFrontWorks.html)
- [AWS, CloudFront cache expiration](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/Expiration.html)
- [Akamai, what is a CDN](https://akamai.com/glossary/what-is-a-cdn)

Simplified for a short video. Details vary by company and product.
