# Project to Add Information from Oral History Audit to ArchivesSpace (DRAFT)

[Audit spreadsheet](https://docs.google.com/spreadsheets/d/1xhaASZ7xRWyyoOG91ZMYZQrFSgrz0HkSAnA3C-Wu2PQ/)

## Prep Work
* Identify scope of project
  * Should all data be migrated and the spreadsheet decommissioned?  If not, what belongs where?
  * How should information without defined [rules in the documentation wiki](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories) be handled?
* Match each tab of spreadsheet to appropriate ArchivesSpace resource record (note that not all tabs belong to a single resource)
* Check whether each oral history is already listed as individual archival objects in the resource record
  * If so, it will be necessary to determine whether it is faster to:
    * Update archival objects manually
    * Batch update archival objects using API
    * Delete archival objects and re-import