# Page table of contents

[Location record](#location-record)
  - [Mandatory: location](#mandatory-location)
  - [Optional: location](#optional-location)
  - [Mandatory: single location coordinates](#mandatory-single-location-coordinates)
  - [Mandatory: batch location coordinates](#mandatory-batch-location-coordinates)

[Location profile record](#location-profile-record)
  - [Mandatory: location profile](#mandatory-location-profile)


***

# Location record

## Mandatory: location

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Building | Enter the building in which a location exists. | Young Library | N |
| Floor | Enter the floor on which a location exists. | 2 | N |
| Room | Enter the room number in which a location exists. Room numbers should be used as they are assigned on room number plaques. This should be a numeric character. | 219 | N |
| Area | Enter the area in which a location exists. This should only be used for West Street locations. | Stacks | N |
| Location profile | Identify the location profile associated with the location. If a location profile already exists, use the typeahead or browse to find the appropriate container profile to associate with the top container. If a location profile does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new profile be added. | Standard stack shelf [12d, 16h, 35w Inches] | N |

## Optional: location

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Repository | Enter the Special Collections unit repository that may be associated with a location. When collection materials from multiple SC units are mixed within a location, this field should not be filled out. | For Young 102, repository is Mortimer Rare Book Collection | N |
| Function Type | Indicate whether the location has a special purpose. | Arrivals | N |


## Mandatory: single location coordinates

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Coordinate label 1 | Enter a label for this primary location coordinate. | Range **OR** Flat file cabinet **OR** Microfilm cabinet | N |
| Coordinate indicator 1 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 1. | Range _**1**_ **OR** Flat file cabinet _**14**_ | N |
| Coordinate label 2 | Enter a label for this secondary location coordinate. | Section **OR** Drawer | N |
| Coordinate indicator 2 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 2. | Section _**A**_ **OR** Drawer _**2**_ | N |
| Coordinate label 3 | Enter a label for this tertiary location coordinate. | Shelf | N |
| Coordinate indicator 3 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 3. | Shelf _**7**_ | N |

![location-single-coordinates](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/location-single-coordinates.png)

## Mandatory: batch location coordinates

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Coordinate range 1 label | Enter a label for this primary location coordinate. |  Range **OR** Flat file cabinet **OR** Microfilm cabinet | N |
| Coordinate range 1 start | Enter the number that begins the coordinate range 1 and uniquely identifies this location. | Range _**1**_-4 | N |
| Coordinate range 1 end | Enter the number that ends the coordinate range 1 and uniquely identifies this location. | Range 1-_**4**_ | N |
| Coordinate range 2 label | Enter a label for this secondary location coordinate. | Section OR Drawer | N |
| Coordinate range 2 start | Enter the number that begins the coordinate range 2 and uniquely identifies this location. | Section _**A**_-F | N |
| Coordinate range 2 end | Enter the number that ends the coordinate range 2 and uniquely identifies this location. | Section A-_**F**_ | N |
| Coordinate range 3 label | Enter a label for this tertiary location coordinate. | Shelf | N |
| Coordinate range 3 start | Enter the number that begins the coordinate range 3 and uniquely identifies this location. | Shelf _**1**_-7 | N |
| Coordinate range 3 end | Enter the number that ends the coordinate range 3 and uniquely identifies this location. | Shelf 1-_**7**_ | N |

![location-batch-coordinates](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/location-batch-coordinates.png)

# Location profile record

## Mandatory: location profile

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Name | Provide a name for the location unit being described in the profile record. | Young 219 shelf | N |
| Dimension units | Specify the unit of measurement for dimensions. Enter inches. | Inches | N |
| Depth | Enter the depth of the location unit. This is the measurement of the location unit from, for example, the front edge of a shelf to the back edge. | 12 | N |
| Height | Enter the height of the location unit. This is the measurement of the location unit from, for example, the top-to-bottom space between shelves. | 16 | N |
| Width | Enter the width of the location unit. This is the measurement of the location unit from, for example, the right side of a shelf to the left side. | 35 | N |


***

*PUI = Public User Interface