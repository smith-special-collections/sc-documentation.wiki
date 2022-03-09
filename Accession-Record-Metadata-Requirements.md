ArchivesSpace is our system of record for information about accessions of materials in Special Collections.

The following chart shows which fields in an accession record must be filled in before an accession is considered complete, depending on whether it is an accession consisting of a rare book purchase, or an accession consisting of archival or manuscript materials. 

Although the collection steward may choose to add any of the information prior to handing off to the accessioning archivist, there are a few required fields for which the collection steward is responsible. These fields are in **bold** below. A collection steward may be responsible for initially providing a piece of information identified below, but it is ultimately the accessioning archivist's responsibility to make sure that all fields are completed accurately.

The term "Accessioning Staff" below is used to refer to the archivist or librarian who is responsible for accessioning the materials. For fully digital accessions, this will be the Digital Preservation Archivist, while for fully non-digital accessions, it will be the Accessioning Archivist, and for mixed collections it will be a combination of both.

## Requirements for Accessions
| ArchivesSpace Field  | Who Initially Responsible  | Mandatory/Optional  | Notes  |
|---|---|---|---|
| Title  | Accessioning Staff  | Mandatory  | Items transferred from general collections to MRBC should have "(transfer)" at end of title. For  bibliographically controlled titles, enter the title as it appears on the title page (follow RDA rules; only capitalize the first letter of the first word and proper nouns). |   
| **Identifier**  | **Collection Steward or Accessioning Staff**  | **Mandatory**  | [Instructions](https://github.com/smith-special-collections/sc-documentation/wiki/Identifiers#accession-records) |   
| Accession Date  | Accessioning Staff | Mandatory  | |  
| Content Description | Accessioning Staff | Mandatory for archival materials. | Follow guidance for [Scope and Content notes](https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) |
| Condition Description | Accessioning Staff | Mandatory for archival materials if there are any condition issues. Do not use for bibliographic materials in the MRBC. | If a problem is noted in a condition description note, an [assessment record] (https://github.com/smith-special-collections/sc-documentation/wiki/Assessment-records) with a Conservation Issue sub-record must also be created in a the corresponding resource or component record |
| Disposition | Accessioning Archivist | Mandatory | Often used as a space to list appraisal, processing, and separations documentation. For archival materials, note if the accession is dispersed to more than a single collection and link each collection as a related resource. MRBC collections that contain both books and archival material must include this note. This is not required for a collection of books that will be individually cataloged in the MRBC. |
| **Provenance** | **Collection Steward** | **Mandatory**| Provide source of accession and the date it came in to the collection: "Received on yyyy-mm-dd."|
| **Retention Rule** | **Collection Steward or Accessioning Staff** | **Mandatory** |For records of Smith College covered by the records retention policy, include the record type and retention period. For SSC material, include the reason for acquisition. MRBC books are assumed to have been acquired to support curricular needs unless otherwise indicated in this field. |
| **Acquisition Type** | **Collection Steward or Accessioning Staff** | **Mandatory** | |
| Resource Type | Accessioning Staff | Mandatory | |
| Restrictions Apply Checkbox | Accessioning Archivist | Mandatory if applicable | | 
| Access Restrictions Checkbox and Note | Accessioning Archivist | Mandatory for all archival collections. Optional for published books in MRBC | It may be expedient to use boilerplate [conditions governing access language](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access) here so that it can be copied directly into the relevant resource record |
| Use Restrictions Check Box and Note | Accessioning Archivist | Mandatory for gifts and purchases from archival creators | Note whether the creator/donor retained copyright, applied a CC license, etc. in the terms of the deed of gift. It may be expedient to enter [conditions governing use language](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use) here so that it can be copied directly into the relevant resource record |
| Dates | Accessioning Archivist | Mandatory | Use "Creation" for archival collections and "Publication" for MRBC books. |
| Extent | Accessioning Archivist | Mandatory | Use "volumes" for MRBC books at the collection lot level. |
| **Agent: Source** | **Collection Steward or Accessioning Staff** | **Mandatory** | Should include relator term and contact information |
| Agent: Creator | Accessioning Archivist | Mandatory | Should include relator term |
| Agent: Subject | Accessioning Archivist | Optional Do not use for published books in the MRBC | |
| Subjects | Accessioning Archivist | Mandatory genre/form terms in particular cases | The following terms must be added if applicable: Electronic records, Oral histories, Photographs, Publications, Sound recordings, Motion Pictures, Video Recordings |
| Related Resources | Accessioning Archivist | Mandatory if applicable | |
| Related Accessions | Accessioning Archivist | Mandatory if applicable | Bibliographic accession lots in the MRBC are broken down to individual works in related accession records. | 
| Event | Digital Preservation Archivist |Mandatory if applicable |Record transfers, media reformatting and web captures |
| **Classification** | **Collection Steward** | **Mandatory for CA, not used otherwise** | |
| Payment | Accessioning Archivist | Mandatory for MRBC only, not used otherwise |

## Accession Event sub-record

When an accession record has been checked for completeness by the Accessioning Archivist an "Accession" event must be added. This is the trigger that the metadata archivist uses to pull reports about recent accessions.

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
| Type | Select "Media_reformatted" (or "Capture" for a website) | |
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

## Payment summary sub-record
This section is only used to track purchased books in the MRBC. 

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Total price | Purchase price of the item being described.  | $2000.00 |
| Payment date | Date item was billed. | 2019-10-16 |
| Fund code | Use the drop-down list to select the fund used for purchasing the item. | General Fund |
| Authorizer | Include the name of the MRBC curator or Special Collections Director who purchased the item for the MRBC. | |

***
