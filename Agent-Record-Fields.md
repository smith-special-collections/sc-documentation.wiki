


# Mandatory

## Basic information sub-record
| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Agent type | This is a pre-populated field based on the agent type you have chosen to create. | Person | Y |
| Publish | Check if this agent record may be made accessible to the public. |  |  |


## Dates of existence sub-record
This sub-record indicates the dates in which an agent existed. The dates of existence sub-record is not required, unless information is known, in which case it is mandatory.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Enter Existence. | Existence | Y |
| Expression: [DACS 2.4](https://www2.archivists.org/standards/DACS/part_I/chapter_2/4_date) | Enter a natural language date expression of the agent's dates existence. Dates should be formatted as specified in DACS 2.4. If dates for the materials described are unknown, enter ‘undated’ as outlined in DACS 2.4. | 1946 February 14-2011 August 2 | Y |
| Type | Enter the type of normalized date information. If a single date is entered, choose Single. If the date is a range, choose Inclusive Dates. |  | Y |
| Begin and end | Enter normalized date(s), formatted as YYYY-MM-DD or YYYY-MM or YYYY. If a single date is entered in expression, enter the normalized date only in the begin field. If dates for the materials described are unknown, leave these fields blank. | 1946-02-14 | Y |
| Certainty | Choose one of the options to qualify the dates as potentially uncertain. | 'Approximate' for circa dates | N |

## Name forms sub-record
This sub-record records the different forms of an agent’s name. Each agent record must have at least one name form sub-record. 

An agent may also have multiple name forms. (Refer to [DACS 10.3](https://www2.archivists.org/standards/DACS/part_II/chapter_10/3_variant_forms_of_names) for additional guidance.) In the case where an agent has multiple name forms, staff need to assign a name form, or two different name forms, as authorized and a display name. An authorized name is the authoritative form of name, typically the name that has been taken from an authority file. The display name is the name that is displayed in searches and when linked to other records. When an agent record is published, all name forms are made accessible. Researchers will be able to search all name forms entered for an agent to pull up the agent record and view all name forms in the published agent record.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Authority ID: [DACS 13.2](https://www2.archivists.org/standards/DACS/part_II/chapter_13/2_authority_record_identifier) | Enter the unique identifier for the agent from the source from which it was acquired. | no2007092303 | Y |
| Source | Choose the vocabulary from which the term was taken. Terms taken from LCNAF should use the term ‘NACO Authority File’. If the term was locally created, enter ‘Local Sources’. | NACO Authority File | Y |
| Rules | For local names, choose the rules used to formulate the name entry. Staff should reference DACS or Resource Description and Access (RDA) when forming local names. | Describing Archives: A Content Standard | Y |
| Name order | Enter Indirect. This will display the name as [primary part of name], [rest of name]. | Indirect | Y |
| Primary part of name (for person and corporate entities): [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators), [DACS 10.1](https://www2.archivists.org/standards/DACS/part_II/chapter_10/1_authorized_form_of_name) | Enter | Women | Y |
| Family name (for family agents) | Enter | Women | Y |
| Title | Enter | Women | Y |
| Title | Enter | Women | Y |

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Label | Enter Existence. | Existence | Y |
| Expression | Enter | Women | Y |
| Type | Enter | Women | Y |
| Begin | Enter | Women | Y |
| End | Enter | Women | Y |
| Certainty | Enter | Women | Y |
| Title | Enter | Women | Y |
| Title | Enter | Women | Y |