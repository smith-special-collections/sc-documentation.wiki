# OpenRefine Functions

## Dates
### Transformations
Replace dates without end with question marks:
`value.replace(/-$/,"-?")`

Replace -present with question marks:
`value.replace("-present","-?")`

Replace n.d. with undated:
`value.replace("n.d.","undated")`

Replace c. with approximately:
`value.replace("c.","approximately")`

### Split Date Expression into Begin and End
Separator:
`,|-`

### Create certainty column
* Text filter for "approximately"
* Add column based on column
* `value.replace(value,"Approximate")`

## General
### Transformations
Add text to beginning of cell:
`"Text" + value`

Add text to end of cell:
`value + "Text"`

### Other
Create blank column (using add column based on column):
`value.replace(value,"")`