A container profile allows us to specify the kind of containers being used to house materials. As described above, when a container profiles is a associated with a top container, staff are able to utilize the extent calculator and automatically create extent sub-records and, when paired with location profile records, determine where there is shelf space to fit a container in a repository.

See also special rules for [container profile measurements](https://github.com/smith-special-collections/sc-documentation/wiki/Container-profile-measurements) prior to the move back to Neilson.

# Container profile record

## Mandatory: container profile

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Name | Enter the name of the container profile. Container profile names must be unique, so, for containers with the same name, include the dimensions in the name formatted as depth x height x width within parentheses. See example for formatting. | Flat box (16d x 3h x 20w) | N |
| Dimension units | Specify the unit of measurement for dimensions. Enter inches. | Inches | N |
| Extent dimension | Indicate the dimension used for calculating and stating the extent dimension of the materials in the container. The extent calculator uses this value to help determine extent of a resource or accession. Enter width.  | Width | N |
| Depth | Enter the depth of the container. This is the measurement of the container from the front of the container on the shelf to the back. | 16 | N |
| Height | Enter the height of the container. This is the measurement of the container from the bottom of the container on the shelf to the top. | 3 | N |
| Width | Enter the width of the container. This is the measurement of the container from the right side of the container on the shelf to the left side. | 20 | N |

## Optional: container profile

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| URL | Provide a link for an external description of the container or to the vendor from which the specific container can be obtained. | https://www.universityproducts.com/heavy-duty-roll-storage-tubes.html | N |
| Stacking limit | Indicate how many of the described containers can be stacked on top of one another. This number must be a whole, positive integer. | 3 | N |

