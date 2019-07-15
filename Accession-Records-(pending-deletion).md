Accession records capture information about materials acquired and transferred to Special Collections. It might be inclusive of a single item or an aggregation of materials. It may also be the beginning of a new resource or multiple resources or an accrual to an existing resource or multiple resources. Accession records may be linked to other types of ArchivesSpace records: resource, digital object, subject, agent, collection management, other accession records, top container, and location records. Accession records are **unpublished** by default, and should remain that way.

Information in an accession record can be transferred into two types of records. It can be spawned into additional accession records to reflect hierarchical or sibling relationships. It can also be spawned into a new resource record. Edits to the spawned records -- resource and accessions -- do not change the original accession record from which it came. Only the first accession record can be spawned to the resource record. Data from subsequent accession records will need to manually added to the associated resource record.

The fields in Accession Records are organized into sub-records. Some of these sub-record types are shared between resource, accession, and digital object records, while some are unique to accession records.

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
- [Accession Event sub-record](#accession-event-sub-record)

[Optional](#optional)
- [External documents sub-record](#external-documents-sub-record)
- [Digital preservation Event sub-record](#event-sub-record)

Not Used
- [Rights statements sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Rights-statements-sub-record)

## Basic information sub-record
The basic information section of an ArchivesSpace accession record allows staff to document key information about the nature, scope, and access to the newly acquired material.


| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title: [DACS 2.3](https://www2.archivists.org/standards/DACS/part_I/chapter_2/3_title) | Enter a devised title that describes/identifies the materials and their creator(s) or collectors. | Women's Action for New Directions publications and speech notes | Y |
| Identifier component 1 | The identifier is the accession number. Special Collections identifiers are comprised of three components, each described individually. In component 1, enter the calendar year. | **2017**-A-0083 | Y |
| Identifier component 2 | In component 2, enter the character identifying the Special Collections unit of which the accession is a part. For College Archives, enter 'A'. For MRBC, enter 'M'. For SSC, enter 'S'. | 2017-**A**-0083 | Y |
| Identifier component 3 | In component 3, enter the next sequential four-digit number for the calendar year's accessions. This four digit number will restart at 0001 at the beginning of the calendar year. | The 83rd accession for 2017: 2017-A-**0083** | Y |
| Accession date | The accession date represents the date when the materials were received. When you create a new accession, this field is automatically filled with the current date. It may be edited to reflect the actual date of accession, as needed, by using the calendar drop-down or by entering the date using the format YYYY-MM-DD. Only one date can be entered in this field. | 2014-03-17 | N |
| Content description: [DACS 3.1](https://www2.archivists.org/standards/DACS/part_I/chapter_3/1_scope_and_content) | Record the nature and scope of the accession. This description can also include format types and contextual information, such as information about creators and the functions from which these materials were created. | This accession is comprised of letters and journals kept by Parker McCollester, while serving in France with the AEF during WWI, and by Dorothea (Dorna) de Forest Baldwin McCollester, while she served in the American Red Cross in France during WWI. | Y |
| Condition description: [DACS 4.2.5](https://www2.archivists.org/standards/DACS/part_I/chapter_4/2_physical_access) | Record any conservation issues or preservation concerns related to materials in this accession. This pertains to any material type: analog, digital, etc. Information should be specific, indicating the location of the concerned materials, the nature, severity, and extent of the problem. | Dorea McCollester’s 1918 diary has water damage and is falling apart from the damage and family use. | N |
| Disposition: [DACS 5.3](https://www2.archivists.org/standards/DACS/part_I/chapter_5/3_appraisal_destruction_and_scheduling_information) | Enter decisions, if any, about assigning the accession materials to multiple different resources. | Books were separated and assigned to the Mortimer Rare Book Collection. | N |
| Provenance: [DACS 5.1](https://www2.archivists.org/standards/DACS/part_I/chapter_5/1_custodial_history) | Provide source information about the accession, such as custodial history or information pertaining to the acquisition or transfer of materials to Special collections. | The Helle Collection of Plath Family Photographs was assembled by June Johnson Helle with additions from her mother, Martha Plath Johnson, and her aunt, Frieda Plath Heinrichs, who were sisters of Otto Emil Plath. | Y |
| Retention rule: [DACS 5.3](https://www2.archivists.org/standards/DACS/part_I/chapter_5/3_appraisal_destruction_and_scheduling_information) | Enter the rationale for appraisal decisions, destruction actions, and disposition schedules that are relevant to the understanding and use of the materials being described. | As mandated in the Smith College Records Management Policy, records must be retained permanently by College Archives. | N |
| Acquisition type | Indicate whether the acquisition is a 1) deposit: materials that were placed in SC without transfer of title; 2) gift: materials gifted to SC; 3) purchase: materials that were purchased by or for SC; 4) transfer: materials transferred from other Smith College departments. | Smith college-wide committee records would be designated with the type 'transfer'. | Y |
| Access restrictions? | Check this box if there are restrictions on access to part or all of the accession. | | N |
| Access restrictions note: [DACS 4.1](https://www2.archivists.org/standards/DACS/part_I/chapter_4/1_conditions_governing_access), [DACS 4.2](https://www2.archivists.org/standards/DACS/part_I/chapter_4/2_physical_access), [DACS 4.3](https://www2.archivists.org/standards/DACS/part_I/chapter_4/3_technical_access) | Enter information about restrictions to patron access of materials in this accession. Indicate which materials have restrictions, if not all; how long the restrictions are in effect; and who or why this restriction has been imposed -- e.g. specified in gift agreement or by records management policy; imposed internally because of sensitive data or preservation reasons; imposed because of HIPAA law. This field may also be used when there are conditions governing the physical or technical access of materials. | Correspondence in box 3 have been restricted by the donor until January 1, 2025. _**Or**_ Original audiovisual materials exist but are restricted. Researchers may access research access copies instead. | Y |
| Use restrictions? | Check this box if there are restrictions that hinder a researcher's use of part or all of the accession. | | N |
| Use restrictions note: [DACS 4.4](https://www2.archivists.org/standards/DACS/part_I/chapter_4/4_conditions_governing_reproduction_and_use) | Enter information about restrictions to patron use of materials in this accession. Indicate which materials have restrictions, if not all; how long the restrictions are in effect; and who or why this restriction has been imposed -- e.g. donor permission is required to reproduce material in this accession. Also enter copyright information in this field. | Copyright to most oral histories is held by Tanya Pearson until 2025. After 2025, copyright will pass to Smith College. | Y |

## Agent links sub-record

## Related resources sub-record
This section is used to link the accession to one or more related, _existing_ resource records. When spawning a resource record from the accession record, the related resource will be automatically entered.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Resource | Type the resource title into the box and the field will autocomplete, or choose to Browse to select a resource using the browse function. |  | Y |


## Subjects sub-record
This section is used to link the accession to subject records that describe and provide context to the materials in the accession. Subjects provide an access point for staff and researchers to the materials they would like to access.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Subjects | If the subject already exists in ArchivesSpace, type the subject into the box and the field will autocomplete or choose to Browse to select an subject using the browse function. If the subject doesn’t exist, follow instructions for creating an agent in the section on [subjects](https://github.com/smith-special-collections/sc-documentation/wiki/Subject-records). |  | Y |

## Instances sub-record

### Container instance
The container instance sub-record links the accession record to information about the accession's physical containers and their locations.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Type | Enter ‘mixed materials.’  | | Y |
| Top container | To create a top container, follow instructions in the section on [container records](https://github.com/smith-special-collections/sc-documentation/wiki/Container-records). |   | | Y |


### Digital object instance
The digital object instance sub-record links the accession record to information about its related digital object(s) and their location. The digital object instance sub-record describes the accession's digital object in aggregate.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Digital object | To create a digital object record, follow instructions in the section on [digital objects](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records). | | Y |

## Classifications sub-record
This section is used to link the accession to an existing College Archives classification, to which the accession is related, e.g. an accession of the Student Government Association would be linked to the classification for the SGA (080.11).

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Classifications | Type the classification title into the box and the field will autocomplete, or choose to Browse to select a classification using the browse function.  | | Y |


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



***


# Optional

## External documents sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Provide a meaningful title for the documentation being associated with the accession. | Monetary appraisal of Jane Fox manuscripts | Y (if published) |
| Location | Enter the location of the external document. | S:/Special Collections/Rarebook/filename **OR** http://drive.google.com/filename | N |
| Publish | Check this box if information about the external document(s) can be shared via the public user interface. |  |  |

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


***

*PUI = Public User Interface.