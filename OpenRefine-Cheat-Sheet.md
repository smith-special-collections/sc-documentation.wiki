# OpenRefine Functions

## Dates
### Transformations
Replace dates without end with question marks:
`value.replace(/-$/,"-?").replace("-present","-?")`

Replace n.d. and no date with undated:
`value.replace("n.d.","undated").replace("no date","undated")`

Replace circa (and abbreviations) with approximately:
`value.replace("misc.","miscellaneous").replace("c.a.","approximately").replace("c.","approximately").replace("ca.","approximately").replace("Deapproximately","Dec").replace("circa","approximately")`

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
`[,][ ](?=[\[\(c]*[a]*[.]*[ ]*[0-9]{2})|[,][ ](?=[u][n][d][a][t][e][d])|[,][ ](?=[A-Za-z]{3}[.]*[ ][0-9]{2})`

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

Fill down box numbers
1. Filter out null values
2. Edit cells > Fill down

### Other
Create null column (using add column based on column):
`null`

Create blank column (using add column based on column):
`value.replace(value,"")`

Create blank row(s):
1. Download [GOKb Utilities extension](https://github.com/ostephens/refine-gokbutils)
2. Install (see [instructions](https://github.com/OpenRefine/OpenRefine/wiki/Installing-Extensions))
3. All > Edit rows > Prepend rows

### Extract (item) extents from mixed title/extent field
Separator (regular expression and only split into 2 columns):
`[ ](?=[0-9]{1,}+[ ][i][t][e][m])`

### Holding space for that dumb python thing I did for some reason
`[
  {
    "op": "core/column-addition",
    "description": "Create column id at index 3 based on column Title/Date 2 using expression grel:1",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "newColumnName": "id",
    "columnInsertIndex": 3,
    "baseColumnName": "Title/Date 2",
    "expression": "grel:1",
    "onError": "set-to-blank"
  },
  {
    "op": "core/column-move",
    "description": "Move column id to position 0",
    "columnName": "id",
    "index": 0
  },
  {
    "op": "core/blank-down",
    "description": "Blank down cells in column id",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "id"
  },
  {
    "op": "core/column-addition",
    "description": "Create column Title/Date 1 Temp at index 3 based on column Title/Date 1 using expression grel:value",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "newColumnName": "Title/Date 1 Temp",
    "columnInsertIndex": 3,
    "baseColumnName": "Title/Date 1",
    "expression": "grel:value",
    "onError": "set-to-blank"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Title/Date 1 Temp using expression grel:\"TEMP\" + row.index",
    "engineConfig": {
      "facets": [
        {
          "type": "list",
          "name": "Title/Date 1 Temp",
          "expression": "isBlank(value).toString()",
          "columnName": "Title/Date 1 Temp",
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
    },
    "columnName": "Title/Date 1 Temp",
    "expression": "grel:\"TEMP\" + row.index",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/column-addition",
    "description": "Create column Title/Date 1 Temp 2 at index 4 based on column Title/Date 1 Temp using expression jython:values = row['record']['cells']['Title/Date 1 Temp']['value']\nfor i, element in enumerate(values):\n    if value == element and i !=0:\n        return values[i - 1]",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "newColumnName": "Title/Date 1 Temp 2",
    "columnInsertIndex": 4,
    "baseColumnName": "Title/Date 1 Temp",
    "expression": "jython:values = row['record']['cells']['Title/Date 1 Temp']['value']\nfor i, element in enumerate(values):\n    if value == element and i !=0:\n        return values[i - 1]",
    "onError": "set-to-blank"
  },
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
    "description": "Text transform on cells in column Title/Date 1 Temp using expression grel:\"\"",
    "engineConfig": {
      "facets": [
        {
          "name": "Title/Date 1 Temp",
          "columnName": "Title/Date 1 Temp",
          "query": "TEMP",
          "mode": "text",
          "caseSensitive": true,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Title/Date 1 Temp",
    "expression": "grel:\"\"",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Title/Date 1 Temp 2 using expression grel:\"\"",
    "engineConfig": {
      "facets": [
        {
          "name": "Title/Date 1 Temp 2",
          "columnName": "Title/Date 1 Temp 2",
          "query": "TEMP",
          "mode": "text",
          "caseSensitive": true,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Title/Date 1 Temp 2",
    "expression": "grel:\"\"",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  }
]`

### Transforming dates (1980-1999)
`value.replace("/80","/1980").replace("/81","/1981").replace("/82","/1982").replace("/83","/1983").replace("/84","/1984").replace("/85","/1985").replace("/86","/1986").replace("/87","/1987").replace("/88","/1988").replace("/89","/1989").replace("/90","/1990").replace("/91","/1991").replace("/92","/1992").replace("/93","/1993").replace("/94","/1994").replace("/95","/1995").replace("/96","/1996").replace("/97","/1997").replace("/98","/1998").replace("/99","/1999")`