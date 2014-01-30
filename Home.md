Shine is a web UI for browsing the contents of a Solr server. It is specifically designed to explore a search server populated with web archive data using the [warc-discovery](https://github.com/ukwa/warc-discovery) indexer (indeed, that project contains a copy of this one in a git subtree).

The aim of this project is to facilitate both faceted searching and more sophisticated trend analysis of web archive content. It also provides a basis on which to build various kinds of visualisations or other projections of the underlying dataset.

Features
--------

* Faceted Search UI (similar to that already deployed at the library)
* Trend Analysis UI (similar in spirit to the [Google Books NGram Viewer](https://books.google.com/ngrams)
* TBA...

Developing Shine
----------------

This is a Play Framework application, largely written in Java.

* [[Getting Started]]
* [[Specification]]

Getting Started
---------------

TBD: This should be fleshed out into a separate page:

 * Checkout and build warc-discovery
 * Spin up a test server as indiciated in warc-discovery/warc-solr-test-server
 * Use the warc-indexer JAR to load test ARCs/WARCs into the server.
 * Poke around in Solr built-in UI to check that worked.
 * Then configure this project to point at the solr server
 * play run
 * example behaviour

Trend Analysis Specifications
-----------------------------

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
* Advanced search UI, modelled on Google Advanced Search etc.
* [more crawl dates] instead of just [more]
* Automatically limit to before seven-day embargo
* Personal collections a la sounds.bl.uk etc.
* Drop/clarify search/browse functionality.
* More sorting options? Alphanumeric, crawl date.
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
