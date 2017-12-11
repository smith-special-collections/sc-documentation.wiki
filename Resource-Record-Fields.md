# Page Table of Contents
[Mandatory](#mandatory)
- [Basic information sub-record](#basic-information-sub-record)
- [Dates sub-record](#dates-sub-record)
- [Extents sub-record](#extents-sub-record)
- [Agent links sub-record](#agent-links-sub-record)
- [Related resources sub-record](#related-resources-sub-record)
- [Subjects sub-record](#subjects-sub-record)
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

## Agent links sub-record
Agent records must be entered for both the agent(s) that created the materials in the accession and the agent(s) that donated or transferred the materials to Special Collections. Agents that are the subject of an accession are also required, if the agents are different than the creator.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the accession should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | N |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles. See the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records) for occasions when this field should be used and what terms are allowed. | 'Interviewee' for an oral history narrator | N |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). | | Y, if subject |


## Finding aid data sub-record
Finding aid data 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| EAD ID | Enter an identifier for the EAD to be exported from ArchivesSpace. This identifier will serve as its filename and must be unique within the repository. | manoscmr1 | N |
| Title | Enter | example | Y |
| Title | Enter | example | Y |
| Title | Enter | example | Y |
| Title | Enter | example | Y |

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
