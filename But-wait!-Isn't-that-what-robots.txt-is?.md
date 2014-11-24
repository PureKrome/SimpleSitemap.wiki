Nope - not quite.
  
A `robots.txt` file contains urls of independent resources (like about me or contact us), sitemaps (like what this library creates) and also of what resources a robot/crawler can/cannot crawl and index. 

Example:

```txt
User-agent: *
Allow: / #everything from the root and below are allowed
Sitemap: http://www.myWebSite.com/sitemap/products
Sitemap: http://www.myWebSite.com/sitemap/users
...
```

or 

```txt
User-agent: *
Disallow: #nothing is blocked
```
For more info, read about the standard [on the official wiki page](http://en.wikipedia.org/wiki/Robots_exclusion_standard).