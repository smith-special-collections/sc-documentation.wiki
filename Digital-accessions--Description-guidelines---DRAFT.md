Protocols for Digital Accessions

Describing physical computer media

Accessioning Archivist will describe physical media; the Digital Archivist adds digital object record(s) to describe extracted files, and enhance content description if necessary. If the AA is unable to identify content type (AV or data), she should describe them in a general way then transfer the media to the DPA who will assess and enhance description one the media is processed [see draft workflow for computer media].  

Complete these fields as follows:

ACCESSION RECORD
Extents in Accession record: 
Accessioning Archivist (AA)  will describe media items, example:
Portion: Part
Number: 4 
Type: items
Container summary: 3 CDs and 1 flash drive 

Digital Preservation Archivist (DPA) will add the extent for files (MB or GB), example:
Portion: Part
Number: 906 
Type: Megabytes
Container summary: 111 files and 2 ISO disk images made from CDs and flash drive 

Instances in Accession record: describe paper, media and digital objects each 3 separate instances, as follows:
Paper:
Type: Mixed materials
Top container:  Box (Accession, box no.)
Computer media: 
Type: Computer disks
Top container:  Box (Accession, box no.)
Digital files:
Type: Digital Object 
Top container: (title of Digital Object)

Subjects (optional?)  Media formats could also be added as Subjects, but prefer general term “Electronic records” and “Computer media”

Events (Accession record):  DPA will add an Event record to the Accession (not Digital Object) to record information about digital content transferred off of media:
Type: Migration
Outcome note example: “3 CDs and 1 flash drive were migrated successfully to networked storage.”
Date  label: Event
Agent role: Implementer; link to staff name
Record link: Accession
.
Disposition (Accession record):  For any media items not retained, enter a Disposition note in 
example: 
“1 CD containing a commercial copy of Microsoft Works was not accessioned, and was [destroyed/returned to donor].”
refer to Deed re: donor’s wishes for disposition of materials
inform collection steward.

[see example:  Nussbaum 2017-S-0063]

RESOURCE RECORD:

Create an Archival Object for the media items. The title and description should describe the content of the media, just as you would for any material according to ArchivesSpace Guidelines. If content of media is unclear, enter a generic title and description; the DPA will enhance these fields after the contents are recovered from the media.

Extents and Instances: follow the same guidelines as for Accessions, but at the archival object level.

The DPA will need to update the following fields in both Accession and Resource records:
Extents
Instances - Digital Objects
Conditions governing use (if different for digital, e.g. closed until assessed/processed)

In addition, the DPA will add
Event record to the Accession record, if appropriate
Additional descriptive information about the contents of the digital materials  in Resource Record, if needed


Digital Objects -- -Overview

[DONE]  You can create a digital object record within the context of an accession or resource record and the digital object record will be automatically linked to the associated accession or resource record. Or you may create a digital object record directly in the digital object module then link to the digital object record from an appropriate accession or resource record or to one or more accession records or resource components. Digital object records should always be associated with a resource record (and accession record, if applicable), never standing alone.  

In the accession record, in most cases the digital object record may describe the digital accession as a whole.  The same digital object is linked to the archival object of the Resource record as an archival object.  In some cases however, more detailed description and additional digital objects will need to be added to the Resource record as component of the accession (archival objects), for example with  oral histories--see instructions.

Only minimal metadata is added to the Digital Object Record.  Descriptive and administrative metadata should be entered in the accession level and resource record.  

Basic information:  
* Title:  the title of the accession as a whole (if all digital); or a meaningful title for the digital part of the accession
* Identifier: the unique identifier for the digital object (AIP)
* Example: smith_ca_12-01_2017A-0144
* Publish?  Check only if there is an online version that researchers can access

File Versions:
* URI: enter the full url or file path of the location where this version of the digital object lives
* Caption: define the version of digital object: preservation file(s), access file(s), online access, archived website; access video, access transcript….
* Add a file version for each separate storage location (e.g. LibPres, LibAccess. online) 
* For different content types (e.g. transcript, video) create a separate archival object
* (for oral histories, see detailed instructions)

Example: a digital object instance for an accession of digital images received from donor Sophia Smith
* Title:  Sophia Smith digital  images 
* Identifier:  smith_ca_001_2016A-034
* Publish? Yes (if online access files exists)
File Version 1 (preservation files):
* URI: \\ad.smith.edu\files\Resources\libpres\ca\10_college_history\smith_ca_001_2016A-034
* Caption: preservation files
File Version 2 (access files):
* URI: \\ad.smith.edu\files\Resources\libaccess\ca\10_college_history\smith_ca_001_2016A-034_access
* Caption: access files
File Version 3 (online public):
* URI: https://compass.fivecolleges.edu/collections/sophia-smith-photographs
* Caption: Link to …
* XLink Actuate Attribute: onRequest
* XLink Show Attribute: new
