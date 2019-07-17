# Workflow for Importing Legacy Container Inventories
## Preliminary Step
Identify approach based on cost/benefit considerations
* Approach 1: Do not import legacy inventory
  * If the information is inaccurate or significantly out of date, it may be better to start from scratch.
* Approach 2: Upload Word or PDF inventory and link out from finding aid
  * This is the approach most amendable to large scale automation.
* Approach 3: Re-key legacy inventory
  * For short inventories, especially those only on paper or in poorly formatted Word documents, this is usually the easiest approach.
* Approach 4: Data cleanup and transformation
  * Large or well-formatted inventories require multiple tools.

## Approach 2: Upload Word or PDF inventory
[TO ADD]

## Approach 3: Re-key legacy inventory
1. Retype or copy-paste data into template for the [Excel import spreadsheet](https://github.com/smith-special-collections/a2c-tools) (for very short inventories, directly entering into ArchivesSpace may be even easier)
2. Import into ArchivesSpace
3. (Re)publish finding aid

## Approach 4: Data cleanup and transformation
1. Clean and parse data using OpenRefine
    * [Importing Data into OpenRefine](https://github.com/smith-special-collections/sc-documentation/wiki/Importing-Data-in-OpenRefine)
    * [Data Cleanup Scripts](https://github.com/smith-special-collections/sc-documentation/wiki/Data-Cleanup-in-OpenRefine)
    * [Cheat Sheet](https://github.com/smith-special-collections/sc-documentation/wiki/OpenRefine-Cheat-Sheet)
2. Download as Excel spreadsheet
3. Copy and add data as appropriate to template for the [Excel import spreadsheet](https://github.com/smith-special-collections/a2c-tools)
4. Import into ArchivesSpace
5. (Re)publish finding aid
