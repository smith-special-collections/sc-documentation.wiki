IN PROGRESS, DO NOT USE!

Dan's comments:
* Since the "Existing Description" portion of the assessment record is part of the "Basic Information" section it is not configurable (at least not through the staff interface), unlike the "Assessment Information" section.
* For the purposes of describing the finding aid status as part of updating a legacy finding aid, the only fields we'd be concerned with are from the beginning through "Survey Begin Date."  Drawing up instructions for this would be a fairly simple process.
* Bringing in information from the Collection Management section of the resource record is a thornier issue, but it looks like could be amendable to import from InMagic using a CSV template (https://github.com/hudmol/archivesspace/tree/assessment-module/backend/app/exporters/examples/assessment). Haven't looked at InMagic to see how fields would map, but the XML dumps indicate that this data was structured before being imported into the ArchivesSpace "Processing Plan" field. It may be best to leave the data where it currently is for now and consider this as a separate backlog item.

----------------------------

Assessment records can be used to document the quantitative and qualitative condition of surveyed material, its readiness for reformatting, housing, physical arrangement, intellectual access, and research value.

Steps for creating an assessment record to document finding aid status:
* Click "More" on the resource record toolbar and select "Create Assessment"

...

* Enter username in "Surveyed By" field

