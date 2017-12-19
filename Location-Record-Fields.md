# Page table of contents

[Location record](#location-record)
  - [Mandatory: single location](#mandatory-single-location)
  - [Optional: single location](#optional-single-location)
  - [Mandatory: batch locations](#mandatory-batch-locations)
  - [Optional: batch locations](#optional-batch-locations)

[Location profile record](#location-profile-record)
  - [Mandatory: location profile](#mandatory-location-profile)
  - [Optional: location profile](#optional-location-profile)


***

# Location record

## Mandatory: single location

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Building | Enter the building in which a location exists. | Young Library | N |
| Floor | Enter the floor on which a location exists. | 2 | N |
| Room | Enter the room number in which a location exists. Room numbers should be used as they are assigned on room number plaques. This should be a numeric character. | 219 | N |
| Area | Enter the area in which a location exists. This should only be used for West Street locations. | Stacks | N |
| Coordinate label 1 | Enter a label for this primary location coordinate. | Range **OR** Flat file cabinet **OR** Microfilm cabinet | N |
| Coordinate indicator 1 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 1. | Examples from combined values from these two fields: Range _**1**_ **OR** Flat file cabinet _**14**_ | N |
| Coordinate label 2 | Enter a label for this secondary location coordinate. | Section **OR** Drawer | N |
| Coordinate indicator 2 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 2. | Examples from combined values from these two fields: Section _**A**_ **OR** Drawer _**2**_ | N |
| Coordinate label 3 | Enter a label for this tertiary location coordinate. | Shelf | N |
| Coordinate indicator 3 | Enter a number that uniquely identifies this location. This number or letter is associated with coordinate label 3. | Examples from combined values from these two fields: Shelf _**7**_ | N |
| Location profile | Identify the location profile associated with the location. If a location profile already exists, use the typeahead or browse to find the appropriate container profile to associate with the top container. If a location profile does not exist, consult with the Head of SC Technical Services or the Metadata and Technical Services Archivist to propose that a new profile be added. | Standard stack shelf [12d, 16h, 35w Inches] | N |

## Optional: single location

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Repository | Enter the Special Collections unit repository that may be associated with a location. When collection materials from multiple SC units are mixed within a location, this field should not be filled out. | For Young 102, repository is Mortimer Rare Book Collection | N |
| Function Type | Indicate whether the location has a special purpose. | Arrivals | N |


## Mandatory: batch locations

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |

## Optional: batch locations

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |
| Name | Specify | Mixed | N |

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