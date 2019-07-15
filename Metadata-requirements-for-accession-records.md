ArchivesSpace is our system of record for information about accessions of materials in Special Collections. See the [guidance on creating ArchivesSpace accession records](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-records) for specific instructions for creating content for each of these fields.

The following charts shows which fields in an accession record must be filled in before an accession is considered complete, depending on whether it is an accession consisting of a rare book purchase, or an accession consisting of archival or manuscript materials. 

Although the collection steward may choose to add any of the information prior to handing off to the accessioning archivist, there are a few required fields for which the collection steward is responsible. These fields are in **bold** below. A collection steward may be responsible for initially providing a piece of information identified below, but it is ultimately the accessioning archivist's responsibility to make sure that all fields are completed accurately.

The term "Accessioning Staff" below is used to refer to the archivist or librarian who is responsible for accessioning the materials. For fully digital accessions, this will be the Digital Preservation Archivist, while for fully non-digital accessions, it will be the Accessioning Archivist, and for mixed collections it will be a combination of both.

## Requirements for Accessions of Archival and Manuscript Materials
| ArchivesSpace Field  | Who Initially Responsible  | Mandatory/Optional  | Notes  |
|---|---|---|---|
| Title  | Accessioning Staff  | Mandatory  |   |   
| **Identifier**  | **Collection Steward or Accessioning Staff**  | **Mandatory**  | |   
| Accession Date  | Accessioning Staff | Mandatory  | ArchivesSpace will not allow the Collection Steward to save a new accession record without entering something in this field. However, it is the Accessioning Staff's responsibility to ensure this field is updated with an accurate accession date.   |  
| Content Description | Accessioning Staff | Mandatory for archival materials, not applicable for published books in MRBC. | Follow guidance for [Scope and Content notes](https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) |
| Condition Description | Accessioning Staff | Mandatory for archival materials if there are any condition issues. Do not use for bibliographic materials in the MRBC. | If a problem is noted in a condition description note, an [assessment record](https://github.com/smith-special-collections/sc-documentation/wiki/Assessment-records) with a Conservation Issue sub-record must also be created |
| Disposition | Accessioning Archivist | Mandatory if the accession is dispersed to more than a single collection or organizational location. | MRBC collections that contain both books and archival material must include this note. This is not required for a collection of books that will be individually cataloged in the MRBC. |
| **Provenance** | **Collection Steward** | **Required**| |
| **Retention Rule** | **Collection Steward or Accessioning Staff** | **Mandatory for records of Smith College covered by the records retention policy, strongly encouraged for all others. MRBC books are assumed to have been acquired to support curricular needs unless otherwise indicated in this field.** | |
| **Acquisition Type** | **Collection Steward or Accessioning Staff** | **Mandatory** | |
| Resource Type | Accessioning Staff | Mandatory | |
| Restrictions Apply Checkbox | Accessioning Archivist | Mandatory if applicable | | 
| Access Restrictions Checkbox and Note | Accessioning Archivist | Mandatory for all archival collections. Optional for published books in MRBC | It may be expedient to use boilerplate [conditions governing access language](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access) here so that it can be copied directly into the relevant resource record |
| Use Restrictions Check Box and Note | Accessioning Archivist | Mandatory for gifts and purchases from archival creators | Note whether the creator/donor retained copyright, applied a CC license, etc. in the terms of the deed of gift. It may be expedient to enter [conditions governing use language](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use) here so that it can be copied directly into the relevant resource record |
| Creation Dates | Accessioning Archivist | Mandatory | |
| Extent | Accessioning Archivist | Mandatory | |
| **Agent: Source** | **Collection Steward or Accessioning Staff** | **Mandatory** | Should include relator term and contact information |
| Agent: Creator | Accessioning Archivist | Mandatory | Should include relator term |
| Agent: Subject | Accessioning Archivist | Mandatory if applicable. Do not use for published books in the MRBC | |
| Subjects | Accessioning Archivist | Mandatory genre/form terms in particular cases | The following terms must be added if applicable: Electronic records, Oral histories, Photographs, Publications, Sound recordings, Motion Pictures, Video Recordings |
| Related Resources | Accessioning Archivist | Mandatory if applicable | |
| Related Accessions | Accessioning Archivist | Mandatory if applicable | Bibliographic accession lots in the MRBC are broken down to individual works in related accession records. | 
| Instances | Accessioning Archivist | Mandatory for all top-level containers for non-digital accessions or portions. Do not use for published books in the MRBC. | This should be entered as soon as possible in the process so that locations during accessioning can be tracked |
| Digital Object Instance | Digital Preservation Archivist | Mandatory for digital accessions or portions |Create a digital object record for the whole digital accession--preservation and access files in storage |
| Event | Digital Preservation Archivist |Mandatory if applicable |Record transfers, media reformatting and web captures |
| **Classification** | **Collection Steward** | **Mandatory for CA, not used otherwise** | |
| Payment | Accessioning Archivist | Mandatory if applicable |

## Accession Event sub-record

Other events are optional but when an accession record has been checked for completeness by the Accessioning Archivist an "Accession" event must be added.

* Click Add Event in upper right corner of accession record

* Select the Accession for the Event type

* Fill in the Event record fields.  The table below shows fields specific for an Accession event.

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Type | Select "Accession" | |
|**Event Date/Time** | ||
|Label|Select "Event" ||
|Type|Select Single ||
|Begin|Enter date as YYYY-MM-DD|2018-05-25 |
|**Agent Links** | ||
|Role|Leave "Implementer" selected ||
|Agents|Browse for the name of staff who performed the event|Kathleen Banks Nutter|
|**Record Links** |||
|Role|Leave "Source" selected ||
|Record|The linked accession record should already be listed here |Carole De Saram papers|

## Event sub-record for digital preservation events

Events can be added to document digital preservation events, e.g. when content is migrated from physical media; or a website is captured.  See also instructions for describing archived websites

* Click Add Event in upper right corner of accession record

* Select the Event type

* Fill in the Event record fields.  

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Type | Select "Media reformatting" (or "Capture" for a website) | |
| Outcome | Select from list: Pass, Fail, etc. | Pass|
| Outcome note|Enter general description of the event.  |Content successfully migrated from flash drive to storage server|
|**Event Date/Time** | ||
|Label|Select "Event" ||
|Expression |Enter date expression as YYYY Month Day |2018 May 25|
|Type|Select Single ||
|Begin|Enter date as YYYY-MM-DD|2018-05-25 |
|**Agent Links** | ||
|Role|Select "Implementer" ||
|Agents|Browse or create agent record for name of staff who performed the event|Jessup, Margy|
|**Record Links** |||
|Role|Select "Source" ||
|Record|The linked accession record should already be listed here |Carole De Saram papers|
