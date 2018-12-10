# OpenRefine Functions

## Dates
### Transformations
Replace dates without end with question marks:
`value.replace(/-$/,"-?").replace("-present","-?")`

Replace n.d. and no date with undated:
`value.replace("n.d.","undated").replace("no date","undated")`

Replace c. and ca. with approximately:
`value.replace("c.","approximately").replace("ca.","approximately")`

Remove periods:
`value.replace(".","")`

Replace text for months with numbers:
`value.replace("January ","01/").replace("Jan ","01/").replace("February ","02/").replace("Feb ","02/").replace("March ","03/").replace("Mar ","03/").replace("April ","04/").replace("Apr ","04/").replace("May ","05/").replace("June ","06/").replace("Jun ","06/").replace("July ","07/").replace("Jul ","07/").replace("August ","08/").replace("Aug ","08/").replace("September ","09/").replace("Sep ","09/").replace("October ","10/").replace("Oct ","10/").replace("November ","11/").replace("Nov ","11/").replace("December ","12/").replace("Dec ","12/")`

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

If text remains at end of dates:
* Separator (regular expression, split into 2 columns, and do not delete column):
`\d{2}[.]`
* Delete first new column
* Rename second new column
* Separate out remaining text
* Separator (regular expression, split into two columns): `[.][ ][A-Za-z]`
* Delete second new column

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

### Extract (item) extents from mixed title/extent field
Separator (regular expression and only split into 2 columns):
`[.][ ](?=[0-9]+[ ][i][t][e][m])`