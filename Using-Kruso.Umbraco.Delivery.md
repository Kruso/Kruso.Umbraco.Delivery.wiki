## Using Umbraco.Delivery

Build your document types, data types, and site structure as normal in Umbraco. Umbraco.Delivery respects how Umbraco is designed to work.
This package makes a clear distinction between Pages and Blocks, and depending on whether content in the content tree is considered a Page or Block, different rendering options are available.

* **Pages**. Documents within the content tree that have a Template assigned are considered Pages. This means that the document will have an external route (e.g. `/products/my-product`).
* **Blocks**. Documents that do not have a template, or are of type Element in Umbraco are considered blocks. They are a part of a page, do not have an external route and cannot be requested directly. Note that a document that meets the criteria to be a Page can also be considered a Block if it is referenced on a Page as part of its content.

### Get content

[TODO] Depth parameter
[TODO] Forwarded header
[TODO] Include/exclude

If you know a Page's guid and culture then you can fetch the JSON for that page using the following endpoint:

```
/api/{culture}/content/{page id}
```

Example: `/api/en/content/a36277ff-a60b-413a-a3a8-08d0ebe0fb60`

[TODO: this doesn't seem to work] You can also retrieve a Page from the same endpoint by it's route/path:

```
/api/content?path={route}
```

Note that you don't need to specify a culture in this case. The route is always unique across pages and cultures.

You can also retrieve a page's Json by calling the route directly, just as if it were a traditional Umbraco CMS page:

```
https://my.site.com/{route}
```

##### Get children [TODO]
<br>
### Manifest

```
/api/manifest
```

This endpoint is responsible for providing Site configuration data, providing a complete description of every site. The following information is included:

* Culture Information
* Start Page Information
* All page Routes per site

You can optionally select parts of the entire manifest by using a features query string. For example, `/api/manifest?features=startpage` would return only startpage information. `/api/manifest?features=startpage,routes,cultureinfo` returns everything as seen below. Leaving out the features param returns everything too.
[TODO link to example]

### Sitemap

The sitemap for the entire site can be fetched as an XML document on the endpoint `/api/sitemap` or `/api/{culture}/sitemap`
If culture is not included in the path the sitemap will contain the site structure for all languages.
Note that the "Forwarded header" needs to be set in the request to generate a correct sitemap.

##### Exclude items from Sitemap

If a property called `excludeFromSitemap` is created on a Document type as a true/false field, then this document will be excluded from the sitemap.

### Translations

All translations (dictionary items) entered into the CMS can be accessed as a single Jsob array on the endpoint `/umbraco/api/data/translations`. All translations in all languages are returned.

### Robots.txt

If a robots.txt property is configured it can be retrieved in plain text on the endpoint `/api/{culture}/robots/`

### Search
<br>
[TODO]
<br>