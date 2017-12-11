# Page Table of Contents
[Mandatory](#mandatory)
- [Basic information sub-record](#basic-information-sub-record)
- [Dates sub-record](#dates-sub-record)
- [Extents sub-record](#extents-sub-record)
- [Finding aid data sub-record](#finding-aid-data-sub-record)
- [Revision statements sub-record](#revision-statements-sub-record)
- [Related accessions sub-record](#related-accessions-sub-record)
- [Agent links sub-record](#agent-links-sub-record)
- [Subjects sub-record](#subjects-sub-record)
- [Notes](#notes)
- [Instances sub-record](#instances-sub-record)
  - [Container instance](#container-instance)
  - [Digital object instance](#digital-object-instance)
- [Classifications sub-record](#classifications-sub-record)

[Optional](#optional)
- [External documents sub-record](#external-documents-sub-record)
- [Rights statements sub-record](#rights-statements-sub-record)

# Mandatory
Mandatory fields in a resource record are a mix of fields that are required by 1) ArchivesSpace, 2) DACS, and 3) local standards. Fields that are required by ArchivesSpace are demarcated with a red asterisk and bold type in the application. Fields required to achieve DACS single-level required are outlined in [Chapter 1 of DACS: Levels of Description](https://www2.archivists.org/standards/DACS/part_I/chapter_1). Note that other DACS required elements, such as the reference code element and name and location of repository element, are recorded in the ArchivesSpace repository record.

## Basic information sub-record
The basic information section of an ArchivesSpace resource record allows staff to document key information about the nature, scope, and access to the collection material.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title: [DACS 2.3](https://www2.archivists.org/standards/DACS/part_I/chapter_2/3_title) | Enter a devised title that describes/identifies the materials and their creator(s) or collectors. | Frances Hooper papers on Virginia Woolf | Y |
| Identifier component 1 | The identifier is the abbreviation of the Special Collections collecting unit: CA for College Archives; MRBC for Mortimer Rare Book Collection; and SSC for Sophia Smith Collection. | **MRBC**-MS-0083 | Y |
| Identifier component 2 | In component 2, enter MS for manuscript collections. | MRBC-**MS**-0083 | Y |
| Identifier component 3 | In component 3, enter the next sequential five-digit number for the unique collection identifier. This is the collection number. | The 83rd collection in the MRBC: MRBC-MS-**0083** | Y |
| Level of description: [DACS levels of description](https://www2.archivists.org/standards/DACS/part_I/chapter_1) | Enter the hierarchical level of the materials being described. | Record Group | Y |
| Resource type | Enter a categorical description of the resource. | Papers | Y |
| Language | Enter the primary language of the materials being described. | Spanish | Y |
| Publish | Check this box if this resource record is ready for publication. This can be checked at any time. | |  |
| Restrictions | If any restrictions apply to the resource, check this checkbox. This can be checked at any time. | |  |


## Dates sub-record
The dates sub-record identifies and records the date(s) that pertain to the creation, assembly, accumulation, and/or maintenance and use of the materials being described. Special Collections staff are required, at minimum, to enter the dates of creation for the materials described, though other types of dates may be recorded.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Choose 'Creation' from the menu to enter the single date or inclusive range of dates during which the materials in the resource were created. | | Y |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 2006 April-2009 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If a range, choose Inclusive Dates, which is typically what will be used in Special Collections, or Bulk Dates, as is appropriate. | | N |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 2006-04 | N |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | Y |


## Extents sub-record
This sub-record is used for recording the magnitude (items, volume, or containers) of the described materials. Special Collections staff are required, at minimum, to enter an extents sub-record describing the whole of the resource.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Portion | Specify whether the extent statement describes the whole or part of a given resource. In the extents sub-record, extent information will typically describe accessions as a whole, e.g. 3 linear feet. In these cases, choose ‘Whole.’ However, extents can be described in parts in multiple extent sub-records, e.g. one record describing digital records -- 53 Gigabytes; one record describing AV materials -- 4 cassettes; and one record describing analog records -- 1 linear foot. In these cases, choose ‘Part’ for each extent sub-record. | | Y |
| Number | Enter the numeric value of the extent. | **3** linear feet | Y |
| Type | Choose the extent type that best represents the accession materials described.  | 3 **linear feet** | Y |
| Container summary: [DACS 2.5](https://www2.archivists.org/standards/DACS/part_I/chapter_2/5_extent) | Record the amounts and container types housing the materials described in the resource record. The container summary should be about physical containers and not intellectual content of the materials. | 10 record cartons, 3 oversize folders | Y |


## Finding aid data sub-record
The finding aid data sub-record provides administrative information about a finding aid, for when description is exported into EAD. This information is contained in the File Description (<filedesc>) element in the EAD. Entering data in this sub-record is mandatory, prior to exporting the EAD of the resource for Asteria.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| EAD ID | Enter an identifier for the EAD to be exported from ArchivesSpace. This identifier will serve as its filename and must be unique within the repository. | manoscmr1 | N |
| Finding aid title | Enter the title for the finding aid associated with the resource. | Finding aid for the Virginia Woolf papers  | N |
| Finding aid date | Enter the date for when the current finding aid was generated from the resource description. | If the finding aid EAD was exported and ingested into Asteria in 2016, enter '2016'. | N |
| Finding aid author | Enter the agent responsible for creating the content of the finding aid or its encoding. | Jasmine Jones | N |
| Description rules | Enter the descriptive rules used to guide description of the resource. This should always be Describing Archives: A Content Standard. | | N |
| Language of description | Enter the language used to describe the materials. | Finding aid written in English. | N |
| Sponsor | If any, enter the agent responsible for contributing (financially, etc.) to the description of the finding aid. | Encoding funded by the Andrew W. Mellon Foundation. | N |
| Finding aid status | Indicate the status of the finding aid. | In progess | N |

## Revision statements sub-record
This sub-record is used to indicate revisions made to a finding aid or resource description.
| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Revision date | Enter the date the revision took place. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 2017-07-26 | N |
| Revision description | Enter a description of the revisions taken on the finding aid or resource description. | This resource was modified by the ArchivesSpace Preprocessor developed by the Harvard Library (https://github.com/harvard-library/archivesspace-preprocessor). | N |

## Related accessions sub-record
This section is used to link the resource to one or more related, _existing_ accession records. When spawning a resource record from the accession record, the related accession will be automatically entered.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Accession | Type the accession title into the box and the field will autocomplete, or choose to Browse to select an accession using the browse function. |  | N |


## Agent links sub-record
Agent records must be entered for both the agent(s) that created the materials in the resource and the agent(s) that donated or transferred the materials to Special Collections. Agents that are the subject of an accession are also required, if the agents are different than the creator.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the resource should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | N |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles. See the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records) for occasions when this field should be used and what terms are allowed. | 'Interviewee' for an oral history narrator | N |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). | | Y, if subject |

## Subjects sub-record
This section is used to link the resource to subject records that describe and provide context to the materials in the resource. Subjects provide an access point for staff and researchers to the materials they would like to access.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Subjects | If the subject already exists in ArchivesSpace, type the subject into the box and the field will autocomplete or choose to Browse to select an subject using the browse function. If the subject doesn’t exist, follow instructions for creating an agent in the section on [subjects](https://github.com/smith-special-collections/sc-documentation/wiki/Subject-records). |  | Y |

***


# Optional

## Basic information sub-record
The basic information section of an ArchivesSpace resource record allows staff to document key information about the nature, scope, and access to the collection material.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Repository processing note | Enter | example | Y |
| Title | Enter | example | Y |
| Title | Enter | example | Y |
| Title | Enter | example | Y |
