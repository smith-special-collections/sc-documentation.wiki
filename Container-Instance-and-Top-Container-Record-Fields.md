# Page Table of Contents

[Container instance sub-record: Mandatory](#container-instance-sub-record-mandatory)

[Top container record: Mandatory](#top-container-record-mandatory)

[Top container record: Optional](#top-container-record-optional)


***

# Container instance sub-record: Mandatory

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Type | Specify the type of materials being described. Enter Mixed Materials for all materials. | Mixed Materials | Y |
| Top Container | Enter the top container associated with the accession, resource, or archival object record. If the top container record already exists in ArchivesSpace, type the top container information into the box and the field will autocomplete or choose to Browse to select a top container record using the browse function. If the top container doesn’t exist, follow instructions for creating a top container record in the section on [container instance and top container record creation and management](https://github.com/smith-special-collections/sc-documentation/wiki/Container-Instance-and-Top-Container-Record-Creation-and-Management) and the section below for how to enter data appropriately into a top container record. |  | Y |
| Child Type | If any child containers, choose the type value that best describes the second-level of container within the top container. In some cases, there may not be a child container to associate with a top container, e.g. flat file folders. In most cases, this field and the next can be used to indicate, for example, a folder within a box, or another kind of container within the top container. | Folder | Y |
| Child Indicator | If any child containers, enter the number that identifies this child within the top container. Bulk ranges are okay to enter into this field. | 12 for folder 12 _**OR**_ 1-15 for folders 1-15 | Y |
| Grandchild Type | If any grandchild containers, choose the type value that best describes the third-level of container within the top container. In some cases, there may not be a grandchild container to associate with a top container. In some cases, this field and the next can be used to indicate, for example, an object within a child container within the top container. | Object | Y |
| Grandchild Indicator | If any child containers, enter the number that identifies this child within the top container. Bulk ranges are okay to enter into this field. | 3 for object 3 | Y |

# Top container record: Mandatory

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Container profile | Identify the profile (name and dimensions) of the top container that materials are housed within. If a container profile already exists, use the typeahead or browse to find the appropriate container profile to associate with the top container. If a container profile does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new profile be added. | Record carton [15d, 12h, 10w inches] extent measured by width | Y |
| Container type | Specify the type of top container that is being described in the Top Container record. In most cases, this will be Box. | Box | Y |
| Indicator | Enter the number that identifies the container. | 1 for Box 1 | Y |
| Barcode | (Barcodes are not currently being assigned. This field may currently be used for the unique ID associated with containers for the 2017 move to Young.) Record the barcode that uniquely identifies this container. | b00034 | Y |

## Locations sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Status | Enter the status of the container at this location. Is this the current location of the materials? Or is this location where the container was previously located? If a previous location sub-record is given, make sure to also create a sub-record for its current location and choose Current for this element. |  | N |
| Start date | Enter the date when the materials were first housed in this location. Use ISO 8601 formatting for the date in this field: YYYY-MM-DD. | 2017-06-23 | N |
| End date | This field should be used for location sub-records with the status Previous. Enter the date when the materials were last housed in this location. Use ISO 8601 formatting for the date in this field: YYYY-MM-DD. | 2017-05-13 | N |
| Location | If a location already exists, use the typeahead or browse to find the appropriate location to associate with the top container. If a location does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new location be added. | Young Library, 2, 219 [Range: 1, Section: A, Shelf: 1] | N |

# Top container record: Optional

## Locations sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Note | Enter any additional information about this container instance and its relation to this location. | This container was housed but not previously assigned a designated shelf in this location. | N |

*PUI = Public User Interface