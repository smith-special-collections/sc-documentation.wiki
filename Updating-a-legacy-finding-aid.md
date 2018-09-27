The first time an EAD finding aid is exported from ArchivesSpace since its import, a number of things will need to be updated and changed at the collection-level to ensure that it will publish correctly on Asteria, and also so that it uses current boilerplate language.

A non-exhaustive list of the collection level fields that are likely to require updating and other things to check include:
* Basic Information
  * Any text in the Repository Processing Note probably belongs in a different place
* [Dates of creation](https://github.com/smith-special-collections/sc-documentation/wiki/Dates-sub-records)
* [Extents](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record)
* Finding Aid Data
  * [Finding aid title and subtitle](https://github.com/smith-special-collections/sc-documentation/wiki/Finding-Aid-Title)
* [Revision statement](https://github.com/smith-special-collections/sc-documentation/wiki/Revision-Statement)
* [Agent Links](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-link-sub-records)
  * Make sure at least one creator and (if known) one source is present
  * Make sure all agents are published or they won't export
* Notes
  * [Abstract](https://github.com/smith-special-collections/sc-documentation/wiki/Abstract)
  * Accurals
    * If an Accruals note has been migrated from In-Magic, check that each of the accessions listed has now been linked to the Resource as a Related Accession, then delete the note.
    * Many collections have accruals notes stating that periodic additions are expected; do a gut-check to see if this is true, and delete the note if it is no longer true (for example, the donor/creator is now deceased, or the collection was first donated over a decade ago and no additions have been received)
  * [Biographical/Historical note](https://github.com/smith-special-collections/sc-documentation/wiki/Biographical-or-historical-notes)
  * [Conditions Governing Access](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)
  * [Conditions Governing Use](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use)
  * Information in General notes probably belongs in a different place
  * Language of Materials note can be deleted, and replaced with the "Language" dropdown in the Basic Information area if the materials are in a single language.
  * Immediate Source of Acquisition note updated to reflect recent accessions
  * Add an [Other Finding Aids](https://github.com/smith-special-collections/sc-documentation/wiki/Other-Finding-Aids) note if there is an older container list that is not yet added to ArchivesSpace
  * [Preferred Citation](https://github.com/smith-special-collections/sc-documentation/wiki/Preferred-citation)
  * [Scope and Contents](https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) should be updated to reflect new materials, but an existing note does not need to be entirely rewritten to meet current standards during accession
* Collection Management
  * If it is no longer relevant, or does not contain significant information, delete. If it does contain significant information about processing or needs, move this information to a Repository Processing Note or an [Assessment Record](https://github.com/smith-special-collections/sc-documentation/wiki/Assessment-records) before deleting.
* Create an [Assessment Record](https://github.com/smith-special-collections/sc-documentation/wiki/Assessment-records) noting the current state of the finding aid completeness.