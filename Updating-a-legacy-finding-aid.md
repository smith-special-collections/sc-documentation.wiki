The first time an EAD finding aid is exported from ArchivesSpace since its import, a number of things will need to be updated and changed at the collection-level to ensure that it will publish correctly on Asteria, so that it uses current boilerplate language, and so that it meets requirements for a [minimum resource record](https://github.com/smith-special-collections/sc-documentation/wiki/Minimum-and-Enhanced-Resource-Records).

A non-exhaustive list of the collection level fields that are likely to require updating and other things to check include:
* Basic Information
  * Check accuracy and formatting of the [identifier](https://github.com/smith-special-collections/sc-documentation/wiki/Resource-Records#basic-information-sub-record) (all College Archives identifiers need to be changed)
  * Level of description should almost always be "Collection"
  * Make sure the "Publish?" box is checked
  * Make sure the "Restrictions Apply?" box is checked if there are special restrictions on the collection
  * Any text in the Repository Processing Note probably belongs in a different place
* [Dates of creation](https://github.com/smith-special-collections/sc-documentation/wiki/Dates-sub-records)
* [Extents](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record)
* Finding Aid Data
  * [Finding aid title and subtitle](https://github.com/smith-special-collections/sc-documentation/wiki/Finding-Aid-Title)
* [Revision statement](https://github.com/smith-special-collections/sc-documentation/wiki/Revision-Statement)
* [Agent Links](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-link-sub-records)
  * Make sure at least one creator and (if known) one source is present
* Notes
  * [Abstract](https://github.com/smith-special-collections/sc-documentation/wiki/Abstract)
  * Accruals
    * If an Accruals note has been migrated from In-Magic, check whether each of the accessions listed has been linked to the Resource as a Related Accession.  Move information about any non-linked accessions to the [Immediate Source of Acquisition note](https://github.com/smith-special-collections/sc-documentation/wiki/Immediate-Source-of-Aquisition), then delete the Accruals note.
    * Many collections have accruals notes stating that periodic additions are expected; do a gut-check to see if this is true, and delete the note if it is no longer true (for example, the donor/creator is now deceased, or the collection was first donated over a decade ago and no additions have been received)
  * [Biographical/Historical note](https://github.com/smith-special-collections/sc-documentation/wiki/Biographical-or-historical-notes)
  * [Conditions Governing Access](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)
    * Text relating to technical access restrictions on audiovisual or digital materials should be moved to the [Physical Characteristics and Technical Requirements note](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements).
  * [Conditions Governing Use](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use)
  * Information in General notes probably belongs in a different place
  * [Immediate Source of Acquisition note](https://github.com/smith-special-collections/sc-documentation/wiki/Immediate-Source-of-Aquisition) updated to reflect recent accessions
  * Language of Materials note can be deleted, and replaced with the "Language" dropdown in the Basic Information area if the materials are in a single language.
  * Add an [Other Finding Aids](https://github.com/smith-special-collections/sc-documentation/wiki/Other-Finding-Aids) note if there is an older container list that is not yet added to ArchivesSpace
  * [Preferred Citation](https://github.com/smith-special-collections/sc-documentation/wiki/Preferred-citation)
  * [Scope and Contents](https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) should be updated to reflect new materials, but an existing note does not need to be entirely rewritten to meet current standards
* [Classifications](https://github.com/smith-special-collections/sc-documentation/wiki/Classification-Records) (College Archives only)
  * Make sure at least one classification is linked
* Some collections imported with double-listed series, one set with the inventory and one set with the series level notes.  If this is the case, consolidate all the data into one set and delete the other.
* Some collections also imported with series titles listed twice (see image below). Correct this by deleting the second title.
![Series-level title showing double import of text](https://raw.githubusercontent.com/smith-special-collections/sc-documentation/master/finding-aid-publication-images/Screen%20Shot%202018-11-06%20at%202.35.14%20PM.png)
* After the finding aid is [published](https://github.com/smith-special-collections/sc-documentation/wiki/Publishing-a-Finding-Aid), change the Finding Aid Status to "Legacy Finding Aid (updated)."