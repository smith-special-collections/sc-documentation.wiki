# Describing computer media in ArchivesSpace
(See also the full [Workflow for Computer Media](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-computer-media) found in collections)

## Overview:
* Accessioning Archivist enters description of the physical media in the Accession and Resource record as an archival object
* The title of the archival object should reflect the content rather than media type. If unable to identify content type, use a generic title such as "Digital files" 
* Digital Archivist migrates digital content off the media and adds the Digital Object record(s) to the Accession and Resource records, and enhances description of the content if necessary. 

## Complete these fields as follows:

### ACCESSION RECORD
**Extents** (Accession record): 

The Accessioning Archivist (AA)  will describe media items, example:
* Portion: Part
* Number: 4 
* Type: items
* Container summary: 3 CDs and 1 flash drive 

The Digital Preservation Archivist (DPA) will add the extent for files (MB or GB), example:
* Portion: Part
* Number: 906 
* Type: Megabytes
* Container summary: 111 files and 2 ISO disk images made from CDs and flash drive

**Instances** (Accession record): describe paper, media and digital objects as 3 separate instances:
1. Paper:
* Type: Mixed materials
* Top container:  Box (Accession, box no.)

2. Computer media: 
* Type: Computer disks
* Top container:  Box (Accession, box no.)

3. Digital files:
* Type: Digital Object 
* Top container: (title of Digital Object)

**Subjects**:  Media formats may also be added as Subjects, but prefer general term “Electronic records” and “Computer media”

**Events** (Accession record):  

DPA will add an Event record to the accession record to document preservation processes, example:
* Type: Migration
* Outcome note example: “3 CDs and 1 flash drive were migrated successfully to networked storage.”
* Date  label: Event
* Agent role: Implementer; link to staff name
* Record link: Accession

**Disposition** (Accession record):  

For any media items not retained, enter a Disposition note in the Accession record. 
* For example: “1 CD containing a commercial copy of Microsoft Works was not accessioned, and was [destroyed/returned to donor].”
* refer to the deed of gift for donor’s wishes for disposition of materials
* inform collection steward.

See [example accession record in ArchivesSpace](https://archivesspace.smith.edu/accessions/5067)

### RESOURCE RECORD:

Create an Archival Object for the media items. The title and description should describe the content of the media, just as you would for any material according to ArchivesSpace Guidelines. If content of media is unclear, enter a generic title and description; the DPA will enhance these fields after the contents are recovered from the media.

**Extents **and **Instances**: follow the same guidelines as for Accessions, but at the archival object level.

The DPA will need to update the following fields in both Accession and Resource records:
* Extents
* Instances - Digital Objects
* Conditions governing use (if different for digital, e.g. closed until assessed/processed)

In addition, the DPA will add:
*  Event record to the Accession record, if appropriate
* Additional descriptive information about the contents of the digital materials  in Resource Record, if needed

