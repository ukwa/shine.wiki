Faceted Search UI Specification
-------------------------------

Similar to [the current AADDA Search view](http://www.webarchive.org.uk/aadda-discovery/search), but also taking Amazon's faceted browsing UI as a guide.

![Faceted Search UI](https://raw.github.com/wiki/ukwa/shine/sketches/faceted-search-v1.jpg)

### Advanced Search UI ###

To easy query construction, the idea is to have an 'Advanced Search' page that helps you construct a more complex query, and drops you into the Faceted Search UI with those query terms. Wherever possible, all Advanced Search fields should use AJAX background queries to auto-suggest valid values. The Advanced Search fields are:

* Date the resources were crawled: DATE RANGE
    * This should select a date range for the crawl_date or crawl_dates field (configurable).
* Date the resources were *first* crawled: DATE RANGE
    * This should select a date range for the crawl_date field - only enabled if the previous field is configured to use 'crawl_dates'.
* Resources hosted on:
    * The text-field should match the values in the 'host', 'domain' or 'public_suffix' fields.
* Resources that link to:
    * The text-field should match the values in the 'url', 'host', 'domain' or 'public_suffix' fields.




Trend Analysis UI Specification
-------------------------------

To extend the ideas sketched out in the [AADDA Explore view](http://www.webarchive.org.uk/aadda-discovery/browse), but to be more visually driven (like the Google Books Ngram Viewer) rather than list-oriented (like the Faceted Search mode).

It should be possible to switch over to the Faceted Search mode from the Trend Analysis mode, in order to dig down into the individual results behind the overall trend lines.

### Normalisation ###

Just a note to address the awkward issue of normalisation of trends. When looking at formats, it was difficult to fully correct for the biases due to the way in which the collection changes size, i.e. a growing internet, versus changes/variations in crawling activity. The most reliable baseline I found was to compute trends relative to the number of HTML documents, but how best to correct for these biases is an open question, I think.

The search UI should be built with this in mind, and offer a number of normalisation options, not just absolute or relative number of matches per year.

c.f. http://www.webarchive.org.uk/aadda-discovery/browse?f[0]=content_type_norm%3A%22html%22 

Ideas
-----
* OpenSearch support
* Facets on left (done on LDWA)
* Show number of results.
* Boost matching homepages.
* Number search results.
* Collection should be a facet.
* Advanced search UI, modelled on Google Advanced Search etc (what fields should be in Advanced Search?)
* [more crawl dates] instead of just [more]
* Automatically limit to before seven-day embargo
* Personal collections a la sounds.bl.uk etc.
* Drop/clarify search/browse functionality.
* More sorting options? Alphanumeric, crawl date (added title|content|crawl date|domain|score sorting)
* Browse, e.g. dates URL ???
* FAQ: Why is it all so new!? (hint changed items)
* Normalise by number of requests? i.e. attempt to compensate for crawl config?
* Mouse-over provenance information in Wayback? Documentary context/annotations?
* Implement using standard annotation tools?

### Concordance Views ###

* [An example](https://twitter.com/ianmilligan1/status/418847681260163072)
* [AntCont screenshots](http://www.antlab.sci.waseda.ac.jp/antconc_screenshots.html)
    * [Alignments](http://www.antlab.sci.waseda.ac.jp/screenshots/antconc_win_7_1.png)
    * [Barcodes](http://www.antlab.sci.waseda.ac.jp/screenshots/antconc_win_7_2.png)
