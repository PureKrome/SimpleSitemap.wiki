When you have a huge data collection/set that can potentially take a bit of time to retrieve, it's better to retrieve the data as a **partitioned** result when you are displaying the `sitemapindex` results.

Why pull down 1,000,000 products over the wire when all we need to display in the `sitemapindex` are the first record for each *partition/page*?

So lets get smart with getting our partioned data..


```sql
CREATE PROCEDURE [dbo].[Products_SitemapPartitioned]
(
    @pageSize INTEGER - Eg. 25,0000 records per 'page'.
)
AS
BEGIN
	
    SET NOCOUNT ON;

    SELECT ProductId, LastModified
    FROM (
        SELECT ProductId, LastModified,
        ROW_NUMBER() OVER (ORDER BY LastModified DESC) AS RowNumber
        FROM [dbo].[Products] 
        WHERE StatusType = 1 -- Is for sale
        AND a.IsVisible = 1
    ) x
    WHERE x.RowNumber % @pageSize = 1  -- NOTE: yes, that's MOD 1, not MOD zero.
                                       --       We're after all rows that have 
                                       --       the remainder 1, by our page size. 
END
```

And the sql result will return data for the following rows.. (given a page size of 10 ..)
- 1st row (start of the 1st partition)
- 11th row (start of the 2nd partition)
- 21st row (start of the 3rd partition)
.. etc..

From here, the code is basically the same as the basic example :

```c#
    public ContentResult GetSitemapProducts(int? page = null)
    {
        const int pageSize = 25000;

        // 1. Grab our data - all the data or just a a page of it.
        var products = page.HasValue
            ? GetProducts(page.Value, pageSize) // Returns on a page of products.
            : GetProductsPartitioned(pageSize); // Returns the 1st row for every partition.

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

That's basically it! Add some error handling and empty list checks, etc.