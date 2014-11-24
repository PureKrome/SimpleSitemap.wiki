When you have a small data set/collection (lets say, a few hundred or so results)** this is the simple way to create a sitemap.

### Setup

```c#
    public ContentResult GetSitemapProducts(int? page = null)
    {
        const int pageSize = 25000;

        // 1. Grab our data - all the data or just a a page of it.
        var products = page.HasValue
            ? GetProductsByPage(page.Value, pageSize)
            : GetProductsFromSomeMagicPlace();

        // 2. Convert it to a sitemap collection.
        var sitemapNodes = (from p in products
                    select new SitemapNode(
                        new Uri(Url.AbsoluteRouteUrl("Products - GET Details", new {p.ProductId})))
                    {
                        Frequency = SitemapFrequency.Hourly,
                        LastModified = p.LastModified,
                        Priority = 1.0
                    }).ToList();

        // 3. Create the sitemap service.
        var sitemapService = new SitemapService();

        // 4. Get the sitemap answer! BOOM!
        var xml = page.HasValue
            ? sitemapService.ConvertToXmlSitemapOrUrlset(sitemapNodes, pageSize) // urlset
            : sitemapService.ConvertToXmlSitemapOrUrlset(sitemapNodes);  // sitemapindex

        // 5. Return the result as xml.
        return Content(xml, "application/xml");
    }
```

### Result

** *NOTE: page size = how many items to display per sitemap _page'*

- If the number of items in data collection *are less than* the 

```xml
    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
        <url>
            <loc>http://www.myWebSite.com/products/1</loc>
            <lastmod>2014-11-21T06:31-08:00</lastmod>
            <changefreq>hourly</changefreq>
            <priority>1</priority>
        </url>
        <url>....</url>
        ....
    </urlset>
```

- If the number of items *are more* than the page size

```xml
    <sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
        <sitemap>
            <loc>http://www.myWebSite.com/sitemap/products/?page=1</loc>
            <lastmod>2014-11-24T09:22-08:00</lastmod>
        </sitemap>
        <sitemap>...</sitemap>
        ....
    </sitemapindex>
```

** Data collection size: The number of items in the data set isn't so much of an issue (when I talk about small or huge sizes). I'm really referring to the SPEED it takes to pull down that data. If it takes a second to pull down 1,000,000 results - great! np at all.

Why?

Speed matters to a search engine. It's got to get the results back to it, quickly. If it doesn't, it won't bother trying/give up/not crawl as often, etc.

So .. to mitigate returning a gazillion results, there's the advanced option!