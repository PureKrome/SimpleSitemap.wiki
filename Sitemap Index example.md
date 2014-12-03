Unless you have a small data set, you generally would want to create a `<sitemapindex/>` first.

To do that, we need to grab our data in a _partitioned_ result, then render that result as a sitemap.

To retrieve your results as a paritioned result, I have [created a sample SQL script](https://github.com/PureKrome/SimpleSitemap/wiki/How-to-partition-your-data-set-in-MS-SQL-Server) to help you create your own one.

### Setup

```c#
    public ContentResult GetProductsSitemap()
    {
        const int pageSize = 25000;

        // 1. Grab our *partioned* data.
        //    We have 1 million products - so don't return EVERYTHING,
        //    just the 1st, 25,001, 50,001, 75,001, etc
        var products = GetProductsPartioned(pageSize);

        // 2. Convert it to a sitemap collection.
        // NOTE: This creates a url/route based upon the ASP.NET Routes.
        var sitemapNodes = (from p in products
                            select new SitemapNode(
                                new Uri(Url.AbsoluteRouteUrl(
                                    "GET Products - Sitemap UrlSet", 
                                    new {p.ProductId})))
                            {
                                Frequency = SitemapFrequency.Hourly,
                                LastModified = p.LastModified,
                                Priority = 1.0
                            }).ToList();

        // 3. Create the sitemap service.
        var sitemapService = new SitemapService();

        // 4. Get the sitemap answer! BOOM!
        var xml = sitemapService.ConvertToXmlSitemap(sitemapNodes);

        // 5. Return the result as xml.
        return Content(xml, "application/xml");
    }
```

### Result

```xml
    <sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
        <sitemap>
            <loc>http://www.myWebSite.com/sitemap/products/?page=1</loc>
            <lastmod>2014-11-24T09:22+00:00</lastmod>
        </sitemap>
        <sitemap>
            <loc>http://www.myWebSite.com/sitemap/products/?page=2</loc>
            <lastmod>2014-11-03T03:16+00:00</lastmod>
        </sitemap>
        ....
    </sitemapindex>
```