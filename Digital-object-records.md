A digital object record indicates whether an archival object has a digital instantiation and where it is located in a network- or web-accessible location, such as a file server or digital asset management system. The digital object record does not provide descriptive metadata about a digital object, as that is recorded and managed in the digital object record's parent archival object record.   Digital object records should always be associated with a resource record (and accession record, if applicable), never standing alone.  

Only minimal metadata is added to the Digital Object Record.  Descriptive and administrative metadata should be entered in the accession level and resource record.  

![archival-object-hierarchy](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-hierarchy.png)

![archival-object-digital-object-instance](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-digital-object-instance.png)

![archival-object-digital-object-relationship](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-digital-object-relationship.png)

# General description guidelines

In the accession record, in most cases, the digital object will represent the whole digital accession, which is usually ingested and packaged together in an Archival Information Package (AIP) and assigned one unique identifier.  In the Resource record, the same digital object will be linked to the Resource record as an archival object, if only minimal description is required. 

For example, an accession includes a flash drive containing 10 GB of files. The Digital Object will describe the entire contents of the flash drive with the title "Mary Mackey's digital files." The description will provide more detail as to the contents and types of materials. In the resource record, an archival object is created for the accession, and "Mary Mackey's digital files" is listed as a component with the same Digital Object record linked as an instance. For more information see [Describing computer media)[https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media].

When processing collections, and in some cases at the point of accessioning,  more detailed description of digital content is required and additional digital objects will need to be created. See for example, [description guidelines for  oral histories](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories).

# Page Table of Contents

[Container instance sub-record: Mandatory](#container-instance-sub-record-mandatory)

[Digital object record: Mandatory](#digital-object-record-mandatory)


# Container instance sub-record: Mandatory
| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Digital Object | Enter the digital object associated with the accession, resource, or archival object record. If the digital object record already exists in ArchivesSpace, type the digital object title into the box and the field will autocomplete or choose to Browse to select a digital object record using the browse function. If the digital object record doesn’t exist, follow instructions for creating a digital object record in the section on [digital object record creation and management](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-Object-Record-Creation-and-Management) and the section below for how to enter data appropriately into a digital object record. |  | Y |

# Digital object record: Mandatory

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | The title of the digital object record should carry over the title of the archival object record to which it is attached. | Kate Pearson interview with Jodi Schmidt (title for archival object and digital object records) | Y |
| Identifier | Enter an identifier that uniquely identifies the digital object as a whole. | smith_ca_80-07_b3036_f019_002 | Y |

## File versions sub-record

Add a file version for each separate storage location and online versions. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| File URI | Enter an identifier for the digital object that is accessible on the web; or the path of the object in storage. | https://compass.fivecolleges.edu/object/smith:731; or \\{server path}\10_college_history\smith_ca_001_2016A-034 | Y/N |
| Publish? | Check if the file version should be included in EAD exports or the PUI | | Y/N |
| Caption | Description of what this file version is, becomes the text of a link to the file URI in EAD exports | Example for a published file: "Link to video interview of Alice Bag"; or  "preservation file"  | Y/N |
| XLink Actuate Attribute | Select "onRequest" from dropdown list (for online public access file only) |  | Y/N |
| XLink Show Attribute | Select "new" from dropdown list (for online public access file only) |  | Y/N |



*PUI = public user interface

Do not publish digital object records if object lives only on the storage server; or any content that should not appear in the online finding aid.

**Note**: currently, when exporting EAD files, ArchivesSpace includes both published and unpublished file versions that are in the same digital object record [this has been reported as an issue]. You must therefore enter the public (online) version of the resource as a separate digital object; OR edit the ead file after exporting to delete any file versions that you do not want to appear in the finding aid.