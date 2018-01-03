**Page table of contents**

[What is multilevel description?](#what-is-multilevel-description)

[Representing multilevel description with archival object component records](#representing-multilevel-description-with-archival-object-component-records)

[Create component records](#create-component-records)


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

Akin to the rules laid out in ISAD(G), DACS establishes that subsequent levels of description (e.g. series, subrecord group, subseries, etc.) should include all of the elements used at higher levels, unless information is the same as that of a higher level or if it is desirable to provide more specific information. For example, in the Women of Rock Oral History Project oral histories, the conditions governing use element has the following description at the collection level:

_Copyright to most oral histories is held by Tanya Pearson until 2025. After 2025, copyright will pass to Smith College._

At narrower levels of arrangement, for this specific collection at the item level, a more detailed conditions governing use statement is given for each oral history:

_Copyright to this oral history is owned by Tracy Bonham until 2025; after that time, copyright will transfer to Smith College._


# Representing multilevel description with component records

A component record allows for staff to describe the intellectual and physical parts that make up a collection. Component records may be created a to describe materials at multiple levels: series, subseries, subgroup, file, item.

The following fields are mandatory in a component record. However, keep in mind Rule 2.4: Non-repetition of information. If description is given at a higher level of description and it applies to the archival object being described, it does not need to be repeated at the lower level.

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title: [DACS 2.3](https://www2.archivists.org/standards/DACS/part_I/chapter_2/3_title) | Devise a title that portrays the intellectual content and type of the materials being described. For born-digital materials, ensure that the title does not describe the physical carrier of the born-digital materials, e.g. 3 flash drives. | Reports on missionary work | Y |
| Component unique identifier | This is required for archival objects with the level Series. Enter a unique identifier associated with the level applied to the component record. | For integrated accessions, **2005-A-045** OR for a series, **1** | Y |
| Level | Indicate the hierarchical level of the materials being described. | Series | Y |
| Language | Enter the primary language of the materials being described. | Spanish | Y |
| Publish | Check this box if this component record is ready for publication. This can be checked at any time. | |  |


The mandatory [resource record fields](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Record-Fields/_edit) in the dates, extents, agent links sub-records are also mandatory in the component record, unless the description is given at a higher level. A scope and content note is mandatory when describing larger units of aggregation, such as with components with a series, subseries, or subgroup designation. The scope and content note is not required at the file or item level.

Also required is identification of the whole-part relationship of each level to at least the next subsequent level in the multilevel description. This identification can be stated in the arrangement notes, wherein the hierarchical relationship between levels is described, or through the hierarchical representation of levels in a resource record ArchivesSpace.




# Create component records

1. Select the resource or component record to which you would like to add children or sibling component records.

IMG HERE

2. On the toolbar above the tree structure, choose either Add Child or Add Sibling. If the record you’ve selected is the top-level resource record, the only option provided will be to add a child component record.

IMG HERE

3. A blank component record will be loaded. Enter description in the mandatory fields, as is outlined above, and optional fields, as outlined on the [resource record fields](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Record-Fields/_edit) page. in information, as is required of DACS multilevel descriptions, as well as any additional information about container and digital object instances, locations, and notes. 