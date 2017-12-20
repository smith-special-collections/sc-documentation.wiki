# Page table of contents

[Agents in accession or resource records](#agents-in-accession-or-resource-records)
 - [Agent links sub-record](#agent-links-sub-record)

[Agent record fields](#agent-record-fields)
 - [Mandatory](#mandatory)
   - [Basic information sub-record](#basic-information-sub-record)
   - [Name forms sub-record](#name-forms-sub-record)

 - [Mandatory, if known/any](#mandatory-if-known)
   - [Dates of existence sub-record](#dates-of-existence-sub-record)
   - [Dates of name use sub-record](#dates-of-name-use-sub-record)
   - [Contact details sub-record](#contact-details-sub-record)
     - [Telephone numbers sub-record](#telephone-numbers-sub-record)
   - [Notes sub-record](#notes-sub-record)
   - [Related agents sub-record](#related-agents-sub-record)
     - [Dates sub-record](#dates-sub-record)

 - [Optional](#optional)
   - [External documents sub-record](#external-documents-sub-record)


***


# Agents in accession or resource records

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
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the resource should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | N |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles. See the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records) for occasions when this field should be used and what terms are allowed. | 'Interviewee' for an oral history narrator | N |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). |  | Y, if subject |

# Agent record fields

## Mandatory

### Basic information sub-record
| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Agent type | This is a pre-populated field based on the agent type you have chosen to create. | Person | Y |
| Publish | Check if this agent record may be made accessible to the public. |  |  |

### Name forms sub-record
This sub-record records the different forms of an agent’s name. Each agent record must have at least one name form sub-record. 

An agent may also have multiple name forms. (Refer to [DACS 10.3](https://www2.archivists.org/standards/DACS/part_II/chapter_10/3_variant_forms_of_names) for additional guidance.) In the case where an agent has multiple name forms, staff need to assign a name form, or two different name forms, as authorized and a display name. An authorized name is the authoritative form of name, typically the name that has been taken from an authority file. The display name is the name that is displayed in searches and when linked to other records. When an agent record is published, all name forms are made accessible. Researchers will be able to search all name forms entered for an agent to pull up the agent record and view all name forms in the published agent record.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Authority ID: [DACS 13.2](https://www2.archivists.org/standards/DACS/part_II/chapter_13/2_authority_record_identifier) | Enter the unique identifier for the agent from the source from which it was acquired. | no2007092303 | Y |
| Source | Choose the vocabulary from which the term was taken. Terms taken from LCNAF should use the term ‘NACO Authority File’. If the term was locally created, enter ‘Local Sources’. | NACO Authority File | Y |
| Rules | For local names, choose the rules used to formulate the name entry. Staff should reference DACS or Resource Description and Access (RDA) when forming local names. | Describing Archives: A Content Standard | Y |
| Name order | Enter Indirect. This will display the name as [primary part of name], [rest of name]. | Indirect | Y |
| Primary part of name (for person and corporate entities): [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators), [DACS 10.1](https://www2.archivists.org/standards/DACS/part_II/chapter_10/1_authorized_form_of_name) | Enter the primary part of the person or corporate entity’s name. For a person agent, this will be their last name. For a corporate entity, the primary part of name may be the entirety of the organization’s name.
 | _**Cook**_ for Katsi Cook **OR** Jezebel Productions | Y |
| Family name (for family agents) | Enter the the last name of the family, followed by the term ‘family’. | Garrison family | Y |
| Rest of name | For person or corporate entity agents, enter the rest of the person or corporate entity’s name. For a person, this may be their first and middle names. | _**Dorothea de Forest Baldwin**_ for Dorothea de Forest Baldwin McCollester **OR** _**American Youth Commission**_ for American Council on Education. American Youth Commission | Y |
| Suffix | For Smith alumnae, record information pertaining  to an alumna’s class information should be entered in this field, in an alternative name form subrecord. Class information should be formatted as: 'Class of YYYY', 'Ex-Class of YYYY', 'Ada Comstock Scholar Class of YYYY', 'Class of YYYY (honorary degree)', 'GS Class of YYYY', 'MSW Class of YYYY', 'Special student in specialty, YYYY-YYYY'. | Ada Comstock Scholar Class of 2003 | Y |
| Dates | For names from an authority file that include dates, enter those dates as recorded. | 1906- | Y |


## Mandatory, if known

### Dates of existence sub-record
This sub-record indicates the dates in which an agent existed. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Enter Existence. | Existence | Y |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression of the agent's dates existence. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 1946 February 14-2011 August 2 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If the date is a range, choose Inclusive Dates. |  | Y |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 1946-02-14 | Y |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |

### Dates of name use sub-record
This sub-record indicates the dates in which the associated name was used for the agent. It is particularly useful for tracking when organizations change their names over time. Multiple dates of name use sub-records can be added per name. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Enter Usage. | Usage | Y |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression of the dates of name use. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 1980-1992 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If the date is a range, choose Inclusive Dates. |  | Y |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 1992 | Y |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |


### Contact details sub-record
This sub-record provides information about whom staff should contact for the agent and contact information for that agent or representative of the agent. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Contact name | Enter the name of the person serving as a contact for the agent. This could be the agent themself or a representative of the agent. It should be filled out as [rest of name] [primary part of name]. | Joan Davis | N |
| Address 1-3 | Enter the address of the agent. | Address 1: **_Smith College_**. Address 2: **_Smith College Special Collections_**. Address 3: _**14 Tyler Road**_. | N |
| City | Enter the city in which the contact person is located. | Northampton | N |
| State/Region | Enter the state/region in which the contact person is located. If entering a state, enter the state postal code. | MA | N |
| Country | Enter the country in which the contact person is located. | USA | N |
| Post code | Enter the post code in which the contact person is located. | 01063 | N |
| E-mail | Enter the email associated with the contact person. | specialcollections@smith.edu | N |
| Contact notes | Enter additional notes or contact information for the contact person. This should be used for information that would facilitate communication with the contact. This field may be used to indicate dates of last contact with the contact person, the address type associated with this sub-record, etc. | Rachel Ottawa is the primary contact for the Ottawa family. She has asked to be reached first by email, then by her home phone number. | N |

#### Telephone numbers sub-record
Multiple telephone numbers can be associated with a contact details sub-record.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Number type | Choose the telephone number type that is being entered into this sub-record. | Business | Y |
| Number | Enter the telephone number for the contact person. Include the country code for all telephone numbers. | +44 330 333 1144 | Y |
| Telephone extension | Enter the telephone number extension for the contact person. Enter ext. prior to the extension number. | ext. 2596 | Y |

### Notes sub-record
This sub-record includes additional descriptive information about an agent. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Note type | Choose Biographical / Historical. | Biographical / Historical | Y if published |
| Content: [DACS 11.2](https://www2.archivists.org/standards/DACS/part_II/chapter_11/2_historical_summary) | Record in narrative form the main life events, activities, functions, achievements, and/or roles of the entity being described. This may include information on gender, nationality, family, and religious or political affiliations. Wherever possible, devise dates as an integral component of the narrative description. This note differs from the biographical/historical note associated with a resource record because it specifically describes the agent, whereas the biographical/historical note in a resource record provides information about the agent in relation to the materials described in the resource record, i.e. their creation, maintenance, use, et. of the materials (see [DACS 2.7](https://www2.archivists.org/standards/DACS/part_I/chapter_2/7_administrative_biographical_history)). | Senda Berenson was born Senda Valvrojenski, March 19, 1868, in Vilna, Lithuania. Berenson trained at the Boston Normal School of Gymnastics and was hired at Smith in January 1892. Shortly after her appointment at Smith, Berenson read about the new sport of basketball and visited with Naismith to learn more about it. On March 22, 1893, she organized the first women's collegiate basketball game when her Smith freshmen and sophomores played against one another. In 1985, Berenson was elected to the Basketball Hall of Fame. Berenson died in February 16, 1954. | Y if published |
| Publish? | Check if this information may be made accessible to the public. |  |  |

### Related agents sub-record
Agents can be linked to other agents in the related agents sub-record. This sub-record also indicates the kind of relationship between agents. 

There are three types of relationships that link agents:

**Associative relationship:** use this to link agents that have a purely associative relationship. For example, this could be used to link agents that have a friendship with one another or are associated through an activity or organization.

* Individuals that are associated through an activity or organization.
* Departments of the same parent organizaiton

**Earlier/later relationship:** use this to link immediate predecessor or successor agents. 

* Organization that was merged or acquired by another

**Parent/child relationship:** use this to link agents that are linked in a hierarchical way. This could be a literal parent to a child agent linkage, or it could be an employee linked to their boss.

* Guardians and their children
* Employees linked to their employers or supervisors
* Departments and their parent organization


| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Relationship | Choose the type of relationship that the agent has to the related agent. | Agent record: Smith College Department of Art + related agent sub-record: Smith College = **Parent / Child Relationship** | Y |
| Relationship type | For earlier/later relationships and parent/child relationship, choose a type to further define the relationship type. | Agent record: Smith College Department of Art + related agent sub-record: Smith College = _**Child of Related**_ relationship type  | Y |
| Related agent | Enter the related agent to whom this agent is associated. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in this section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). | Smith College | Y |
| Description | Enter additional information about the relationship between the agents. | Smith College Department of Art is an academic department of Smith College. | Y |

#### Dates sub-record
This dates sub-record records the length of an agent's relationship with its related agent.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Enter Agent Relation. | Agent Relation | Y |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression of the dates of the relationship between agents. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 1980-1992 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If the date is a range, choose Inclusive Dates. |  | Y |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 1992 | Y |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |

## Optional

### External documents sub-record
The external documents sub-record is used to link to external documentation that provides additional information about the agent. This could be used to provide a citation for an alumna’s memorial in the Smith Alumnae Quarterly, the website for an organization, etc.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Enter the title of the external document providing additional information about the agent. | Obituary in the Smith Alumnae Quarterly | Y if published |
| Location | Enter the citation or location of the external document. | Smith Alumnae Quarterly, volume 88, issue 1, November 2001, page 85. | Y if published |
| Publish? | Check if this external document and its location may be made accessible to the public. |  |  |


***

*PUI = Public User Interface.