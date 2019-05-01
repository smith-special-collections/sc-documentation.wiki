# Data Cleanup [IN PROGRESS]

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


## Extract dates from mixed title/date field
### Requirements
Data is in column Title/Date

### Steps
1. Edit Cells > Transform on column Date Expression with expression `value.replace("n.d.","undated").replace("no date","undated")`
2. Edit Columns > Split into multiple columns with separator (regular expression and only split into 2 columns):
`[,][ ](?=[\[\(c]*[a]*[.]*[ ]*[0-9]{2})|[,][ ](?=[u][n][d][a][t][e][d])|[,][ ](?=[A-Za-z]{3}[.]*[ ][0-9]{2})`
3. Rename column Title/Date 1 to Title
4. Rename column Title/Date 2 to Date Expression

### JSON

## Date transformations
### Requirements
Data is in column Date Expression

### Steps
1. Edit Cells > Transform on column Date Expression with expression `value.replace(/-$/,"-?").replace("-present","-?")`
2. Edit Cells > Transform on column Date Expression with expression `value.replace("c.","approximately").replace("ca.","approximately").replace("Deapproximately","Dec").replace("circa","approximately")`
3. Edit Cells > Transform on column Date Expression with expression `value.replace(".","")`

### JSON
`[
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Expression using expression grel:value.replace(/-$/,\"-?\").replace(\"-present\",\"-?\")",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date Expression",
    "expression": "grel:value.replace(/-$/,\"-?\").replace(\"-present\",\"-?\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Expression using expression grel:value.replace(\"c.\",\"approximately\").replace(\"ca.\",\"approximately\").replace(\"Deapproximately\",\"Dec\").replace(\"circa\",\"approximately\")",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date Expression",
    "expression": "grel:value.replace(\"c.\",\"approximately\").replace(\"ca.\",\"approximately\").replace(\"Deapproximately\",\"Dec\").replace(\"circa\",\"approximately\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Expression using expression grel:value.replace(\".\",\"\")",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date Expression",
    "expression": "grel:value.replace(\".\",\"\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  }
]`

## Split Date Expression into Begin and End
### Requirements
Data is in column Date Expression

### Steps
1. Edit Columns > Split into multiple columns with separator `-` (only split into 2 columns and do not remove column)
2. Rename Date Expression 1 to Date Begin
3. Rename Date Expression 2 to Date End
4. Text filter (regular expression) on Date Begin `^19\d{2}`
5. Text filter (regular expression) on Date End `^\d{2}$`
6. Edit Cells > Transform on column Date End with expression `"19" + value`
7. Text filter (regular expression) on Date Begin `^20\d{2}`
8. Text filter (regular expression) on Date End `^\d{2}$`
9. Edit Cells > Transform on column Date End with expression `"20" + value`

### JSON
`[
  {
    "op": "core/column-split",
    "description": "Split column Date Expression by separator",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date Expression",
    "guessCellType": false,
    "removeOriginalColumn": false,
    "mode": "separator",
    "separator": "-",
    "regex": false,
    "maxColumns": 2
  },
  {
    "op": "core/column-rename",
    "description": "Rename column Date Expression 1 to Date Begin",
    "oldColumnName": "Date Expression 1",
    "newColumnName": "Date Begin"
  },
  {
    "op": "core/column-rename",
    "description": "Rename column Date Expression 2 to Date End",
    "oldColumnName": "Date Expression 2",
    "newColumnName": "Date End"
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:\"19\" + value",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "^19\\d{2}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        },
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "^\\d{2}$",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:\"19\" + value",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:\"20\" + value",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "^20\\d{2}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        },
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "^\\d{2}$",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:\"20\" + value",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  }
]`

## Change dates to standard format
### Requirements
Data is in columns Date Begin and Date End
Note: Currently only changes dates in following formats
* Jan 22, 1980
* January 22, 1980
* Jan 1980
* January 1980
* 22 Jan 1980
* 22 January 1980

### Steps (done to each column)
1. Edit Cells > Transform with expression `value.replace("January","Jan").replace("February","Feb").replace("March","Mar").replace("April","Apr").replace("June","Jun").replace("July","Jul").replace("August","Aug").replace("September","Sep").replace("October","Oct").replace("November","Nov").replace("December","Dec")`
2. Text filter (regular expression) `^\d+ \w{3} \d{4}`
3. Edit Cells > Transform with expression `value.toDate("dd MMM yyyy").toString("yyyy-MM-dd")`
4. Text filter (regular expression) `^\w{3} \d{4}`
5. Edit Cells > Transform with expression `value.toDate("MMM yyyy").toString("yyyy-MM")`
6. Text filter (regular expression) `^\w{3} \d+, \d{4}`
7. Edit Cells > Transform with expression `value.toDate("MMM dd, yyyy").toString("yyyy-MM-dd")`

### JSON
`[
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Begin using expression grel:value.replace(\"January\",\"Jan\").replace(\"February\",\"Feb\").replace(\"March\",\"Mar\").replace(\"April\",\"Apr\").replace(\"June\",\"Jun\").replace(\"July\",\"Jul\").replace(\"August\",\"Aug\").replace(\"September\",\"Sep\").replace(\"October\",\"Oct\").replace(\"November\",\"Nov\").replace(\"December\",\"Dec\")",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date Begin",
    "expression": "grel:value.replace(\"January\",\"Jan\").replace(\"February\",\"Feb\").replace(\"March\",\"Mar\").replace(\"April\",\"Apr\").replace(\"June\",\"Jun\").replace(\"July\",\"Jul\").replace(\"August\",\"Aug\").replace(\"September\",\"Sep\").replace(\"October\",\"Oct\").replace(\"November\",\"Nov\").replace(\"December\",\"Dec\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:value.replace(\"January\",\"Jan\").replace(\"February\",\"Feb\").replace(\"March\",\"Mar\").replace(\"April\",\"Apr\").replace(\"June\",\"Jun\").replace(\"July\",\"Jul\").replace(\"August\",\"Aug\").replace(\"September\",\"Sep\").replace(\"October\",\"Oct\").replace(\"November\",\"Nov\").replace(\"December\",\"Dec\")",
    "engineConfig": {
      "facets": [],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:value.replace(\"January\",\"Jan\").replace(\"February\",\"Feb\").replace(\"March\",\"Mar\").replace(\"April\",\"Apr\").replace(\"June\",\"Jun\").replace(\"July\",\"Jul\").replace(\"August\",\"Aug\").replace(\"September\",\"Sep\").replace(\"October\",\"Oct\").replace(\"November\",\"Nov\").replace(\"December\",\"Dec\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Begin using expression grel:value.toDate(\"dd MMM yyyy\").toString(\"yyyy-MM-dd\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "^\\d+ \\w{3} \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date Begin",
    "expression": "grel:value.toDate(\"dd MMM yyyy\").toString(\"yyyy-MM-dd\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:value.toDate(\"dd MMM yyyy\").toString(\"yyyy-MM-dd\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "^\\d+ \\w{3} \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:value.toDate(\"dd MMM yyyy\").toString(\"yyyy-MM-dd\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Begin using expression grel:value.toDate(\"MMM yyyy\").toString(\"yyyy-MM\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "^\\w{3} \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date Begin",
    "expression": "grel:value.toDate(\"MMM yyyy\").toString(\"yyyy-MM\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:value.toDate(\"MMM yyyy\").toString(\"yyyy-MM\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        },
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "^\\w{3} \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:value.toDate(\"MMM yyyy\").toString(\"yyyy-MM\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date Begin using expression grel:value.toDate(\"MMM dd, yyyy\").toString(\"yyyy-MM-dd\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "^\\w{3} \\d+, \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        },
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date Begin",
    "expression": "grel:value.toDate(\"MMM dd, yyyy\").toString(\"yyyy-MM-dd\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  },
  {
    "op": "core/text-transform",
    "description": "Text transform on cells in column Date End using expression grel:value.toDate(\"MMM dd, yyyy\").toString(\"yyyy-MM-dd\")",
    "engineConfig": {
      "facets": [
        {
          "name": "Date Begin",
          "columnName": "Date Begin",
          "query": "",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        },
        {
          "name": "Date End",
          "columnName": "Date End",
          "query": "^\\w{3} \\d+, \\d{4}",
          "mode": "regex",
          "caseSensitive": false,
          "invert": false,
          "type": "text"
        }
      ],
      "mode": "row-based"
    },
    "columnName": "Date End",
    "expression": "grel:value.toDate(\"MMM dd, yyyy\").toString(\"yyyy-MM-dd\")",
    "onError": "keep-original",
    "repeat": false,
    "repeatCount": 10
  }
]`
