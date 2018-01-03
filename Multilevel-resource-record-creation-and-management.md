**Page table of contents**

[What is multilevel description?](#what-is-multilevel-description)

[What is required in an archival object component record?](#what-is-required-in-an-archival-object-component-record)

[Create archival object component records](#create-archival-object-component-records)


***
# What is multilevel description?

Multilevel descriptions describe archival materials beginning at any level (e.g. collection level, record group level, etc.) and must include at least one sublevel. For example, a collection level resource is considered to be multilevel if it includes, at least, a series. 

The International Council on Archives’ (ICA) General International Standard Archival Description (ISAD(G)) outlines four fundamental rules to apply when establishing a hierarchy of description. They are shared below and are also linked to in the document above:

* Rule 2.1: Description from the general to the specific
  * Purpose: To represent the context and the hierarchical structure of the fonds and its parts.
  * Rule: At the fonds level give information for the fonds as a whole. At the next and subsequent levels give information for the parts being described. Present the resulting descriptions in a hierarchical part-to-whole relationship proceeding from the broadest (fonds) to the more specific.
* Rule 2.2: Information relevant to the level of description
  * Purpose: To represent accurately the context and the content of the unit of description.
  * Rule: Provide only such information as is appropriate to the level being described. For example, do not provide detailed file content information if the unit of description is a fonds; do not provide an administrative history for an entire department if the creator of a unit of description is a division or a branch.
* Rule 2.3: Linking of descriptions
  * Purpose: To make explicit the position of the unit of description in the hierarchy.
  * Rule: Link each description to its next higher unit of description, if applicable, and identify the level of description.
* Rule 2.4: Non-repetition of information
  * Purpose: To avoid redundancy of information in hierarchically related archival descriptions
  * Rule: At the highest appropriate level, give information that is common to the component parts. Do not repeat information at a lower level of description that has already been given at a higher level.

# What is required in an archival object component record?

The top level of DACS-compliant multi-level required resource record requires the following elements to be entered: 

* Identifier (DACS 2.1)
* Title (DACS 2.3)
* Dates subrecord (DACS 2.4)
* Extents subrecord (DACS 2.5)
* Language (DACS 4.5)
* Level of description

Other fields are required at specific levels:

* Name of creator(s) (DACS 2.6)
  * At subsequent levels, this is only required if the agent(s) responsible for creation or accumulation of material at the subsequent level differs from the higher level. See ISAD(G) rule 2.4.

* Scope and content (DACS 3.1)
  * Scope and content notes are typically necessary for large units of aggregation and are not required at the file or item level.

Also required is identification of the whole-part relationship of each level to at least the next subsequent level in the multilevel description. This identification can be stated in arrangement notes, wherein the hierarchical relationship between levels is described, or through the hierarchical representation of levels in a resource record ArchivesSpace.

Akin to the rules laid out in ISAD(G), DACS establishes that subsequent levels of description (e.g. series, subrecord group, subseries, etc.) should include all of the elements used at higher levels, unless information is the same as that of a higher level or if it is desirable to provide more specific information. The example given in the Notes Fields section models this well:

In the Women of Rock Oral History Project oral histories, the conditions governing use element has the following description at the collection level:

_Copyright to most oral histories is held by Tanya Pearson until 2025. After 2025, copyright will pass to Smith College._

At narrower levels of arrangement, for this specific collection at the item level, a more detailed conditions governing use statement is given for each oral history:

_Copyright to this oral history is owned by Tracy Bonham until 2025; after that time, copyright will transfer to Smith College._


