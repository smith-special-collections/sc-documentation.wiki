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
- [Notes sub-record](#notes-sub-record)
  - [Note content](#note-content)
- [Rights statements sub-record](#rights-statements-sub-record)
  - [Copyright rights type](#copyright-rights-type)
  - [License rights type](#license-rights-type)
  - [Statute rights type](#statute-rights-type)
  - [Rights statement notes](#rights-statement-notes)
  - [Rights statement agent links](#rights-statement-agent-links)
- [Instances sub-record](#instances-sub-record)
  - [Container instance](#container-instance)
  - [Digital object instance](#digital-object-instance)
- [Deaccessions sub-record](#deaccessions-sub-record)
  - [Deaccession date](#deaccession-date)
- [Classifications sub-record](#classifications-sub-record)

[Optional](#optional)
- [Notes sub-record](#notes-sub-record)
  - [Note content](#note-content)
- [External documents sub-record](#external-documents-sub-record)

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
| Resource type | Enter a categorical description of the resource. | Papers | N |
| Language | Enter the primary language of the materials being described. | Spanish | N |
| Publish | Check this box if this resource record is ready for publication. This can be checked at any time. | |  |
| Restrictions | If any restrictions apply to the resource, check this checkbox. This can be checked at any time. | | N |


## Dates sub-record
The dates sub-record identifies and records the date(s) that pertain to the creation, assembly, accumulation, and/or maintenance and use of the materials being described. Special Collections staff are required, at minimum, to enter the dates of creation for the materials described, though other types of dates may be recorded.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Choose 'Creation' from the menu to enter the single date or inclusive range of dates during which the materials in the resource were created. | | N |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 2006 April-2009 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If a range, choose Inclusive Dates, which is typically what will be used in Special Collections, or Bulk Dates, as is appropriate. | | N |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 2006-04 | N |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |


## Extents sub-record
This sub-record is used for recording the magnitude (items, volume, or containers) of the described materials. Special Collections staff are required, at minimum, to enter an extents sub-record describing the whole of the resource.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Portion | Specify whether the extent statement describes the whole or part of a given resource. In the extents sub-record, extent information will typically describe resources as a whole, e.g. 3 linear feet. In these cases, choose ‘Whole.’ However, extents can be described in parts in multiple extent sub-records, e.g. one record describing digital records -- 53 Gigabytes; one record describing AV materials -- 4 cassettes; and one record describing analog records -- 1 linear foot. In these cases, choose ‘Part’ for each extent sub-record. | | N |
| Number | Enter the numeric value of the extent. | **3** linear feet | Y |
| Type | Choose the extent type that best represents the resource materials described.  | 3 **linear feet** | Y |
| Container summary: [DACS 2.5](https://www2.archivists.org/standards/DACS/part_I/chapter_2/5_extent) | Record the amounts and container types housing the materials described in the resource record. The container summary should be about physical containers and not intellectual content of the materials. | 10 record cartons, 3 oversize folders | Y |


## Finding aid data sub-record
The finding aid data sub-record provides administrative information about a finding aid, for when description is exported into EAD. This information is contained in the File Description (<filedesc>) element in the EAD. Entering data in this sub-record is mandatory, prior to exporting the EAD of the resource for Asteria.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| EAD ID | Enter the finding aid's [Asteria number](https://github.com/smith-special-collections/sc-documentation/wiki/Asteria-numbers) | manoscmr1 | N |
| Finding aid title | Enter the title for the finding aid associated with the resource. | Finding aid for the Virginia Woolf papers  | Y |
| Finding aid date | Enter the date for when the current finding aid was generated from the resource description. | If the finding aid EAD was exported and ingested into Asteria in 2016, enter '2016'. | Y |
| Finding aid author | Enter the agent responsible for creating the content of the finding aid or its encoding. | Jasmine Jones | Y |
| Description rules | Enter the descriptive rules used to guide description of the resource. This should always be Describing Archives: A Content Standard. | | Y |
| Language of description | Enter the language used to describe the materials. | Finding aid written in English. | Y |
| Sponsor | If any, enter the agent responsible for contributing (financially, etc.) to the description of the finding aid. | Encoding funded by the Andrew W. Mellon Foundation. | Y |
| Finding aid status | Indicate the status of the finding aid. | In progess | Y |

## Revision statements sub-record
This sub-record is used to indicate revisions made to a finding aid or resource description.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Revision date | Enter the date the revision took place. Dates should formatted as YYYY-MM-DD or YYYY-MM or YYYY. | 2017-07-26 | Y |
| Revision description | Enter a description of the revisions taken on the finding aid or resource description. | This resource was modified by the ArchivesSpace Preprocessor developed by the Harvard Library (https://github.com/harvard-library/archivesspace-preprocessor). | Y |

## Related accessions sub-record
This section is used to link the resource to one or more related, _existing_ accession records. When spawning a resource record from the accession record, the related accession will be automatically entered.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Accession | Type the accession title into the box and the field will autocomplete, or choose to Browse to select an accession using the browse function. |  | Y |


## Agent links sub-record
The agent links sub-record is where, in an accession, resource, or digital object record, staff can further define the relationship between the agent and the materials. In these record types, agent records must be entered for both the agent(s) that created the materials in the resource and the agent(s) that donated or transferred the materials to Special Collections. Agents that are the subject of a resource are also required, if the agents are different than the creator. 

In most cases, staff can define relationship between the agent and the materials using the Role field, but in some cases, staff should further delineate the role played by the agent. The following are roles that staff should use:
 
* Author
* Collector
* Compiler
* Donor
* Depositor
* Data contributor
* Editor
* Interviewee
* Interviewer
* Seller
* Sponsor
* Transcriber

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the resource should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | Y |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles. | 'Interviewee' for an oral history narrator | Y |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). |  | Y |

## Subjects sub-record
This section is used to link the resource to subject records that describe and provide context to the materials in the resource. Subjects provide an access point for staff and researchers to the materials they would like to access.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Subjects | If the subject already exists in ArchivesSpace, type the subject into the box and the field will autocomplete or choose to Browse to select an subject using the browse function. If the subject doesn’t exist, follow instructions for creating an agent in the section on [subjects](https://github.com/smith-special-collections/sc-documentation/wiki/Subject-records). |  | Y |

## Notes sub-record
Notes extend the description of the archival resource, providing additional context about the access, use, custody, stewardship, and aboutness of the resource. There are 29 different note types that may be used to describe a resource.

Notes can appear at the collection-level, as well as at narrower levels of arrangement, such as series, subseries, file, and item level. Notes at narrower levels of arrangement should not repeat what is recorded at the collection level, but, instead, should provide greater detail about the materials contained at the level described. For example, in the Women of Rock Oral History Project oral histories, the conditions governing use element has the following description at the collection level:

* _Copyright to most oral histories is held by Tanya Pearson until 2025. After 2025, copyright will pass to Smith College._

At narrower levels of arrangement, for this specific collection at the item level, a more detailed conditions governing use statement is given for each oral history:

* _Copyright to this oral history is owned by Tracy Bonham until 2025; after that time, copyright will transfer to Smith College._

This gives Special Collections greater intellectual control over the item and provides the end user with relevant information at the level of description they are interested.


| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Note type | Indicate the type of note that will be used to provide description of the materials in the resource. | Scope and Contents  | Y |
| Type | Indicate the type of note that will be used to provide description of the materials in the resource. This should be carried over from the Note Type field. | Scope and Contents  | Y |
| Publish? | Indicate if the note should be published and made accessible to researchers. There are two publish check boxes. Check both, if note should be published. |  |  |
| Content | Enter the content of the note. Refer to the section on note content below for more guidance on creating specific notes. |  | Y (if published) |

### Note content

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Appraisal: [DACS 5.3](https://www2.archivists.org/standards/DACS/part_I/chapter_5/3_appraisal_destruction_and_scheduling_information) | If appraisal has been undertaken, explain the criteria and rationale for appraisal decisions, particularly if retention or disposal of materials affect the interpretation and use of the archival resource. Indicate the authority and rule that brought to bear on appraisal decisions, such as a retention schedule, as well as the date on which the appraisal was undertaken. This note can also be used to describe originals that have been destroyed, such as with the originals used to create the YWCA microfilm. | Under the College's records management policy, the project records were to be retained until the project has been completed. The project has now been completed, and the records have been evaluated by the College Archivist using the Special Collections criteria for appraising collections. Project reports and conceptual documents will be retained for permanent retention. |
| Arrangement: [DACS 3.2](https://www2.archivists.org/standards/DACS/part_I/chapter_3/2_system_of_arrangement) | Describe the current organization of the collection. This note does not entail information about rearrangement of materials or maintenance of original order, which would be described in the Processing Information note. | The records are arranged in three series, two of which maintain the original organizational structure of the Executive Education Office. The contents of series 3 are arranged alphabetically. |
| Administrative/biographical history: [DACS 2.7](https://www2.archivists.org/standards/DACS/part_I/chapter_2/7_administrative_biographical_history) | Describe the relationship of the creators to the archival materials, by providing information about the context in which those materials were created. Administrative or biographical histories of an organization, family, or individual should be entered in the biographical/historical note of the respective agent record. | In 1992, Diane (Dee) Mosbacher founded Woman Vision to counteract the misleading media campaign on LGBT issues conducted by the Republican Party and which was the focus of the 1992 Republican National Convention.  Woman Vision used diversity trainings, lectures, and other educational outreach programs through documentaries and film to encourage people to abandon homophobia and improve the lives of LGBT individuals. |
| Conditions governing access: [DACS 4.1](https://www2.archivists.org/standards/DACS/part_I/chapter_4/1_conditions_governing_access), [DACS 4.2](https://www2.archivists.org/standards/DACS/part_I/chapter_4/2_physical_access), [DACS 4.3](https://www2.archivists.org/standards/DACS/part_I/chapter_4/3_technical_access) | Enter information about restrictions to patron access of materials in this resource due to policy, law, or agreements. Restrictions due to format should not go here, and instead should go in [Physical Characteristics and Technical Requirements](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements). Indicate which materials have restrictions, if not all; how long the restrictions are in effect; and who or why this restriction has been imposed. | See [guidelines for this field for current standard language used in Smith Special Collections](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)  |
| Conditions governing use: [DACS 4.4](https://www2.archivists.org/standards/DACS/part_I/chapter_4/4_conditions_governing_reproduction_and_use) | Enter information about restrictions to patron use of materials in this resource. Indicate which materials have restrictions, if not all; how long the restrictions are in effect; and who or why this restriction has been imposed -- e.g. donor permission is required to reproduce material in this resource. Also enter copyright information in this field. | Copyright to most oral histories is held by Tanya Pearson until 2025. After 2025, copyright will pass to Smith College. |
| Custodial history: [DACS 5.1](https://www2.archivists.org/standards/DACS/part_I/chapter_5/1_custodial_history) | Provide information on the history of ownership or custody of the materials, such as transfers between different stewards of the materials. This does not include indicating the source from whom Special Collections acquired the materials. | The photographs in this collection were assembled by June Johnson Helle, with additions from her mother, Martha Plath Johnson, and her aunt, Frieda Plath Heinrichs, who were sisters of Otto Emil Plath. Some of the photographs were originally sent by Aurelia Plath to her sister-in-laws Frieda Plath Heinrichs and Martha Plath Johnson. June Johnson Helle served as executor for the personal belongings of her mother and aunt Frieda Plath Heinrichs. |
| Immediate source of acquisition: [DACS 5.2](https://www2.archivists.org/standards/DACS/part_I/chapter_5/2_immediate_source_of_acquisition) | Identify the source from whom Special Collections acquired the materials, as well as the date, method of acquisition, and other relevant information. If the source prefers to remain confidential, do not check the Publish? box. | Materials in this resource were purchased between 1979 and 1987 with funds of the McConnell-Bohning Bequest from various manuscript dealers. |
| Language of Materials: [DACS 4.5](https://www2.archivists.org/standards/DACS/part_I/chapter_4/5_languages_and_scripts_of_the_material) | Identify the language(s) being used in the materials described. | The materials are predominantly in English. |
| Physical characteristics and technical requirements: [DACS 4.3](https://github.com/saa-ts-dacs/dacs/blob/master/part_I/chapter_4/3_technical_access.md) | Identify if the materials require specific technology or reformatting for patron access. | See [guidelines for standard language used in this note at Smith College Special Collections](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements) |
| Preferred citation: [DACS 7.1.5](https://www2.archivists.org/standards/DACS/part_I/chapter_7/1_notes) | Enter [name of the resource], [name of the collecting unit], [MS number], Smith College Special Collections | YWCA of the U.S.A. records, Sophia Smith Collection, MS 324, Smith College Special Collections |
| Processing information: [DACS 7.1.8](https://www2.archivists.org/standards/DACS/part_I/chapter_7/1_notes) | Indicate any actions taken on the materials -- such as alteration or maintenance of original order, weeding, processing or reprocessing, reconstruction of provenance, etc. -- that would affect a researcher’s understanding of the materials and their context. | The original arrangement and folder titles were retained in most cases, with the exception of materials in series 2, which were reorganized from their original organizational structure to chronological order. |
| Related materials: [DACS 6.3](https://www2.archivists.org/standards/DACS/part_I/chapter_6/3_related_archival_materials) | Indicate the existence and location of materials that are closely related to the materials being described by provenance, activity, or subject matter. These may be materials that are also located in Special Collections or held by other archival repositories. | Records related to Boden Sandstrom's career at the University of Maryland are housed at the Michelle Smith Performing Arts Library at the University of Maryland. |
| Scope and content: [DACS 3.1](https://www2.archivists.org/standards/DACS/part_I/chapter_3/1_scope_and_content) | Record the nature and scope of the resource. This description can also include format types and contextual information -- such as information about creators and the functions from which these materials were created. | The Patsy T. Mink papers are primarily comprised of materials related to her professional and public life. The bulk of the papers date from 1965 to 1975 and focus on Mink's first tenure as a member of the U.S. Congress. Major topics found throughout these papers, though mostly in her speeches, include education; the status of women; election, tax and governmental reform; women in politics; foreign relations with Vietnam and China; labor unions and reform; the armed forces and national defense; and minority rights. |
| Separated materials: [DACS 6.3](https://www2.archivists.org/standards/DACS/part_I/chapter_6/3_related_archival_materials) | If materials associated by provenance to the described materials have been physically separated, indicate the occurrence in this field. This may entail materials being moved to another collecting unit or collection. For example, if a unit of books is transferred from the SSC to the MRBC, the separation of the books from the collection would be indicated in the separated materials note. If separated materials are returned to the donor or destroyed, enter that information in the deaccession sub-record. | Pulp fiction has been separated from the Miscellaneous Manuscripts collection and has been transferred to the Mortimer Rare Book Collection. |

## Rights statements sub-record
The rights statement sub-record is used for recording internal information about the rights status of the material being described. It can be used to describe materials in the aggregate or individual items and can be paired with conditions governing access and use notes. 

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


## Instances sub-record

### Container instance
The container instance sub-record links the resource record to information about the resource's physical containers and their locations. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Type | Enter ‘mixed materials.’  | | Y |
| Top container | To create a top container, follow instructions in the section on [container records](https://github.com/smith-special-collections/sc-documentation/wiki/Container-records). |   | | Y |


### Digital object instance
The digital object instance sub-record links the resource record to information about its related digital object(s) and their location. The digital object instance sub-record describes the resource's digital object in aggregate.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Digital object | To create a digital object record, follow instructions in the section on [digital objects](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records). | | Y |


## Deaccessions sub-record
The deaccession sub-record is comprised of information about materials that may have been separated, returned to the donor, or transferred to another institution.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Portion | Specify whether the deaccession extent statement relates to the whole or part of a given resource record. | If the entirety of the resource was deaccessioned, use the value ‘whole’. | N |
| Description | Describe what materials have been deaccessioned from the resource. Be as specific as possible, in case this decision needs to be referenced at a later date.  | Donor's medical records | Y |
| Reason | Describe why these materials are being deaccessioned. Did it not fit within the scope of Special Collections’ collecting plan? Do these materials fit better at another institution? Are these materials that the donor did not mean to donate to Special Collections? Are these materials that the donor should not have donated? | These records contain protected health information and is not within the scope of materials that were meant to be transferred to Special Collections.  | N |
| Disposition | Indicate what was done with the deaccessioned materials. | Materials were returned to donor. | N |
| Notification given? | Indicate whether or not the donor has been notified of the deaccessioning of the materials. |  | N |

### Deaccession date

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Choose 'Deaccession' from the menu to enter the single date or inclusive range of dates during which the materials in the resource were deaccessioned. | | N |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 2006 April 24 | N |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If a range, choose Inclusive Dates or Bulk Dates, as is appropriate. | | N |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 2006-04 | N |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |


## Classifications sub-record
This section is used to link the resource to an existing College Archives classification, to which the resource is related, e.g. a resource for the Student Government Association would be linked to the classification for the SGA (080.11).

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Classifications | Type the classification title into the box and the field will autocomplete, or choose to Browse to select a classification using the browse function.  | | Y |


***


# Optional

## Notes sub-record

### Note content

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Existence and location of copies: [DACS 6.2](https://www2.archivists.org/standards/DACS/part_I/chapter_6/2_existence_and_location_of_copies) | Describe the existence, location, and availability of copies or reproductions of the materials being described when they are available for use in Special Collections or are available electronically. | Microfilm copies are available via interlibrary loan. |
| Existence and location of originals: [DACS 6.1](https://www2.archivists.org/standards/DACS/part_I/chapter_6/1_existence_and_location_of_originals) | Describe the existence, location, and availability of originals, when the materials being described in the resource record consist of copies and the originals are not held by the repository. | Original photographs have been retained by the Office of College Relations. |


## External documents sub-record
If there is documentation that accompanies the resource, enter it here. The kinds of external documents that might be associated with a resource include donor files, processing plans, etc.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Provide a meaningful title for the documentation being associated with the resource. | Monetary appraisal of Jane Fox manuscripts | Y (if published) |
| Location | Enter the location of the external document. | S:/Special Collections/Rarebook/filename **OR** http://drive.google.com/filename | Y (if published) |
| Publish | Check this box if information about the external document(s) can be shared via the public user interface. |  | N |

***

*PUI = Public User Interface. 