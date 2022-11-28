This package will add a REST-like content delivery API to Umbraco CMS. It provides a number of API endpoints to access content, search, and other functions.

## Design Goals

* **Minimal Installation and Configuration requirements**. As far as possible, you should be able to Install Kruso.Umbraco.Delivery and start developing.
* **Respect how Umbraco works**. Use umbraco as you would expect as a content editor or developers. Kruso.Umbraco.Delivery will only return Json for a page if you want it to.
* **Performance**. Json documents should be returned fast and Umbraco should continue to scale well.
* **Support Small Sites and Large**. Many smaller sites use Umbraco as a place to implement other backend functions not related to the CMS, such as fetching data from external system. Allow developers to modify the Json data to include custom data.

## Main features

* **Access your content** in either Json or Html depending on your needs and allow the Json output to be modified or enriched. Clients can choose which fields and how much data should be returned.
* **Fully support Search** using Umbraco's Examine API and allow developers to register their own endpoints powered by search.
* **Provide SEO support**. Get an [XML sitemap](#sitemap), robots.txt and support Umbraco's handling of alternative urls
* Return all **Translations **set up in Umbraco as Json.
* Supports multiple sites (in multiple languages) without the need for additional host names for your Umbraco instance.
* Get **information about sites**, languages, pages and routes through an API endpoint.

As far as possible Umbraco.Delivery will work out of the box without further configuration, even for a multi-site and multi-language setup.


