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

### Extract dates from mixed title/date field
Separator (regular expression and only split into 2 columns):
`[,][ ](?=[\[\(c]*[a]*[.]*[ ]*[0-9]{2})|[,][ ](?=[u][n][d][a][t][e][d])`

## General
### Transformations
Add text to beginning of cell:
`"Text" + value`

Add text to end of cell:
`value + "Text"`

Add columns to end of cells:
1. Filter out null values
2. `value + cells['COLUMN NAME'].value`
3. Remove column

Move data to different column:
1. Facet for appropriate rows
2. Select column to move to
3. `cells['COLUMN TO MOVE FROM'].value`

### Other
Create blank column (using add column based on column):
`value.replace(value,"")`