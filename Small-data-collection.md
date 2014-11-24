## Small Data collection example : number of items < number of items per page.

When you have a small data set/collection (lets say, a few hundred or so results)** this is the simple way to create a sitemap.

```c#
    // 1. Grab our data. (yeah, this is all our data).
    //    Example: this returns 459 items.
    var products = GetProductsFromSomeMagicPlace();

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

    // 4. Get the sitemap anwer! BOOM!
    // NOTE: xml should be a 'urlset' xml collection, because there's less items (459) per page size (1000)
    var xml = sitemapService.ConvertToXmlSitemapOrUrlset(sitemapNodes, 1000);

    // 5. Return the result as xml.
    return Content(xml, "application/xml");
```


***


## Small Data collection example : number of items > number of items per page (so we'll need to provide some paged results)

This time, we still have a smallish number of data .. but the number of items in this collection are *greater* than the max number of items per *page*. So, we'll create a **hint** result (called a `sitemapindex`) which groups the results into paged lists.

```c#
    // 1. Grab our data. (yeah, this is all our data).
    //    Example: this returns 459 items.
    var products = GetProductsFromSomeMagicPlace();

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

    // 4. Get the sitemap anwer! BOOM!
    // NOTE: xml should be a 'sitemapindex' xml collection, because there's more items (459) per page size (100)
    var xml = sitemapService.ConvertToXmlSitemapOrUrlset(sitemapNodes, 100);

    // 5. Return the result as xml.
    return Content(xml, "application/xml");