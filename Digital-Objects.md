## Overview
You can create a digital object record within the context of an accession or resource record and the digital object record will be automatically linked to the associated accession or resource record. Or you can create a digital object record directly in the digital object module then link to the digital object record from an appropriate accession or resource record or to one or more accession records or resource components. In either case, digital object records should always be associated with a resource record (and accession record, if applicable), never standing alone.  

For accessions, in most cases the digital object record will describe the digital accession as a whole (the AIP).  The same digital object record will link to the Resource record as an archival object, as described in the accessions workflow above. However, in some cases more detail may need to be added to the Resource record as components (children) of archival objects (e.g., oral history interviews--[see instructions](LINK).

Only minimal metadata is added to the Digital Object Record.  Descriptive and administrative metadata should be entered in the accession level and resource record.  

The only fields required in the Digital Object record are: 

### Basic information:  
* Title:  the title of the accession as a whole (if all digital); or a meaningful title for the digital part of the accession
* Identifier: the unique identifier for the entere digital object (AIP)
* Example: smith_ca_12-01_2017A-0144

### File Versions:
* URI: enter the full url or file path of the location where this version of the digital object lives
* Caption: define the version of digital object: preservation file(s), access file(s), online access, archived website; access video, access transcript….

Add a file version for each separate storage location (e.g. LibPres, LibAccess. online) 
For different content types (e.g. transcript, video) create a separate archival object
(for oral histories, see detailed instructions)

Example: a digital object instance for an accession of digital images received from donor Sophia Smith
Title:  Sophia Smith digital  images 
Identifier:  smith_ca_001_2016A-034
File Version 1:
URI: \\ad.smith.edu\files\Resources\libpres\ca\10_college_history\smith_ca_001_2016A-034
Caption: preservation files
File Version 2:
URI: \\ad.smith.edu\files\Resources\libaccess\ca\10_college_history\smith_ca_001_2016A-034_access
Caption: access files
File Version 3:
URI: https://compass.fivecolleges.edu/collections/sophia-smith-photographs
Caption: online access

