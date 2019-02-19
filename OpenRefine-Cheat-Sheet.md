# Importing Data [IN PROGRESS]

## Word Inventories with Tables
Some Word inventories have data already in tables. This makes working with the data much easier.
1. Copy entire table and paste into blank Excel workbook.
2. Save workbook in desired location
3. Launch OpenRefine
4. Select Browse...
5. Select file
6. Click Next
7. Uncheck the boxes labeled "Parse next" and "Store blank rows."
8. Select Create Project on the top right

## Word Inventories without Tables
Most SSC accession inventories were created in Word without tables.  In order to bring it into OpenRefine, it must first be converted to a plain text file as follows:
1. Open the Word document
2. Click on File > Save As
3. Select desired location
4. Select "Plain Text" under Save as type
5. Click Save
6. Click OK
7. Open text file
8. Click Edit > Replace
9. In "Find what:" press the spacebar 6 times
10. Copy a tab "character" from the text and paste in the "Replace with:" field (you have to copy and paste it, because pressing the tab key moves to the next field)
11. Click File > Save

Now we can load it into OpenRefine using the following steps:
1. Launch OpenRefine
2. Select Browse...
3. Select file
4. Click Next
5. Under "Parse data as" click on "CSV / TSV / separator-based files"
6. Uncheck the boxes labeled "Parse next" and "Store blank rows."
7. Select Create Project on the top right

# OpenRefine Functions

## Dates
### Transformations
Replace dates without end with question marks:
`value.replace(/-$/,"-?").replace("-present","-?")`

Replace n.d. and no date with undated:
`value.replace("n.d.","undated").replace("no date","undated")`

Replace c. and ca. with approximately:
`value.replace("c.","approximately").replace("ca.","approximately").replace("Deapproximately","Dec")`

Remove periods:
`value.replace(".","")`

### Split Date Expression into Begin and End
* Text filter with regular expression: `^\d{4}\s\w{3,}-\D`
* Add year after dash (could probably be automated)
* Text filter with regular expression: `^\D{3,}\s\d+-\d{1,2}`
* Add year/month after dash (could probably be automated)
* Separator (split into 2 columns and do not delete column): `-`
* Rename new columns Date Begin and Date End
* Find and replace `, undated` with blank on both new columns
* Cluster and edit both columns to identify and cleanup messy data
* Text Facet both columns to identify and cleanup messy data

### Changing Date Begin and End Columns to Standard Date Format (once data is format "1950 Mar 1")
* Text filter with regular expression: `^\d{4} \w{3} \d+`
* Transform with `value.toDate("yyyy MMM dd").toString("yyyy-MM-dd")`
* Text filter with regular expression: `^\d{4} \w{3}`
* Transform with `value.toDate("yyyy MMM").toString("yyyy-MM")`

### Create certainty column from Date Expression
* Text filter with regular expression `approximately|\?`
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