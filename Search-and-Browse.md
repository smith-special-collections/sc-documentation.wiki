# Browse
TEXT HERE

# Search
The slides for the introduction to basic searches in ArchivesSpace may be found [here](https://docs.google.com/a/smith.edu/presentation/d/1iCeR6xHHobMpGvxGHhT9tM2UJrpicRoynqPxy_3462s/edit?usp=sharing). Notes for the session are provided in the notes section of each slide.

There are two options for searching from the repository’s home screen: keyword and advanced search. The search you conduct is limited to the records of the repository you are in. For example, if you are in the College Archives repository, your search will only bring up records for College Archives resources, accessions, agents, etc.

TEXT HERE

# Search tips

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