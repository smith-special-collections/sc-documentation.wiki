# Page table of contents
[Browse](#browse)

[Search](#search)
 - [Basic search](#basic-search)
 - [Advanced search](#advanced-search)
 - [Search tips](#search-tips)

***


# Browse
Staff are able to browse multiple different record types in ArchivesSpace. 

![](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/browse.png)

By choosing to browse records under a specific type, all records of that type will be returned via a results page, where staff may filter, facet, or sort results to find a specific record to view, edit, or delete.

To filter results, staff may filter by text, using the search box to the left of the results. Or staff may choose a facet to narrow down results based on the categories made available by ArchivesSpace. 

![browse-results](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/browse-results.png)

To sort the results, staff can click on the column headers in the results table, or choose an attribute to sort by via the Sort By drop-down menu at the top-right of the results table.

![browse-results-sort-by](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/browse-results-sort-by.png)






# Search
There are two options for searching from the repository’s main toolbar: keyword and advanced search. The search you conduct is limited to the records of the repository you are in. For example, if you are in the College Archives repository, your search will only bring up records for College Archives resources, accessions, agents, etc. The search results will pull up records that contain matching text. 

Like the browse results page, staff may filter, facet, or sort results to find a specific record to view, edit, or delete.

To filter results, staff may filter by text, using the search box to the left of the results. Or staff may choose a facet to narrow down results based on the categories made available by ArchivesSpace. 

To sort the results, staff can click on the column headers in the results table, or choose an attribute to sort by via the Sort By drop-down menu at the top-right of the results table.


(Note: The slides for the introduction to basic searches in ArchivesSpace may be found [here](https://docs.google.com/a/smith.edu/presentation/d/1iCeR6xHHobMpGvxGHhT9tM2UJrpicRoynqPxy_3462s/edit?usp=sharing). Notes for the session are provided in the notes section of each slide.)



## Basic search
To perform a basic keyword search, staff should enter the term in the search box on the main ArchivesSpace toolbar.

![search-basic](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/search-basic.png)

If staff are looking to find a specific phrase or identifier, it should be encapsulated in quotation marks in the search box. For example, for

1. Accession 2016-A-0058 --> enter "2016-A-0058"
2. Boden Sandstrom papers --> enter "Boden Sandstrom papers" or "SSC-MS-00745"
3. Archival object records related to Ivy Day --> enter "ivy day" and, on the search results page, choose the facet "Archival Object" under Record Type.

## Advanced search
An advanced search allows staff to perform and receive a much narrower set of search results by allowing them to 

1. Specify which fields are being searched for specific terms
2. Specify terms to not search
3. Specify which results to return according to when an ArchivesSpace record was created or modified
4. Specify whether to return published and/or suppressed records

To perform an advanced search:

1. Click on the down arrow on the ArchivesSpace toolbar search box.

![search-advanced](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/search-advanced.png)

2. Specify if performing a text, boolean, or date search, and enter term or value in search field. Staff can add as many search fields as need be.

![search-advanced-fields](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/search-advanced-fields.png)

3. Click Search to return results.


## Search tips

* [Wildcard searches](#wildcard-searches)
* [Fuzzy searches](#fuzzy-searches)
* [Proximity searches](#proximity-searches)
* [Range searches](#range-searches)
* [Boosting a Term](#boosting-a-term)

The Apache Lucene wiki has a [page for conducting more advanced search queries](http://lucene.apache.org/core/3_5_0/queryparsersyntax.html) and is a great resource for Special Collections staff. Examples from this linked page are shared below:

## Wildcard searches
Lucene supports single and multiple character wildcard searches within single terms (not within phrase queries).

To perform a single character wildcard search use the "?" symbol.

To perform a multiple character wildcard search use the "*" symbol.

The single character wildcard search looks for terms that match that with the single character replaced. For example, to search for "text" or "test" you can use the search:

     te?t

Multiple character wildcard searches looks for 0 or more characters. For example, to search for test, tests or tester, you can use the search:

     test*

You can also use the wildcard searches in the middle of a term.

     te*t

Note: You cannot use a * or ? symbol as the first character of a search.


## Fuzzy searches
Lucene supports fuzzy searches based on the Levenshtein Distance, or Edit Distance algorithm. To do a fuzzy search use the tilde, "~", symbol at the end of a Single word Term. For example to search for a term similar in spelling to "roam" use the fuzzy search:

     roam~

This search will find terms like foam and roams.

Starting with Lucene 1.9 an additional (optional) parameter can specify the required similarity. The value is between 0 and 1, with a value closer to 1 only terms with a higher similarity will be matched. For example:

     roam~0.8

The default that is used if the parameter is not given is 0.5.


## Proximity searches
Lucene supports finding words are a within a specific distance away. To do a proximity search use the tilde, "~", symbol at the end of a Phrase. For example to search for a "apache" and "jakarta" within 10 words of each other in a document use the search:

     "jakarta apache"~10


## Range searches
Range Queries allow one to match documents whose field(s) values are between the lower and upper bound specified by the Range Query. Range Queries can be inclusive or exclusive of the upper and lower bounds. Sorting is done lexicographically.

     mod_date:[20020101 TO 20030101]

This will find documents whose mod_date fields have values between 20020101 and 20030101, inclusive. Note that Range Queries are not reserved for date fields. You could also use range queries with non-date fields:

     title:{Aida TO Carmen}

This will find all documents whose titles are between Aida and Carmen, but not including Aida and Carmen.

Inclusive range queries are denoted by square brackets. Exclusive range queries are denoted by curly brackets.


## Boosting a term
Lucene provides the relevance level of matching documents based on the terms found. To boost a term use the caret, "^", symbol with a boost factor (a number) at the end of the term you are searching. The higher the boost factor, the more relevant the term will be.

Boosting allows you to control the relevance of a document by boosting its term. For example, if you are searching for

     jakarta apache

and you want the term "jakarta" to be more relevant boost it using the ^ symbol along with the boost factor next to the term. You would type:

     jakarta^4 apache

This will make documents with the term jakarta appear more relevant. You can also boost Phrase Terms as in the example:

     "jakarta apache"^4 "Apache Lucene"

By default, the boost factor is 1. Although the boost factor must be positive, it can be less than 1 (e.g. 0.2)