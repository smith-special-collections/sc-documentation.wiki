In [Accession Records](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Record-Fields) and and [Resource Records](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Record-Fields), the dates sub-record identifies and records the date(s) that pertain to the creation, assembly, accumulation, and/or maintenance and use of the materials being described. Special Collections staff are required, at minimum, to enter the dates of creation for the materials described, though other types of dates may be recorded.

In [Agent Records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-Record-Fields), Dates sub-records are used to record the [dates of existence](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-Record-Fields#dates-of-existence-sub-record) and [dates of name use](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-Record-Fields#dates-of-name-use-sub-record), if these are known.


| Field | Description | Example | Visible in PUI |
| ------------- | ------------- | ------------- | ------------- |
| Label | Choose 'Creation' from the menu to enter the single date or inclusive range of dates during which the materials in the accession were created. | | N |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression. Dates should be formatted as specified in DACS 2.4. Follow guidance for [undated materials](https://github.com/smith-special-collections/sc-documentation/wiki/Undated-materials). Do not use circa, ca. or other abbreviations or non-English terms; use "approximately," "about" or other plain-language words. | 2006 April-2009 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If a range, choose Inclusive Dates, which is typically what will be used in Special Collections, or Bulk Dates, as is appropriate. | | N |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 2006-04 | N |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |
