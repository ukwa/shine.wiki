* [Faceted Search](#faceted-search)
* [Advanced Search](#advanced-search)
* [Collections View](#collections-view)
* [Trend Analysis](#trend-analysis)

Faceted Search
--------------

Similar to [the current AADDA Search view](http://www.webarchive.org.uk/aadda-discovery/search), but also taking Amazon's faceted browsing UI as a guide.

![Faceted Search UI](https://raw.github.com/wiki/ukwa/shine/sketches/faceted-search-v1.jpg)

* Main Result Column
    * Reset should be joined to Search in the query bar and should only reset the query, not the facets.
    * The 'Sort By' drop down should include all value combinations as individual items. 'Crawl Date Ascending, Crawl Date Descending, Sentiment Ascending Sentiment Descending, ...'
    * The paging must limit the depth to which we allow the user to descend, as otherwise Solr starts to fall over. The Pager should only show ten page numbers at once, and should only allow 50 pages to be viewed. On the last page of results, you should instead get a warning that you can't page any deeper.
* Facet Column
    * This should not use the current accordion markup, and should behave more like LinkedIn (see below).
    * The default facets should turn up and show the five most popular facet values by default. Via configuration, it should be possible to decide to sort facets by value or by count, and to decide how many to show by default.
    * Clicking on 'Show More' should slide out to reveal more facet values, up to some per-facet configurable limit.
    * Clicking on 'Add' should bring up a little search box that lets you search for facet values to add to the list (by clicking on the tick mark)
    * All listed facets can be used to limit results. i.e. a ticked checkbox means include results matching this facet.
    * Multiple facets already work as follows - all (tick) facets are combined as OR.
    * We should also allow a selection to be inverted, instead of presenting both inclusion and exclusion checkboxes. Clicking this would flip from 'include results with facet values X OR Y OR Z' to 'exclude results where the facet values are NOT( X AND Y AND Z)' or back again..
    * The dropdown button at the bottom should allow other facets of potential interest to be selected from a menu. This menu should probably have two levels to group similar facets together.
    * There should be a 'reset all facets' button near the bottom (omitted from drawing).


![LinkedIn search before clicking +Add](https://raw.github.com/wiki/ukwa/shine/sketches/LinkedIn-Search-1.png)

![LinkedIn search after clicking +Add](https://raw.github.com/wiki/ukwa/shine/sketches/LinkedIn-Search-2.png)


Advanced Search UI
------------------

To ease query construction, the idea is to have an 'Advanced Search' page that helps you construct a more complex query, and drops you into the Faceted Search UI with those query terms. Wherever possible, all Advanced Search fields should use AJAX background queries to auto-suggest valid values. The initial suggestion for the Advanced Search fields are (based on user feedback):

* Full text
* Website Title
* Page Title
* Name (personal and corporate)
* URL
* File format
* Collection
* Crawl date range (this should select a date range for the crawl_date or crawl_dates field).
* Resources hosted on (should match the values in the 'host', 'domain' or 'public_suffix' fields).
* Resources that link to (should match the values in the 'url', 'host', 'domain' or 'public_suffix' fields).

Each of these fields should be searchable in a number of ways, based on a user-selectable 'match type', These should include (c.f. the [UKWA Search Help][1]):

* 'contain all of' (i.e. 'AND')
* 'contains any of' (i.e. 'OR') '
* 'exact match' (i.e. 'phrase search')
* 'proximity search' (i.e. add another text field and a numeric proximity field - i.e. if there is no proximity, then this is just an AND query, otherwise this should implement the appropriate query syntax).

This should be as some kind of query builder, allowing multiple queries of each type, with various degrees of AND/OR operators on top. This may not be compatible with the Faceted Search UI so would probably need it's own results page. 


Collections View
----------------

For Solr documents that have the ```collection```/```collections``` fields populated, we wish to provide a user-friendly browser for this content.  We allow an arbitrary hierarchy of collections to be created, so the ```collection``` field is used to reflect the 'top-level' collections that an item belongs to, while the ```collections``` field reflects the leaves of the collections that the item belongs too.

Therefore, our requirement is for a 'browse' tab that exposes the top-level collections. Clicking those collections should allow you to browse the distinct URLs within each, along with any sub-collections. The UI should also offer a way to switch to the faceted search UI with the current collection already selected as a category (i.e. 'search within').

Note that this functionality also depends on the collection-indexing functionality from ```webarchive-discovery``` project, which is currently being refactored into the ```warc-annotation``` component on the 2.0.x development branch.


Trend Analysis
--------------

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
