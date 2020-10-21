A digital object record indicates whether an archival object has a digital instantiation and where it is located in a network- or web-accessible location, such as a file server or digital asset management system. The digital object record does not provide descriptive metadata about a digital object, as that is recorded and managed in the digital object record's parent archival object record.   Digital object records should always be associated with a resource record (and accession record, if applicable), never standing alone.  

Only minimal metadata is added to the Digital Object Record.  Descriptive and administrative metadata should be entered in the accession level and resource record -- see general guidelines for [Born Digital description](https://github.com/smith-special-collections/sc-documentation/wiki/Born-digital-description-guidelines).

![archival-object-hierarchy](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-hierarchy.png)

![archival-object-digital-object-instance](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-digital-object-instance.png)

![archival-object-digital-object-relationship](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/archival-object-digital-object-relationship.png)


# Page Table of Contents

[Container instance sub-record: Mandatory](#container-instance-sub-record-mandatory)

[Digital object record: Mandatory](#digital-object-record-mandatory)

# Container instance sub-record: Mandatory
| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Digital Object | Enter the digital object associated with the accession, resource, or archival object record. If the digital object record already exists in ArchivesSpace, type the digital object title into the box and the field will autocomplete or choose to Browse to select a digital object record using the browse function. If the digital object record doesn’t exist, follow instructions for creating a digital object record in the section on digital object record creation and management and the section below for how to enter data appropriately into a digital object record. |  | Y |

# Digital object record: Mandatory

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | The title of the digital object record should carry over the title of the archival object record to which it is attached. | Kate Pearson interview with Jodi Schmidt (title for archival object and digital object records) | Y |
| Identifier | Enter an identifier that uniquely identifies the digital object as a whole. | smith_ca_80-07_b3036_f019_002 | Y |
| Publish? | Check if the digital object should be included in EAD exports or the PUI |Do not publish digital object records if they only have unpublished file versions. | Y/N |

## File versions sub-record

### Access and preservation file versions

Add a file version for each separate storage location and online versions. 

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| File URI | Enter an identifier for the digital object that is accessible on the web; or the path of the object in storage. | https://compass.fivecolleges.edu/object/smith:731; or \\{server path}\10_college_history\smith_ca_001_2016A-034 | Y/N |
| Publish? | Check if the file version should be included in EAD exports or the PUI |Do not publish digital object records if object lives only on the storage server; or any content that should not appear in the online finding aid. | Y/N |
| Caption | Description of what this file version is, becomes the text of a link to the file URI in EAD exports | Example for a published file: "Link to video interview of Alice Bag"; or  "preservation file"  | Y/N |
| XLink Actuate Attribute | Select "onRequest" from dropdown list (for online public access file only) |  | Y/N |
| XLink Show Attribute | Select "new" from dropdown list (for online public access file only) |  | Y/N |

### Thumbnail file versions

If the digital object is publicly accessible online, add a thumbnail file version if a thumbnail is available. You can add thumbnails in batch using the [add_thumbs_file_versions.py](https://github.com/smith-special-collections/sc-workflow-scripts/blob/master/add_thumbs_file_versions.py) script or add them manually as described below.

| Field | Description |
| ------------- | ------------- |
| File URI | Enter the url of the thumbnail that is accessible on the web. Example: https://compass.fivecolleges.edu/islandora/object/smith:387586/datastream/TN/view|
| Publish? | Check so that it will show up to the public in ArchivesSpace |
| Caption | Leave blank |
| Use Statement | Select "Image-Thumbnail" |
| XLink Actuate Attribute | Select "onLoad" from dropdown list |
| XLink Show Attribute | Select "embed" from dropdown list |


*PUI = public user interface
