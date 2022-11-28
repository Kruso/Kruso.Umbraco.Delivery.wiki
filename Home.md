This package will add a REST-like content delivery API to Umbraco CMS. It provides a number of API endpoints to access content, search, and other functions.

## Main features

* Access [content](#content) in various ways. There are several ways to tweak the outputted json and how deep content structure that will be returned.
* Get an [XML sitemap](#sitemap).
* Return robots.txt content
* Return all Translations set up in Umbraco. [TODO: is this still valid?]
* Search among content, and the possibility to tweak how your content gets indexed.
* Supports multiple sites (in multiple languages) without the need for addtional host names for your Umbraco instance.
* Supports "hybrid mode". A page can be returned as a traditional page, or as Json.
* Get information about sites and languages, and get all available routes for all documents.

As far as possible Umbraco.Delivery will work out of the box without further configuration, even for a multi-site and multi-language setup.


