Agent link sub-records are sub-records within [Accession Records](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Record-Fields), [Resource Records](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Records), and [Digital Object Records](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-Object-Record-Fields) that link an [agent](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records) to the accession, resource, or digital object. Agent records can be associated with a resource record at any [level of description](https://github.com/smith-special-collections/sc-documentation/wiki/Multilevel-resource-record-creation-and-management) (collection, series, file, etc.).

There are three roles by which an agent may be related to an accession, resource, or digital object:

* Creator: designates the agent with primary responsibility for having created the material being described. Creator can encompass, at varying levels in a multilevel description, the person, family, or corporate entity responsible for the archival provenance of the material being described, or for the intellectual content of that same material.
* Source: Designates the immediate source of acquisition of the materials being described.
* Subject: Indicates that the materials being described are topically about the named person, family, or corporate entity in some respect. 

In most cases, the define relationship between the agent and the materials is adequately defined using the Role field, but in some cases, the role played by the agent should be further defined using the Relator field. The following are authorized role/relator combinations:

| Role | Description | Relators which may be used with this Role | Notes |
| ------------- | ------------- | ------------- | ------------- |
| Source | Immediate source of acquisition | Donor, Depositor, Seller | Source is mandatory |
| Creator | Agent that created the materials | Author, Collector, Compiler, Collaborator, Data Contributor, Editor, Interviewee, Interviewer, Sponsor, Transcriber | Creator is mandatory. See [Describing Oral Histories](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories) for guidance on how to use Relators in that context |
| Subject | Agent that the materials are about | | Note that the Creator is often but not necessarily a Subject of the materials she creates |

Note that ArchivesSpace will allow relators to be used with any role, but relators should only be used with the roles designated above.

Agent link sub-records are repeatable, so it is possible to link a single agent to a single Accession, Resource, or Digital Object in multiple ways simultaneously. This is routinely done when the creator of some material is also the person who donated them. In this case, the single agent record is linked once as the creator and once as the donor.

In accessions and top-level resource records, agent records must be linked for both the agent(s) that created the materials and the agent(s) that donated or transferred the materials to Special Collections. Agents that are the subject of an accession or resource are also required, if the agents are different than the creator.


| Field | Description | Example | Visible in PUI |
| ------------- | ------------- | ------------- | ------------- |
| Role | Agent records must be entered for both the agent that created the record and the agent that donated or transferred the materials to Special Collections. Agents that created the materials in the accession should be given the designation 'Creator'. Agents that donated or transferred materials to Special Collections should be given the designation 'Source'. Agents that are the subject of the materials should be given the designation 'Agent'. | | N |
| Relator | The relator term specifies the role the agent has played in relation to the materials. This field should only be used for certain roles, as outlined above | | N |
| Agents: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent associated with the designated role of creator or source. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). | | Y, if subject |

![accession-agent-links](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/accession-agent-links.png)
