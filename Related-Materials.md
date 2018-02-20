When a collection is related to other collections in the Smith College Special Collections, provide the name of the collection, a link to the finding aid to the related collection, and a brief explanation of how the materials are related, if it is not readily apparent.

While we are still publishing finding aids in Asteria, the best way to do this is through a "Related Materials Note" at the collection level, containing `<extref>` links to the related collections.

If there are multiple related collections, it may be useful to present them as a list. In order to do this, use the `<list>` and `<item>` elements in the note.

Here is an example of a bulleted list with links to other collections in Asteria:

`Related materials may be found in the following collections at Smith College Special Collections: 
<list> 
  <item><extref href="https://asteria.fivecolleges.edu/findaids/sophiasmith/mnsss585.html">Nanette K. Gartrell papers</extref></item> 
  <item><extref href="https://asteria.fivecolleges.edu/findaids/sophiasmith/mnsss511.html">Joan E. Biren papers</extref></item> 
  </list>`