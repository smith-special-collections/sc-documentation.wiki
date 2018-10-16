Accession records provide information about and proof of ownership for materials acquired and transferred to Special Collections. These records may be inclusive of a single item or an aggregation of materials. They may also be the beginning of a new resource or multiple resources or an accrual to an existing resource or multiple resources. 

Monographs in the MRBC are accessioned separately, even if they were received as a group from a donor or vendor, and follow a slightly different set of standards than archival materials.

MRBC archival collections and manuscripts should be accessioned using the primary [Accession Records](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Records) page. 

The fields in Accession Records are organized into sub-records.

See the [Metadata Requirements](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-requirements-for-accession-records) for a list of which sub-records and fields are mandatory or optional according to local practices. Fields that are required by ArchivesSpace are demarcated with a red asterisk and bold type in the application. Any field or sub-record that is not explicitly indicated as "Not Used" below may be added to a resource record.

Mandatory and Optional Sub-Records
- [Basic information sub-record](#basic-information-sub-record)
- [Dates sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Dates-sub-records)
- [Extents sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record)
- [Agent links sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-link-sub-records)
- [Related resources sub-record](#related-resources-sub-record)
- [Subjects sub-record](#subjects-sub-record)
- [Instances sub-record](#instances-sub-record)
  - [Container instance](#container-instance)
  - [Digital object instance](#digital-object-instance)
- [Classifications sub-record](#classifications-sub-record)
- [Deaccession sub-record](#deaccession-sub-record)

[Optional](#optional)
- [External documents sub-record](#external-documents-sub-record)
- [Event sub-record](#event-sub-record)

Not Used
- [Rights statements sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Rights-statements-sub-record)

## Basic information sub-record
The basic information section of an ArchivesSpace accession record allows staff to document key information about the nature, scope, and access to the newly acquired material.

| Field | Description | Example | 
| ------------- | ------------- | ------------- | 
| Title | Enter the bibliographic title as it appears on the title page. | The Adventures of Huckleberry Finn |
| Identifier component 1 | The identifier is the accession number. Special Collections identifiers are comprised of three components, each described individually. In component 1, enter the calendar year. | **2018**-A-0083 |
| Identifier component 2 | In component 2, enter the character identifying the Special Collections unit of which the accession is a part. For College Archives, enter 'A'. For MRBC, enter 'M'. For SSC, enter 'S'. | 2017-**M**-0083 |
| Identifier component 3 | In component 3, enter the next sequential four-digit number for the calendar year's accessions. This four digit number will restart at 0001 at the beginning of the calendar year. | The 83rd collection accessioned for 2018: 2018-M-**0083** |
| Identifier component 4 | In component 4, enter the next sequential four-digit number for the calendar year's accessions. This four digit number will restart at 0001 at the beginning of the calendar year. | The third book in the 83rd collection accessioned: 2018-M-0083-**0003** |
| Accession date | The accession date represents the date when the materials were received. When you create a new accession, this field is automatically filled with the current date. It may be edited to reflect the actual date of accession, as needed, by using the calendar drop-down or by entering the date using the format YYYY-MM-DD. Only one date can be entered in this field. | 2018-09-03 |
| Condition description | Record any conservation issues or preservation concerns related to materials in this accession. This pertains to any material type: analog, digital, etc. Information should be specific, indicating the location of the concerned materials, the nature, severity, and extent of the problem. | Item has water damage and is falling apart from the damage and family use. |
| Provenance | Provide source information about the accession, particularly information pertaining to the acquisition or transfer of materials to Special collections. | Gift of the Virginia Woolf Society. |
| Retention rule | Enter the rationale for appraisal decisions that are relevant to the understanding and use of the materials being described. | Books not accessioned by the MRBC are able to be sold, per the deed of gift agreement. |
| Acquisition Type | Indicate whether the acquisition is a 1) deposit: materials that were placed in SC without transfer of title; 2) gift: materials gifted to SC; 3) purchase: materials that were purchased by or for SC; 4) transfer: materials transferred from other Smith College departments. | Purchase or gift will be the selections most frequently used. |
| Resource type | Select "publications" from the drop-down list | |


## Agent links sub-record
This section is used to link the donor or vendor to the accession, as well as the creator of the item. Donors or vendors will likely need a new sub-record created for them. For people or corporations who have created the item, search first in the NACO Authority File before creating a new agent sub-record.

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Resource | Type the resource title into the box and the field will autocomplete, or choose to Browse to select a resource using the browse function. |  | 
| Authority ID | If the person or corporation's name appears in NACO, include that ID in this section |  | 
| Source | Note the source of the Authority ID if one is included in the record. |  | 
| Name Order | Typically, you will want to select "indirect". |  | 
| Primary Part of Name | Add the name of the corporation or the person's surname. | Child | 
| Rest of Name | If applicable, include the person's first name. | Julia | 







### Digital object instance
The digital object instance sub-record links the accession record to information about its related digital object(s) and their location. The digital object instance sub-record describes the accession's digital object in aggregate.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Digital object | To create a digital object record, follow instructions in the section on [digital objects](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records). | | Y |

## Deaccession sub-record
This section is mandatory when previously-accessioned material is [deaccessioned](https://github.com/smith-special-collections/sc-documentation/wiki/Documenting-Deaccessions) or destroyed in compliance with college records retention policies.

| Field | Description | Instructions on Use | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Portion | Options are "Whole" or "Part" | Use “whole” if the entire accession is being deaccessioned at this time. Use “part” if anything less than the entire accession is being deaccessioned at this time. If an entire accession is deaccessioned at more than one time (e.g., part returned to the donor immediately, part destroyed 20 years later), there should be one “part” deaccession record for each action. | N |
| Description | | Describe the materials being deaccessioned with sufficient specificity so that it is clear what has been removed from the repository | Y |
| Reason | | Describe the reason the materials are being deaccessioned **and** the reason the disposition method being used was chosen (e.g., in accordance with deed of gift) | N |
| Disposition | | Transfer (must include where it was transferred to), Disposal (non-secure), Destruction (secure/shredding) | N |
| [Date sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-records#dates-sub-record) | | Must be a single date, the date on which the disposition was carried out | N |
| [Extent sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record) | | Record the extent of the materials deaccessioned | N |




***


# Optional

## External documents sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Provide a meaningful title for the documentation being associated with the accession. | Monetary appraisal of Jane Fox manuscripts | Y (if published) |
| Location | Enter the location of the external document. | S:/Special Collections/Rarebook/filename **OR** http://drive.google.com/filename | N |
| Publish | Check this box if information about the external document(s) can be shared via the public user interface. |  |  |

## Event sub-record

Events can be added to document digital preservation events, e.g. when content is migrated from physical media; or a website is captured.  See also instructions for describing archived websites

* Click Add Event in upper right corner of accession record

* Select the Event type

* Fill in the Event record fields.  The table below shows fields specific for a Migration event.

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Type | Select "Migration" | |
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


***

*PUI = Public User Interface.
