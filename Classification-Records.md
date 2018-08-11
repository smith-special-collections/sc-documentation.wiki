What is a classification record?
Classifications are used to define a repository's overall arrangement scheme. The most obvious application of classifications is for College Archives records, which has a provenance-based classification scheme. Resources and accessions may be linked to classifications, in order to articulate and associate their described materials to the intellectual hierarchy designated for the whole or part of a repository's records. 

Classifications are displayed in a tree structure. In Special Collections, the record group is typically used as the root term from which the classification terms (in our case, subgroups) are comprised. Each root term can contain zero or more classification terms.

# Page Table of Contents
[Mandatory](#mandatory)
- [Basic information sub-record](#basic-information-sub-record)
- [Record links sub-record](#record-links-sub-record)

[Optional](#optional)
- [Basic information sub-record (optional)](#basic-information-sub-record-optional)


# Mandatory

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Identifier | Provide a unique identifier for the classification. | 032.01 | Y |
| Title | Enter the title of the classification or classification term. The title will typically indicate the provenance or subject of materials related to the classification or classification term. | Jill Ker Conway | Y |
| Creator: [DACS 2.6](https://www2.archivists.org/standards/DACS/part_I/chapter_2/6_name_of_creators) | Enter the agent that created the materials linked to the classification or classification term. If the agent already exists in ArchivesSpace, type the agent’s name into the box and the field will autocomplete or choose to Browse to select an agent using the browse function. If the agent doesn’t exist, follow instructions for creating an agent in the section on [agent records](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-records). |  | Y |


## Record links sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Record | use the typeahead or browse to find the appropriate accession, digital object, or resource record to link to the classification or classification term. | 039 would have a link to the resource record for _Campus Cat records_ | Y |

![classification-add-record-link](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/classification-add-record-link.png)

# Optional

## Basic information sub-record (optional)

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Description | Define the classification term or provide additional information about it, such as name/title changes over time. | The Conway Innovation & Entrepreneurship Center was formerly the Women & Financial Independence Program. | Y |

***

*PUI = Public User Interface. 