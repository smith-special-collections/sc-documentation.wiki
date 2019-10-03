## Overview

In general, the [Smith Special Collections ArchivesSpace Manual](https://github.com/smith-special-collections/sc-documentation/wiki/SCSC-ArchivesSpace-manual) pertains to all archival materials, regardless of format, therefore links to those guidelines are provided below rather than repeating them here.  For some fields, however, the guidelines do differ for digital content and those differences are noted where appropriate. For example, the Physical Characteristics & Technical note is optional for physical materials but required for digital.

## Levels of description

In the accession record, in most cases, the digital object will represent the whole digital accession, which is usually ingested and packaged together in an Archival Information Package (AIP) and assigned one unique identifier.  Then the same digital object can be linked to from an archival object in the Resource record, if only minimal description is required. 

For example, an accession includes a flash drive containing 10 GB of files. The Digital Object will describe the entire contents of the flash drive with the title "Mary Mackey's digital files." The Description field in the Accession record may provide more detail as to the scope and contents of the materials. In the resource record, an archival object is created for the accession, and "Mary Mackey's digital files" is listed as a file within that accession, with the same Digital Object record linked as an Instance. See also [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media).

When processing a collection, more detailed description may be desired.  Oral histories also require detailed description for each interview.  See [description guidelines for oral histories](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories).

The container list should be added to the resource record before the digital content is added. Add the description of digital content where the physical media is described in the container list. If media is listed in multiple places within a series or accession, and they are all associated with the same Archival Information Package (AIP) you may create one digital object(s) at the end of the series or accession, and associate it with the physical media by referring to the box locations in the Processing Information note.  If the physical media is not listed, add both the media and the digital content to the end of the appropriate series or accession. 

Examples

* [Old Lesbians Organizing for Change Records](https://archivesspace.smith.edu/resources/952#tree::archival_object_161102)
The contents from a flash drive are described at the resource and file level within the container list.  The title was changed from "Flash drive" to a more descriptive title of the contents: "Susan Wiseheart OLOC digital files." Since the flash drive is still in the collection, it is described in the Extent.

* [The Prison Birth Project Records](https://archivesspace.smith.edu/resources/988#tree::resource_988)
This collection includes several accessions: two accessions contain mixed physical and digital where the digital records are described at the file level. Some accessions are entirely digital and are described at the series level (note: some of this content was received electronically rather than on computer media).

## Data-entry instructions

Follow the instructions for creating a [Minimum resource record](https://github.com/smith-special-collections/sc-documentation/wiki/Minimum-and-Enhanced-Resource-Records), making sure to include the following information that is specific to digital content: 

***

## Field:  Title

Instructions:  Devise a title that portrays the intellectual content and type of the materials being described. If the computer media is simply listed by format, the title should be changed to describe the contents, not the media.  The original format is noted in the Extent container summary (see below). If there are multiple media items the title can describe the contents in aggregate.

Examples:
*  an accession in the Mary Mackey papers lists “1 flash drive” in box 1.  The title for this object should be changed to:  "Mary Mackey's digital files." 
*  5 CDs containing digital images in the [Dyke TV Records](https://archivesspace.smith.edu/resources/894#tree::archival_object_167349) are described together as a group. 

## Field: [Extents](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record)

Instructions:  
* In some cases the total extent of the Archival Information Package (AIP) is recorded in the spreadsheet data, but in most cases it will have to be obtained as follows: 
  * In Windows Explorer: right click on Objects/Data folder -Properties to see size of folder and number of files.
  * In Mac Finder: - Rt-click on Objects/Data folder- Get Info
* Enter digital files as a separate extent from the physical computer media.  Change the existing physical extent to Portion: "Part"
* If the extent for the media has not yet been added, see instructions for [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media).  
* Do not include unrecovered media in the total number of media items; partially recovered items should be counted (see Processing Information note below).  
* Add a new extent for the digital content, as Portion: “Part”
* Enter the extent in gigabytes as described in the [Extents guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record).  
* Round to three decimal points when content is less than 1 GB.   If necessary, use an online calculator to convert to GB like [this one](https://goodcalculators.com/data-storage-conversion-calculator/)
* At the Resource level, the total amount of all digital content for the collection should be entered as one part of the extent. 
* In the container summary provide the number of individual digital files or disc images (See [Interpreting the Archival Information Package](https://github.com/smith-special-collections/sc-documentation/wiki/Born-digital-description-project#interpreting-the-archival-information-package-aip) for more about disc images).  

Example 1:
  * Number: 15
  * Type: Gigabytes
  * Container summary: 5,439 digital files copied from 1 flash drive

Example 2:
* Number: 44.5
* Type: Gigabytes
* Container summary: 49 disc images made from 49 floppy disks

## Field:  [Subjects](https://github.com/smith-special-collections/sc-documentation/wiki/Subject-records)

Instructions:  
* Add the genre term “Electronic records” at Resource level.  
* (optional) Add any additional subjects reflecting digital content, if different from paper files.

## NOTES

### Field:  [Physical Characteristics & Tech Requirements](https://github.com/smith-special-collections/sc-documentation/wiki/Physical-characteristics-and-technical-requirements)

Instructions:  

* Enter a general statement about existence of digital material at both the Resource and archival object level.
* Staff are not expected to add Physical characteristics & Tech Requirements notes beyond the general notes shown here.  The Digital Preservation Archivist  will add information regarding any special technical requirements.   

Examples:

* (at resource):  This collection contains materials received from the donor in digital form that are not currently available online. Please consult with Special Collections staff to request access to this digital content.

* (at the archival object level): This content was received from the donor in digital form and is not currently available online. Please consult with Special Collections staff to request access.

* (if applicable, at archival object level):  Please note that Special Collections may not be able to provide access to some content due to lack of the required software to read the files.

### Field: [Processing information](https://github.com/smith-special-collections/sc-documentation/wiki/Processing-Note)

Instructions:

* Add brief processing statement at the Resource and archival object levels about the digital files being copied from computer media.
* Unrecovered media should be noted in Processing Info note. This information can be found in log file, or master spreadsheet.  

Examples: 

* (at Resource level):  The contents of all computer media in this collection has been copied to networked storage for preservation and access; the original directory and file structure was retained and file lists were created.
* (at Resource level, and archival object level, if applicable): Some floppy disks were unable to be copied (see attached log file for more information).

* (at archival object level): The contents of the flash drive has been copied to networked storage for preservation and access;  the original directory and file structure was retained and file lists were created. 

* (for media in multiple locations, add one DO): The contents of floppy disks in box 5 and 6 have been copied to networked storage for preservation and access;  the original directory and file structure was retained and file lists were created. 

### Field:  [Scope and content](https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) 

Instructions: 
* Generally, in the Smith College Special Collections we use Scope and Contents notes at the collection- and series- level to describe meaningful aggregations of information. Exceptions include for digital content where a large amount of digital content may need to be described in more detail at the archival object level.
* Update the description if necessary, to reflect subject matter of digital materials. 

Example: 

 The Prison Birth Project administrative files from Lisa Andrew's computer include leadership and collective meetings; organizational planning documents; program planning; anti-shackling legislation materials; correspondence; financial and fundraising records; print and web promotional materials; and files related to PBP's closing and legacy project. Images of PBP events include Doula training, Anti-Shackling training, the annual Mother's Day/Mama's Day, and Solidarity Supper.

### Field:  [Conditions governing access](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)

Instructions: 
* Update at the the Resource only if access is different for digital content.   Digital content should generally fall under the same access conditions as the physical materials in a collection, but some content may need to be examined further and possibly weeded or otherwise processed before access can be provided  (see [When collections should be flagged](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-born-digital-description#when-collections-should-be-flagged)).
* Add note at archival object level as well.

Example:  Digital content is closed until it can be processed.

### Field:  [Other finding aids](https://github.com/smith-special-collections/sc-documentation/wiki/Other-Finding-Aids)

Instructions: Add a note referring to any additional file lists or logs that provide additional description of the contents.

For large amounts of media,  rather than uploading and linking to multiple file lists,  it may be more appropriate to just add a link to the log file, which lists the media by title/label, and add a note referring to the file lists.

Examples:
* See attached file list for a detailed list of contents.
* See the attached log file for a list of media copied. More detailed digital file lists are available upon request.

## [Digital Object record](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records)

* Add the digital object record to the archival object level--the file or item where the content and physical media (if any) is described in the container list.  If the physical media is not listed, add it first under the appropriate accession and box(es) in the container list (see [instructions for describing physical media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media)) 
* Follow the [instructions](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records) for creating a Digital Object record. Or, if the content has been accessioned recently, a digital object record may already have been created (check Accession record).
* Digital objects records for preservation files should not be published, since those files are not accessible online. 
* If there are access files available online, create a separate published DO record with a link.
* Add file lists and log files as separate digital objects linked to the same archival object (see [instructions](https://github.com/smith-special-collections/sc-documentation/wiki/Adding-digital-file-lists-and-log-files))

Examples:

* Preservation files
  * Title:  Dee Mosbacher personal files and photos
  * Identifier:  smith_ssc_740_15S-09_fd3
  * File URI:  \\{_filepath for preservation server_}\mosbacher_740\smith_ssc_740_15S-09\smith_ssc_740_15S-09_fd3
  * Caption:  Preservation files
  * Leave Publish boxes unchecked

* File list
  * Title:  File list for Dee Mosbacher personal files and photos
  * Identifier:  smith_ssc_740_15S-09_fd3_filelist
  * File version:
  * URI:  [link to document in Team Drive]
  * XLink Actuate Attribute: select "onRequest" from dropdown list (for online access files only)
  * XLink Show Attribute: select "new" from dropdown list (for online access files only)
  * Caption:  “Link to file list” (or log file)
  * Check all “Publish” boxes

***

# Additional resources

For more examples of born-digital description, see:

* [UC "Guidelines for Born-Digital Archival Description"](https://github.com/uc-borndigital-ckg/uc-guidelines)






