A top container is the highest level container in which archival materials are housed. Top containers can be boxes, cartons, flat file folders, etc. Top containers may have other containers -- child or grandchild containers -- housed within them. For example, a top container could be a box, and it can have folders, which are child containers.

Top containers will be linked to a container profile, which provides additional information about the physical representation of the container -- its dimensions and type. Top containers will also be associated with location records, in order to maintain control of the container in the physical space in which it is located and to which it must be returned, if pulled for use.

Top containers and the records associated with top containers enable us to have more granular physical control of our materials: how many containers are associated with an accession or resource, where those containers are located, what is the amount of space needed to house the containers, etc. Top containers and their associated records can also be used with calculator tools that are associated with ArchivesSpace, such as the Calculate Extent tool, used to calculate the extent of an accession and resource record, as well as the extent of subsequent levels in a resource record.

![container-calculate-extent](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/container-calculate-extent.png)

# Top container record

## Mandatory: top container

### Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Container profile | Identify the profile (name and dimensions) of the top container that materials are housed within. If a container profile already exists, use the typeahead or browse to find the appropriate container profile to associate with the top container. If a container profile does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new profile be added. | Record carton [15d, 12h, 10w inches] extent measured by width | N |
| Container type | Specify the type of top container that is being described in the Top Container record. In most cases, this will be Box. | Box | Y |
| Indicator | Enter the number that identifies the container. | 1 for Box 1 | Y |
| Barcode | (Barcodes are not currently being assigned. This field may currently be used for the unique ID associated with containers for the 2017 move to Young.) Record the barcode that uniquely identifies this container. | b00034 | N |

### Locations sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Status | Enter the status of the container at this location. Is this the current location of the materials? Or is this location where the container was previously located? If a previous location sub-record is given, make sure to also create a sub-record for its current location and choose Current for this element. |  | N |
| Start date | Enter the date when the materials were first housed in this location. Use ISO 8601 formatting for the date in this field: YYYY-MM-DD. | 2017-06-23 | N |
| End date | This field should be used for location sub-records with the status Previous. Enter the date when the materials were last housed in this location. Use ISO 8601 formatting for the date in this field: YYYY-MM-DD. | 2017-05-13 | N |
| Location | If a location already exists, use the typeahead or browse to find the appropriate location to associate with the top container. If a location does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new location be added. | Young Library, 2, 219 [Range: 1, Section: A, Shelf: 1] | N |

## Optional: top container

## Locations sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Note | Enter any additional information about this container instance and its relation to this location. | This container was housed but not previously assigned a designated shelf in this location. | N |

