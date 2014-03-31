Faceted Search UI Specification
-------------------------------

Similar to [the current AADDA Search view](http://www.webarchive.org.uk/aadda-discovery/search), but also taking Amazon's faceted browsing UI as a guide.

![Faceted Search UI](https://raw.github.com/wiki/ukwa/shine/sketches/faceted-search-v1.jpg)

* Main Result Column
    * Reset should be joined to Search in the query bar and should only reset the query, not the facets.
    * The 'Sort By' drop down should include all value combinations as individual items. 'Crawl Date Ascending, Crawl Date Descending, Sentiment Ascending Sentiment Descending, ...'
    * The paging must limit the depth to which we allow the user to descend, as otherwise Solr starts to fall over. The Pager should only show ten page numbers at once, and should only allow 50 pages to be viewed. On the last page of results, you should instead get a warning that you can't page any deeper.
* Facet Column
    * This should not use the current accordion markup, and should behave more like Amazon.
    * The default facets should turn up and show the five most popular facet values by default. Via configuration, it should be possible to decide to sort facets by value or by count, and to decide how many to show by default.
    * Clicking on 'Show More' should slide out to reveal more facet values, up to some per-facet configurable limit.
    * Clicking on 'Add' should bring up a little search box that lets you search for facet values to add to the list (by clicking on the tick mark)
    * All listed facets can be used to include or exclude results. i.e. (+) means include results matching this facet, and (-) means exclude results with this facet.
    * Multiple facets already work as follows - all (+) facets are combined as OR, and all (-) facets are combined as AND. i.e. it's either 'include results with facet values X OR Y OR Z' or it's 'exclude results where the facet values are NOT( X AND Y AND Z)'.
    * It makes no sense to combined include/exclude modes and therefore, if you click on the (+), then all the (-) should disappear for that facet, and vice versa.
    * The dropdown button at the bottom should allow other facets of potential interest to be selected from a menu. This menu should probably have two levels to group similar facets together.
    * There should be a 'reset all facets' button near the bottom (omitted from drawing).

### Advanced Search UI ###

To ease query construction, the idea is to have an 'Advanced Search' page that helps you construct a more complex query, and drops you into the Faceted Search UI with those query terms. Wherever possible, all Advanced Search fields should use AJAX background queries to auto-suggest valid values. The Advanced Search fields are:

* Resource [FIELD]s containing the term: TEXT FIELD, MATCH TYPE
    * Allow individual fields to be searched, including a 'full text' option.
    * Match type should be things like 'contain all of' i.e. 'AND', 'contains any of' i.e. 'OR', 'exact match' i.e. 'phrase search'. c.f. the [UKWA Search Help][1]
    * Allow other field/value combinations to be added? Complex, see note below.
* Resources containing both terms: TEXT FIELD, TEXT FIELD, PROXIMITY (optional)
    * To support phrase proximity search, as outlined [in the UKWA Search Help][1]
    * If there is no PROXIMITY, then this is just an AND query.
    * If there is a PROXIMITY, then this should implement the appropriate query syntax.
* Date the resources were crawled: DATE RANGE
    * This should select a date range for the crawl_date or crawl_dates field (configurable).
* Date the resources were *first* crawled: DATE RANGE
    * This should select a date range for the crawl_date field - only enabled if the previous field is configured to use 'crawl_dates'.
* Resources hosted on: TEXT FIELD
    * The text-field should match the values in the 'host', 'domain' or 'public_suffix' fields.
* Resources that link to: TEXT FIELD
    * The text-field should match the values in the 'url', 'host', 'domain' or 'public_suffix' fields.

Ideally, this would be as some kind of query builder, allowing multiple queries of each type, with various degrees of AND/OR operators on top. This would not be compatible with the Faceted Search UI so would need it's own results page. This it probably too complex for the first iteration.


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


Norm
----
Just a note to address the awkward issue of normalisation of trends. When looking at formats, it was difficult to fully correct for the biases due to the way in which the collection changes size, i.e. a growing internet, versus changes/variations in crawling activity. The most reliable baseline I found was to compute trends relative to the number of HTML documents, but how best to correct for these biases is an open question, I think.

The search UI should be built with this in mind, and offer a number of normalisation options, not just absolute or relative number of matches per year.

c.f. http://www.webarchive.org.uk/aadda-discovery/browse?f[0]=content_type_norm%3A%22html%22 

#### Biases

The uncrawlable, and the uncrawled.

Thanks Peter for confirming that 2009 is in many respects a blip year and for suggesting using the html stats as a base comparator.  Martin you are right to identify that in the figures for both overall yearly numbers and html numbers there is a significant drop in the two years of 2005 and 2006 from a peak in 2004 before the numbers go back up in 2007 to roughly what they were in 2004. Although 2009 has another significant drop. I suspect, and Peter may or may not be able to confirm this, that this trend unfortunately has no relation at all with the growing size of the UK registry more generally, but is to do with the way and the amounts of the overall data that was trawled. 

 

If I am surmising correctly than one cannot make judgements on the increase or decrease in the number of hits of a term such as 'public health' in comparison to the overall increase in sites year on year in the UK registry.  This is a real shame because unless there are ways to 'correct' the AADDA data to compensate for the 'trawling weaknesses' then basic quantitative comparative analysis of the type that you are trying to do Martin cannot be done using the Dark Domain. Sorry for sounding so negative - that is not at all my intention, but I would hate to see incorrect conclusions emerging from a misunderstanding of the data and any analysis of it.

### Concordance Views ###

* [An example](https://twitter.com/ianmilligan1/status/418847681260163072)
* [AntCont screenshots](http://www.antlab.sci.waseda.ac.jp/antconc_screenshots.html)
    * [Alignments](http://www.antlab.sci.waseda.ac.jp/screenshots/antconc_win_7_1.png)
    * [Barcodes](http://www.antlab.sci.waseda.ac.jp/screenshots/antconc_win_7_2.png)


[1]: http://www.webarchive.org.uk/ukwa/info/searchHelp
