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
- [Deaccession sub-record](#deaccession-sub-record)

[Optional](#optional)
- [External documents sub-record](#external-documents-sub-record)
- [Rights statements sub-record](#rights-statements-sub-record)
  - [Copyright rights type](#copyright-rights-type)
  - [License rights type](#license-rights-type)
  - [Statute rights type](#statute-rights-type)
  - [Rights statement notes](#rights-statement-notes)
  - [Rights statement agent links](#rights-statement-agent-links)

# Mandatory
Mandatory fields in an accession record are a mix of fields that are required by 1) ArchivesSpace, 2) DACS, and 3) local standards. Fields that are required by ArchivesSpace are demarcated with a red asterisk and bold type in the application. Fields required to achieve DACS single-level required are outlined in [Chapter 1 of DACS: Levels of Description](https://www2.archivists.org/standards/DACS/part_I/chapter_1). Note that other DACS required elements, such as the reference code element and name and location of repository element, are recorded in the ArchivesSpace repository record.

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

## Dates sub-record
The dates sub-record identifies and records the date(s) that pertain to the creation, assembly, accumulation, and/or maintenance and use of the materials being described. Special Collections staff are required, at minimum, to enter the dates of creation for the materials described, though other types of dates may be recorded.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Choose 'Creation' from the menu to enter the single date or inclusive range of dates during which the materials in the accession were created. | | N |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 2006 April-2009 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If a range, choose Inclusive Dates, which is typically what will be used in Special Collections, or Bulk Dates, as is appropriate. | | N |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 2006-04 | N |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |


## Extents sub-record
This sub-record is used for recording the magnitude (items, volume, or containers) of the described materials. Special Collections staff are required, at minimum, to enter an extents sub-record describing the whole of the accession.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Portion | Specify whether the extent statement describes the whole or part of a given accession. In the extents sub-record, extent information will typically describe accessions as a whole, e.g. 3 linear feet. In these cases, choose ‘Whole.’ However, extents can be described in parts in multiple extent sub-records, e.g. one record describing digital records -- 53 Gigabytes; one record describing AV materials -- 4 cassettes; and one record describing analog records -- 1 linear foot. In these cases, choose ‘Part’ for each extent sub-record. | | N |
| Number | Enter the numeric value of the extent. | **3** linear feet | Y |
| Type | Choose the extent type that best represents the accession materials described.  | 3 **linear feet** | Y |
| Container summary: [DACS 2.5](https://www2.archivists.org/standards/DACS/part_I/chapter_2/5_extent) | Record the amounts and container types housing the materials described in the accession record. The container summary should be about physical containers and not intellectual content of the materials. | 10 record cartons, 3 oversize folders | Y |

## Agent links sub-record
Agent records must be entered for both the agent(s) that created the materials in the accession and the agent(s) that donated or transferred the materials to Special Collections. Agents that are the subject of an accession are also required, if the agents are different than the creator.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the accession should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | N |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles. See the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records) for occasions when this field should be used and what terms are allowed. | 'Interviewee' for an oral history narrator | N |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). | | Y, if subject |

![accession-agent-links](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/accession-agent-links.png)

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
This section is mandatory when previously-accessioned material is [deaccessioned](https://github.com/smith-special-collections/sc-documentation/wiki/Documenting-Deaccessions). 

| Field | Description | Instructions on Use | PUI* |
| ------------- | ------------- | ------------- |
| Portion | Options are "Whole" or "Part" | Use “whole” if the entire accession is being deaccessioned at this time. Use “part” if anything less than the entire accession is being deaccessioned at this time. If an entire accession is deaccessioned at more than one time (e.g., part returned to the donor immediately, part destroyed 20 years later), there should be one “part” deaccession record for each action. | N |
| Description | | Describe the materials being deaccessioned with sufficient specificity so that it is clear what has been removed from the repository | Y |
| Reason | | Describe the reason the materials are being deaccessioned **and** the reason the disposition method being used was chosen (e.g., in accordance with deed of gift) | N |
| Disposition | | Transfer (must include where it was transferred to), Disposal (non-secure), Destruction (secure/shredding) | N | 
| [Date sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Record-Fields#dates-sub-record) | | Must be a single date, the date on which the disposition was carried out | N |
| [Extent sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Record-Fields#extents-sub-record) | | Record the extent of the materials deaccessioned | N |




***


# Optional

## External documents sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Provide a meaningful title for the documentation being associated with the accession. | Monetary appraisal of Jane Fox manuscripts | Y (if published) |
| Location | Enter the location of the external document. | S:/Special Collections/Rarebook/filename **OR** http://drive.google.com/filename | N |
| Publish | Check this box if information about the external document(s) can be shared via the public user interface. |  |  |

## Rights statements sub-record
The rights statement sub-record is used for recording internal information about the rights status of the material being described. It can be used to describe materials in the aggregate or individual items and can be paired with conditions governing access and use notes. 

The fields in

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Rights type | Enter the basis for the rights statement being made: intellectual property (copyright, patent, trademark); license (donor agreement); legal statues (FERPA, HIPAA, etc.); or institutional policy. |  | N |

### Copyright rights type

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Status | Enter the copyright status of the materials being described. | Copyrighted | N |
| Jurisdiction | Enter the country whose copyright laws apply. | United States | N |
| Start date | Enter the date the rights statement went into effect. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 1989-07-26 | N |
| End date | Enter the date the rights statement ends. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 2025-01-01 | N |

### License rights type

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| License terms | Enter the permissions granted in the license, e.g. deed of gift, that are not noted elsewhere in the resource record. | The donor has requested that records that Special Collections does not wish to retain permanently and physical media used to transfer electronic records should be returned to the donor. | N |
| Start date | Enter the date the rights statement went into effect. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 1989-07-26 | N |
| End date | Enter the date the rights statement ends. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 2025-01-01 | N |

### Statute rights type

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Statute citation | Enter a citation, URI, or other reference to the statute related to this rights statement. | Family Education Rights and Privacy Act (20 U.S.C. § 1232g; 34 CFR Part 99) | N |
| Jurisdiction | Enter the country enacting the statute. | United States | N |
| Start date | Enter the date the rights statement went into effect. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 1989-07-26 | N |
| End date | Enter the date the rights statement ends. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 2025-01-01 | N |

### Rights statement notes

This sub-record field outline applies to all right statement types.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Note type | Indicate the type of note that will be used to provide description of the materials in the resource. The Additional note type should be used for any additional notes about the rights statement. The Materials note type should be used to describe the materials for which the rights statement applies, particularly if it is a specific subset of a larger aggregation. |  | N |
| Content | Enter the content of the note.  | Donor has transferred, conveyed, and assigned to the public domain all intellectual property rights the donor controls and/or owns in the materials. Transfer of rights should be marked by a Creative Commons CC0 license. | N |

### Rights statement agent links

This sub-record field outline applies to all right statement types.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the rights statement chosen. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). |  | N |

***

*PUI = Public User Interface. 