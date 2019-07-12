# What are subjects?
Subject records are used to control information about topics, geographic names, genre and form terms, occupations, functions, and uniform titles in ArchivesSpace that serve as important access points to facilitate discovery of the materials being described. There are 10 types of subjects in ArchivesSpace:

* Cultural context
* Function
* Genre/form
* Geographic
* Occupation
* Style/period
* Technique
* Temporal
* Topical
* Uniform title

Subject records can be created before or at the time of accession, resource, or digital object description. These records can also be managed separately from resource descriptions. Existing subject records can be associated with accession, resource, or digital object records by linking at any level of description.

Subject terms are shared across the three Special Collections repositories in ArchivesSpace. Creation of and updates to terms will affect all three collecting units, so be mindful when creating and editing terms. When creating terms, ensure that the term that you would like to add does not exist, in some shape or form, in ArchivesSpace.

Subject terms function most effectively in ArchivesSpace when derived from broadly shared standard thesauri or controlled vocabularies, such as [Library of Congress Subject Headings (LCSH)](http://id.loc.gov/), the [Art and Architecture Thesaurus (AAT)](http://www.getty.edu/research/tools/vocabularies/aat/), or the [Thesaurus for Geographic Names (TGN)](http://www.getty.edu/research/tools/vocabularies/tgn/index.html). Special Collections staff should adhere closely to the rules and standards associated with specific thesauri, controlled vocabulary, or authority file from which the subject term has been derived. This will provide for better discovery of materials by all users of ArchivesSpace -- staff and researchers -- and subject association between accession, resource, and digital object records. 

If appropriate terms do not exist in broadly shared thesauri or controlled vocabularies, local terms can be created. However, this should be done in discussion with the Metadata and Technical Services Archivist or Head of Special Collections Technical Services. When local terms are created, usage of the local term should be documented in the subject record to allow for the term to be properly used by staff in the future.

[Mandatory](#mandatory)
* [Basic information sub-record](#basic-information-sub-record)
* [Terms and subdivisions sub-record](#terms-and-subdivisions-sub-record)

[Optional](#optional)
* [External documents sub-record](#external-documents-sub-record)


***

# Mandatory

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Authority ID | Enter the unique identifier for the record from the source from which it was acquired.  | LCSH term: no2011168002 | N |
| Source | Choose the vocabulary from which the term was taken. If the term was locally created, enter Local Sources. | Art & Architecture Thesaurus  | Y |
| Scope note | If a locally-created term, provide a definition of the term and its use as a subject term. If useful, also explain how the term might not be used. | For term Gender non-conforming people: ‘This term is used to refer to people who do not follow other people’s ideas or stereotypes about how they should look or act based on the gender they were assigned at birth.’ | Y |


## Terms and subdivisions sub-record
Complex subject terms should be anatomized into their component parts. Each part should have a term or subdivision sub-record. As much as possible, keep subjects as uncomplex by limiting the number of subdivisions associated with a term. 

![subject-terms-subdivisions](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/subject-terms-subdivisions.png)

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Term | Enter the subject term or, if adding a subdivision to primary term, enter subdivision term. | Women | Y |
| Type | Choose the type or category of term entered in the field above. | Topical | Y |



# Optional

## External documents sub-record
Associate an external document with a subject record when it provides additional context about the subject term.

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | Provide a meaningful title for the documentation being associated with the accession. | Definition of gender neutral | Y if published |
| Location | Enter the location of the external document. | https://en.wikipedia.org/wiki/Gender_neutrality | Y if published |
| Publish? | Check if external document title and location may be accessible by the public. |  |  |


***
*PUI = Public User Interface.