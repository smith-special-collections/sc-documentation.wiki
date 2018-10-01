# Page table of contents

[What is multilevel description?](#what-is-multilevel-description)

[Representing multilevel description with archival object component records](#representing-multilevel-description-with-archival-object-component-records)

[Create component records](#create-component-records)

[Edit component records](#edit-component-records)

[Reorder component records](#reorder-component-records)

[Suppress and unsuppress component records](#suppress-and-unsuppress-component-records)

[Delete component records](#delete-component-records)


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
| Component unique identifier | This is required for archival objects with the level Series or Subseries. Enter a unique identifier associated with the level applied to the component record. Do not include the word "Series" or "Subseries," but do include the word "Accession" if appropriate. | **1** or **Accession 2005-A-045** | Y |
| Level | Indicate the hierarchical level of the materials being described. | Series | Y |
| Language | Enter the primary language of the materials being described. | Spanish | Y |
| Publish | Check this box if this component record is ready for publication. This can be checked at any time. | |  |


The mandatory [resource record fields](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Records/_edit) in the dates, extents, agent links, and instances sub-records are also mandatory in the component record, unless the description is provided at a higher level. A scope and content note is mandatory when describing larger units of aggregation, such as with components with a series, subseries, or subgroup designation. The scope and content note is not required at the file or item level.

Description in other notes or subrecords should be provided only when:

1. It provides clarity on permissions and access

2. The decision to describe beyond larger units of aggregation has been made

3. And the description associated with the lower levels are not already provided in higher levels.

Also required is identification of the whole-part relationship of each level to at least the next subsequent level in the multilevel description. This identification can be stated in the arrangement notes, wherein the hierarchical relationship between levels is described, or through the hierarchical representation of levels in a resource record ArchivesSpace.




# Create component records

1. Select the resource or component record to which you would like to add children or sibling component records.

2. On the toolbar above the tree structure, choose either Add Child or Add Sibling. If the record you’ve selected is the top-level resource record, the only option provided will be to add a child component record.

![resource-tree-toolbar](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/resource-tree-toolbar.png)

3. A blank component record will be loaded. Enter description in the mandatory fields, as is outlined above, and other fields, as guided on the [resource record fields](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Records/_edit) page.

![component-new-archival-object](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-new-archival-object.png)

4. Click Save Archival Object. If any required information is missing you will be prompted to enter the information, in order to save the record.


# Edit component records

1. Search or browse to find the resource record to edit.

2. Enter the resource record in edit mode.

![component-edit](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-edit.png)

3. Click on the component record that you would like to edit.

4. Enter additional data or edit data in the component record, and click Save Archival Object.


# Reorder component records

1. In the resource record, on the toolbar above the resource tree structure, click on Enable Reorder Mode.

![component-enable-reorder](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-enable-reorder.png)

2. Each component record will have three columns of dots along the left-hand side of the record row. Place your cursor over the dots the component record you would like to move and click on the record. Note: Multiple component records can be moved at once. To do so, click on the dots of one component record, then, while holding the shift key, click on the dots of the other component records to be moved.

![component-reorder-buttons](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-reorder-buttons.png)

3. Hover the component record over a component record that comes before, after, or will become the parent to the moved component record.

![component-move](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-move.png)

4. You will be prompted to choose whether to 'Add the Items Before' the record hovered over; 'Add Items as Children' to the record hovered over; or 'Add Items After' the record hovered over.

![component-move-destination](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-move-destination.png)

5. Once finished, select Disable Reorder Mode on the toolbar above the resource tree structure.

![component-disable-reorder](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-disable-reorder.png)

# Suppress and unsuppress component records

Only staff with permission to suppress records have the ability to do so. Suppressing records does not remove the record from ArchivesSpace, but it makes accessible and viewable only to staff with permission to view and edit suppressed records. Suppressed records exist as evidence or references when materials or records are transferred, merged, or deaccessioned. Suppressed records may unsuppressed, at which point they will be made accessible and viewable by staff.

1. Search or browse to find resource record in which there are component records to suppress / unsuppress.

2. Enter the resource record in either view or edit mode.

3. Click on the component record you wish to suppress / unsuppress.

4. To suppress the record: On the record toolbar, select the button Suppress. You will be asked to confirm the suppression of the record. Select Suppress.

![component-suppress](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-suppress.png)

![component-suppress-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-suppress-confirm.png)

To unsuppress the record: On the record toolbar, select the button Unsuppress. You will be asked to confirm the unsuppression of the record. Select Unsuppress.

![component-unsuppress](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-unsuppress.png)

![component-unsuppress-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-unsuppress-confirm.png)


# Delete component records

Deleted records are permanently removed from the database.

1. Search or browse to find resource record from which you will be deleting component records.

2. Enter the resource record in either view or edit mode.

3. Click on the component record that you would like to delete.

4. On the record toolbar, select the button Delete. You will be asked to confirm the deletion of the record. Select Delete.

![component-delete](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-delete.png)

![component-delete-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/component-delete-confirm.png)