# Data Cleanup [IN PROGRESS]

## Extract dates from mixed title/date field
### Requirements
Data is in column Title/Date

### Steps
1. [NEED TO FLIP MONTHS AND YEARS IN FORMAT Jan 1990 to 1990 Jan OR FIX EXPRESSION BELOW]
2. Edit Columns > Split into multiple columns with separator (regular expression and only split into 2 columns):
`[,][ ](?=[\[\(c]*[a]*[.]*[ ]*[0-9]{2})|[,][ ](?=[u][n][d][a][t][e][d])`

## Date transformations
### Requirements
Data is in column Date Expression

### Steps
1. Edit Cells > Transform on column Date Expression with expression `value.replace(/-$/,"-?").replace("-present","-?")`
2. Edit Cells > Transform on column Date Expression with expression `value.replace("n.d.","undated").replace("no date","undated")`
3. Edit Cells > Transform on column Date Expression with expression `value.replace("c.","approximately").replace("ca.","approximately").replace("Deapproximately","Dec")`

### JSON



## Flattening file levels in SSC accession inventories
### Requirements
Data is in 4 columns
1. Box
2. Folder
3. Title/Date 1
4. Title/Date 2

### Steps
1. Fill down column Title/Date 1
2. Facet out null values in column Title/Date 2
3. Edit Cells > Transform on column Title/Date 1 with expression `value + " -- " + cells['Title/Date 2'].value`
4. Remove column Title/Date 2
5. Rename column Title/Date 1 to Title/Date
6. Facet for null values in column Box
7. Remove matching rows

### JSON
`[
  {
    "op": "core/fill-down",
    "description": "Fill down cells in column Title/Date 1",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Title/Date 1"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Title/Date 1 using expression grel:value + \" -- \" + cells['Title/Date 2'].value",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Title/Date 2",
          "expression": "isNull(value).toString()",
          "columnName": "Title/Date 2",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "false",
                "l": "false"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Title/Date 1",
    "expression": "grel:value + \" -- \" + cells['Title/Date 2'].value",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/column-removal",
    "description": "Remove column Title/Date 2",
    "columnName": "Title/Date 2"
  },
  {
    "op": "core/column-rename",
    "description": "Rename column Title/Date 1 to Title/Date",
    "oldColumnName": "Title/Date 1",
    "newColumnName": "Title/Date"
  },
  {
    "op": "core/row-removal",
    "description": "Remove rows",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Box",
          "expression": "isNull(value).toString()",
          "columnName": "Box",
          "invert": false,
          "selection": [
            {
              "v": {
                "v": "true",
                "l": "true"
              }
            }
          ],
          "selectNumber": false,
          "selectDateTime": false,
          "selectBoolean": false,
          "omitBlank": false,
          "selectBlank": false,
          "omitError": false,
          "selectError": false
        }
      ],
      "mode": "row-based"
    }
  }
]`
