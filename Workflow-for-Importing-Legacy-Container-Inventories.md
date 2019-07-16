# Workflow for Importing Legacy Container Inventories (specifics are somewhat dated)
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

## Approach 3: Re-key Legacy Inventory
1. Retype or copy-paste data into template for the [Excel import spreadsheet](https://github.com/smith-special-collections/a2c-tools) (for very short inventories, directly entering into ArchivesSpace may be even easier)
2. Test import on ArchivesSpace test site
3. Import into ArchivesSpace production site
3. (Re)publish finding aid

## Approach 4: Data Cleanup and Transformation
1. Scan paper inventory (if no electronic version exists) and use Adobe Acrobat Pro to run OCR
2. Clean and parse data using OpenRefine (see [cheat sheet](https://github.com/smith-special-collections/sc-documentation/wiki/OpenRefine-Cheat-Sheet))
3. Download as Excel spreadsheet
4. Copy and add data as appropriate to template for the [Excel import spreadsheet](https://github.com/smith-special-collections/a2c-tools)
5. Test import on ArchivesSpace test site
6. Import into ArchivesSpace production site
7. (Re)publish finding aid

# Future Work
* Automate initial OpenRefine steps for standard types of inventories
* Complete import of MRBC finding aid used as test for OpenRefine
* Investigate reconciliation services in OpenRefine
* Investigate feasibility of large scale use of approaches 2 and 4.
