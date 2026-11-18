## Overview
All resource records must have a Conditions Governing Access note at the collection level. In addition, restricted material should have Conditions Governing Access notes and[ machine-actionable restrictions](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access#machine-actionable-restrictions) (restriction end dates or Local Access Restriction Types) at the most appropriate level of description (the highest level of description where the restriction is applicable to ALL material below).

See also [DACS 4.1](https://saa-ts-dacs.github.io/dacs/06_part_I/05_chapter_04/01_conditions_governing_access.html)

### Examples of appropriate levels of description:
Example 1: A collection is entirely restricted
* Collection Level: Conditions Governing Access note (including machine-actionable restrictions)
* Parent archival object level (series, etc.): No note
* Child archival object level (file, etc.): No note

Example 2: All of the children of a parent archival object are restricted
* Collection Level: Conditions Governing Access note that includes a general statement of all the restrictions in the collection
* Parent archival object level (series, etc.): Conditions Governing Access note (including machine-actionable restrictions)
* Child archival object level (file, etc.): No note

Example 3: Some child archival objects are restricted
* Collection Level: Conditions Governing Access note that includes a general statement of all the restrictions in the collection
* Parent archival object level (series, etc.): No note
* Child archival object level (file, etc.): Conditions Governing Access note (including machine-actionable restrictions)

We should always include and be transparent about
* the cause of a restriction (e.g. donor agreement, FERPA, fragility, presence of PII)
* when a restriction will or did end (if known)
* how to contact special collections if the lifting of a restriction is something we can control, such as a need for screening or stabilization

### Exceptions
Restrictions on material due to technical requirements (playback equipment, etc.) should be documented in the [Physical characteristics and technical requirements note](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements).

Copyright and other reproduction restrictions should be documented in the [Conditions Governing Use note](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Use).

## Language
### No restrictions on access to the collection and never have been (collection level only)
> This collection is open for research.
### Former restrictions on access to the collection/parts of the collection that have now been lifted
Be clear about when those restrictions ended
#### Collection Level Examples
> This collection is open for research. The diaries were formerly closed at the direction of the donor until 2019.
#### Archival Object Level Example
> These diaries were formerly closed at the direction of the donor until 2019.
### Open but there are access restrictions, use the following text and structure for the note:
#### Collection Level Language
> This collection is open for research with the following restrictions on access: [list the restrictions, see below for examples]. These restrictions are noted at lower levels of description where appropriate.

For the collection level note, add one or more of the following possible restrictions, each as a new paragraph, as applicable:
#### If the deed of gift specifies an access agreement:
##### Collection Level Example
> At the direction of the donor, researchers must sign an access agreement form agreeing to not identify any living persons without their permission prior to accessing material in Series II. Programs. Please consult with special collections staff at `<extref href="mailto:specialcollections@smith.edu">specialcollections@smith.edu</extref>` to begin this process.
##### Archival Object Level Language
> At the direction of the donor, this material is available for research use with the condition that researchers must sign an access agreement prior to use. Please consult with special collections staff at `<extref href="mailto:specialcollections@smith.edu">specialcollections@smith.edu</extref>` to begin this process.
#### General College Archives Restrictions
##### Collection Level Language
The following are the general restrictions for the College Archives ([details here](https://docs.google.com/document/d/1qgHlZmrzVRnPlE0cefjnU_McekZclDrDAwTpbrSLQPw/edit?usp=sharing)). Include one or more of these bullet points as applicable to a particular collection:
* "Office Files," files of records created for the use of the administrative unit that created them, are closed to research for a period of 10 years following their creation.
* Faculty tenure and promotion files, as well as inactive faculty files are closed permanently.
* Board of Trustees' records are closed permanently.
* Records of faculty meetings and of the Faculty Council are closed to all except current Smith College Faculty for a period of 75 years following their creation.
* Academic department meeting records are closed for a period of 25 years following their creation.
* Student academic records, student disciplinary records, and all records containing FERPA-covered student information are closed during the lifetime of the student.  All student records created prior to 1938 or about the Class of 1941 or earlier are open.
* Campus School student academic records, student disciplinary records, and all records containing FERPA-covered student information are closed to all but Campus School administrative staff during the lifetime of the student. Students are assumed deceased 100 years after creation of record.
* Personnel records are closed permanently.
* Records of individual financial donations to Smith College are closed permanently if made anonymously. Otherwise closed for 75 years. 
##### Archival Object Level Examples
> These academic department meeting minutes are closed for a period of 25 years following their creation.

> These student records are closed during the lifetime of the student.  All student records created prior to 1938 or about the Class of 1941 or earlier are open.
### Moldy materials
#### Collection Level Example
> Boxes 5-6 contain moldy materials. These boxes are closed to research until the materials can be cleaned or digitized.
#### Archival Object Level Example
> Due to mold, this material is closed to research until digitized or cleaned.
### Oral histories
If some oral histories are closed:
#### Collection Level Language
> Some of the oral histories in this collection have restrictions on access. Please see the notes attached to an individual interview for information about restrictions that apply to it.
#### Archival Object Level Language
see [Interview Level Oral History Access and Use Notes](https://github.com/smith-special-collections/sc-documentation/wiki/Interview-Level-Oral-History-Access-and-Use-Notes)
### Screen on Demand
If it is not feasible to identify what portion of a particular group of materials (collection, series, box, etc.), make the note for the appropriate level of description specify that the material is “screen on demand.”
#### Archival Object Level Example
> This box must be screened by an archivist for student records before being used by researchers. Please contact special collections staff at `<extref href="mailto:specialcollections@smith.edu">specialcollections@smith.edu</extref>` a minimum of two weeks in advance of your visit for access.

## Machine Actionable Restrictions
These restrictions allow staff to more easily see when containers are restricted, and allow for those restrictions to lift automatically when a date expires without intervention from a human.

All restricted material should have a machine-actionable restriction at the highest level of description applicable to ALL material below. If a series of diaries in a collection is closed until a specific date, the machine-actionable restriction should be at the series level only. This will mark all containers within that series as “restricted”. If only a few diaries are restricted, the machine-actionable restriction should be on the restricted diaries only, NOT at the broader series level.

* If the restriction has a known end date, put that date in the **Restriction End** field
   * _A note about dates: If a restriction is something like "10 years from the date of creation" and you do **not** know the exact date of creation, the end date is December 31 of that year plus 10. Thus something created in 2015 would have a restriction end date of 2025-12-31._
* If the restriction does not have a known end date, select the appropriate **Local Access Restriction Type**
   * 1 for restrictions that come from the donor, college policy, or due to law (e.g. FERPA)
   * 2 for restrictions that come from SCSC, such as a steward decision or material closed pending closer review
   * 3 for fragile material that needs stabilization before use
* If/when restricted material without a known end date is opened, this restriction should be removed.

