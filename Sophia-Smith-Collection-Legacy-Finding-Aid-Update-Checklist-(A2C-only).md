## Checklist for updating legacy Sophia Smith Collection finding aids for A2C project
This checklist is intended to cover all the necessary tasks to update a Sophia Smith Collection legacy finding aid as part of the Access to Collections (A2C) project.  Some finding aids may have other issues, particularly with container lists.

Due to confidential information being included in some unpublished SSC notes, **DO NOT** use the "Publish All" function.  Instead, make sure the "Publish?" box(es) are checked for public notes and archival objects.

* Basic Information
  * Make sure Level of Description is "Collection"
  * Make sure the "Publish?" box is checked
  * Make sure the "Restrictions Apply?" box is checked if there are special restrictions on the collection
* Finding Aid Data
  * Generate [Asteria number](https://github.com/smith-special-collections/sc-documentation/wiki/Asteria-numbers) if no EAD ID yet assigned
  * Finding Aid Title should be "Finding aid to [name of the resource]" or Finding aid to the [name of the resource]."  Do not include the date span.
  * Finding Aid Subtitle should be blank
  * Finding Aid Status should be "Legacy Finding Aid (updated)"
* Create a [revision statement](https://github.com/smith-special-collections/sc-documentation/wiki/Revision-Statement)
* Make sure there is an agent record [linked](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-link-sub-records) with the role of creator.
* Notes
  * Add [Abstract](https://github.com/smith-special-collections/sc-documentation/wiki/Abstract) if none exists
  * Accruals
    * If an Accruals note has been migrated from In-Magic, check whether each of the accessions listed has been linked to the Resource as a Related Accession.  Move information about any non-linked accessions to the [Immediate Source of Acquisition note](https://github.com/smith-special-collections/sc-documentation/wiki/Immediate-Source-of-Aquisition), then delete the Accruals note.
    * Many collections have accruals notes stating that periodic additions are expected; do a gut-check to see if this is true, and delete the note if it is no longer true (for example, the donor/creator is now deceased, or the collection was first donated over a decade ago and no additions have been received)
  * Update/add [Conditions Governing Access note](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access).
    * Use the following text for collections without restrictions:
    > This collection is open for use without restriction beyond the standard terms and conditions of Smith College Special Collections.
    * Text relating to technical access restrictions on audiovisual or digital materials should be moved to the [Physical Characteristics and Technical Requirements note](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements) and have text updated to current boilerplate.
  * Update/add [Conditions Governing Use note](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use).
  * If there is no [Immediate Source of Acquisition note](https://github.com/smith-special-collections/sc-documentation/wiki/Immediate-Source-of-Aquisition), create one with the text "Source unknown."
  * Delete Language of Materials note if it only lists English
  * Update/add Preferred Citation note using the following format:
    > [name of the resource], Sophia Smith Collection, [MS number], Smith College Special Collections, Northampton, Massachusetts.
* If there is a container inventory, run the date calculator and delete the old date sub-record.  If a date sub-record with bulk dates exists, move it to after the new date sub-record.
* [Publish](https://github.com/smith-special-collections/sc-documentation/wiki/Publishing-a-Finding-Aid) the finding aid
* Send for review
* After approval, move Trello card to "Done" column.