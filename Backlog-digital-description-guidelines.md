# DRAFT

## Overview

In general, the [Smith Special Collections Description Guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/) should be followed for all archival materials, regardless of format.  For some fields, however, the guidelines will differ for digital content.  For example, the Physical Characteristics & Technical note is optional for physical materials but required for digital.  The guidelines below refer specifically to describing born-digital content. 

## Levels of description

In the accession record, in most cases, the digital object will represent the whole digital accession, which is usually ingested and packaged together in an Archival Information Package (AIP) and assigned one unique identifier.  Then the digital object is linked from an archival object in the Resource record, if only minimal description is required. 

For example, an accession includes a flash drive containing 10 GB of files. The Digital Object will describe the entire contents of the flash drive with the title "Mary Mackey's digital files." The Description field in the Accession record may provide more detail as to the scope and contents of the materials. In the resource record, an archival object is created for the accession, and "Mary Mackey's digital files" is listed as a file within that accession, with the same Digital Object record linked as an Instance. See also [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media).

When processing a collection, more detailed description may be desired.  Oral histories also require detailed description for each interview.  See [description guidelines for oral histories](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories).

For new accessions, and processed collections, the container list should be added to the resource record before the digital content is added. Add the description of digital content where the physical media is described in the container list. 

If media is listed in multiple places within a series or accession, and they are all associated with the same Archival Information Package (AIP) you may create one archival object at the end of the series or accession, and associate it with the physical media by referring to the box locations in the Processing Information note. 

For unprocessed accessions, all media types within a single accession can be described in one in one archival object with multiple box locations and digital objects. For processed collections, more detailed arrangement and description may be appropriate.

If the physical media is not listed, or there is no container list for the accession, add a new archival object for each AIP and add both the physical media itms and the digital content to the appropriate series. See instructions for [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media). 

Examples

* [Old Lesbians Organizing for Change Records](https://archivesspace.smith.edu/resources/952#tree::archival_object_161102)
The contents from a flash drive are described at the resource and file level within the container list.  The title was changed from "Flash drive" to a more descriptive title of the contents: "Susan Wiseheart OLOC digital files." Since the flash drive is still in the collection, it is described in the Extent.

* [The Prison Birth Project Records](https://archivesspace.smith.edu/resources/988#tree::resource_988)
This collection includes several accessions: two accessions contain mixed physical and digital where the digital records are described at the file level. Some accessions are entirely digital and are described at the series level (note: some of this content was received electronically rather than on computer media).

## Data-entry instructions

For a new accessions, follow the [Metadata requirements for accession records](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-requirements-for-accession-records) with particular attention to the sections specific to digital content; and the guidelines for creating/updating a resource record](https://github.com/smith-special-collections/sc-documentation/wiki/Minimum-and-Enhanced-Resource-Records), making sure to include the following information that is specific to digital content.  

***

### ARCHIVAL OBJECT

Enter the following information at the archival object level:

### Title

Instructions: Devise a title that portrays the intellectual content and type of the materials being described. If the computer media is simply listed by format, the title should be changed to describe the contents, not the media. The original format is noted in the Extent container summary (see below). If there are multiple media items the title can describe the contents in aggregate. For a large amount of files, a broad title such as "digital files" or "computer backups" is fine.
Examples:
Examples:
*  "Mary Mackey's digital files" for an accession of over 6,000 files received on a flash drive
Examples:
*  "Dyke TV digital images" for files copied from 5 photo CDs in the Dyke TV records.

## Field: Extents

Instructions:  
* In most cases the total extent of the Archival Information Package (AIP) is recorded in the log file, but sometimes you may need to look it up as follows: 
  * In Windows Explorer: right click on Objects/Data folder -Properties to see size of folder and number of files.
  * In Mac Finder: - Rt-click on Objects/Data folder- Get Info
* Enter digital files as a separate extent from the physical computer media.  Change the existing physical extent to Portion: "Part"
* If the extent for the media has not yet been added, see instructions for [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media).  
* Do not include unrecovered media in the total number of media items; partially recovered items should be counted (see Processing Information note below).  
* Add a new extent for the digital content, as Portion: “Part”
* Enter the extent in gigabytes as described in the [Extents guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record).  
* Round to three decimal points when content is less than 1 GB.   If necessary, use an online calculator to convert to GB like [this one](https://goodcalculators.com/data-storage-conversion-calculator/)
* (optional) In the container summary provide the number of individual digital files.

Example:
  * Number: 15
  * Type: Gigabytes
  * Container summary: 5,439 digital files

## Field:  Physical Characteristics & Tech Requirements note

Instructions:  

* Enter a general statement about the existence of digital material.
* Staff are not expected to add Physical characteristics & Tech Requirements notes beyond the general notes shown here.  The Digital Preservation Archivist will add information regarding any special technical requirements.   

Examples:

* This content was received from the donor in digital form and is not currently available online. Please consult with Special Collections staff to request access.

* (if applicable):  Please note that Special Collections may not be able to provide access to some content due to lack of the required software to read the files.

## Field: Processing information note

Instructions:

* Add brief processing statement about the digital files being copied from computer media.
* Unrecovered media should be noted in Processing Info note. This information can be found in the log.  

Examples: 

* The contents of the flash drive has been copied to networked storage for preservation and access;  the original directory and file structure was retained and file lists were created. 

* (for media in multiple locations, listed in one Archival Object): The contents of floppy disks in box 5 and 6 have been copied to networked storage for preservation and access;  the original directory and file structure was retained and file lists were created. 

## Field:  Scope and content note

Instructions: 
* Generally, in the Smith College Special Collections we use Scope and Contents notes only at the resource- and series- level to describe meaningful aggregations of information. Exceptions include for significant amounts of digital content which may need to be described at the archival object level.
* For additional tips on writing a scope and content note, see general [Scope and content] guidelines (https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) 

Example: 

 The Prison Birth Project administrative files from Lisa Andrew's computer include leadership and collective meetings; organizational planning documents; program planning; anti-shackling legislation materials; correspondence; financial and fundraising records; print and web promotional materials; and files related to PBP's closing and legacy project. Images of PBP events include Doula training, Anti-Shackling training, the annual Mother's Day/Mama's Day, and Solidarity Supper.

## Field: Conditions governing access note

Instructions: 
* Add an access note at archival object level only if there are restrictions.
* Digital content should generally fall under the same access conditions as the physical materials in a collection, unless content needs to be examined further and possibly weeded or otherwise processed before access can be provided.  
* For more information see general guidelines for [Condition governing access note](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)

Example:  This digital content is closed until it can be processed.

## Field:  Other finding aids note

Instructions: Add a note referring to any additional file lists or logs that provide additional description of the contents.

For large amounts of media,  rather than uploading and linking to multiple file lists,  it may be more appropriate to just add a link to the log file, which lists the media by title/label, and add a note referring to the file lists.

Examples:
* See attached file list for a detailed list of contents.
* See the attached log file for a list of media copied. More detailed digital file lists are available upon request.

## Digital Object record

* Create the digital object record at the appropriate  archival object level-- series or file level -- preferably where the content and physical media (if any) is described in the container list. 
* Follow the [instructions](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records) for creating a Digital Object record. (note: the content has been accessioned, a digital object record may already have been created (check Accession record).
* Digital objects records for preservation files should not be published, since those files are not accessible online. 
* If there are access files available online, create a separate published DO record with a link.
* Add file lists and log files as separate digital objects linked to the same archival object (see [instructions](https://github.com/smith-special-collections/sc-documentation/wiki/Adding-digital-file-lists-and-log-files))

Examples:

* Preservation files
  * Title:  Dee Mosbacher personal files and photos
  * Identifier:  smith_ssc_740_15S-09_fd3
  * File URI:  \\{filepath for preservation server_}\mosbacher_740\smith_ssc_740_15S-09\smith_ssc_740_15S-09_fd3
  * Caption:  Preservation files
  * Leave Publish boxes unchecked

* File list
  * Title:  File list for Dee Mosbacher personal files and photos
  * Identifier:  smith_ssc_740_15S-09_fd3_filelist
  * File version:
  * URI:  [link to document in Google Drive]
  * XLink Actuate Attribute: select "onRequest" from dropdown list (for online access files only)
  * XLink Show Attribute: select "new" from dropdown list (for online access files only)
  * Caption:  “Link to file list” (or log file)
  * Check all “Publish” boxes

***

### RESOURCE RECORD

The following information should be entered at the top level of the resource record. 

## Field: Extents

Instructions:  
* At the Resource level, the total amount of all digital content for the collection should be entered as one part of the extent. This is calculated by adding all extents for the digital objects you’ve added, as well as any existing digital objects.
* If the extent for computer media has not yet been entered in the resource record, see instructions for [describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media).  
* Add a new extent for the digital content, as Portion: “Part”
* Enter the extent in gigabytes as described in the [Extents guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record).  
* Round to three decimal points when content is less than 1 GB.   If necessary, use an online calculator to convert to GB like [this one](https://goodcalculators.com/data-storage-conversion-calculator/)
* (optional) In the container summary provide the number of individual digital files.  Again, this will be the total number of digital files combined from all digital objects.

Example:
  * Number: 3.25
  * Type: Gigabytes
  * Container summary: 439 digital files 

## Field: Subjects

Instructions:  
* Add the genre term “Electronic records” at Resource level.  
* (optional) Add any additional subjects reflecting digital content, if different from paper files.

## Field:  Physical Characteristics & Tech Requirements note

Instructions:  

* Enter a general statement about the existence of digital material
* Staff are not expected to add Physical characteristics & Tech Requirements notes beyond the general notes shown here.  The Digital Preservation Archivist  will add information regarding any special technical requirements.   

Example:

* This collection contains materials received from the donor in digital form that are not currently available online. Please consult with Special Collections staff to request access to this digital content.

## Field: Processing information note

Instructions:

* Add a brief processing statement about the digital files being copied from computer media.
* Unrecovered media should also be noted in Processing Info note. This information can be found in log file. 
Examples: 

* The contents of all computer media in this collection has been copied to networked storage for preservation and access; the original directory and file structure was retained and file lists were created.
* (if applicable): Some floppy disks were unable to be copied. 

## Field:  Scope and content note

Instructions: 
* Update the Scope and content at the Resource level if necessary, to reflect subject matter of digital materials if different from materials already described, or to call attention to significant digital content.  For small amounts of digital content this is not necessary.   More detail can be added at the series or archival object level.
* For additional tips on writing a scope and content note, see general [Scope and content] guidelines (https://github.com/smith-special-collections/sc-documentation/wiki/Scope-and-Content-notes) 

Example  (description added to an existing S&C note): 

* There are also a large number of digital photos and video of Prison Birth Project events. Photos and videos include Doula training, Anti-Shackling training, the annual Mother's Day/Mama's Day, and Solidarity Supper.

## Field: Conditions governing access note

Instructions: 
* Update the access note at the Resource only if access is different for the digital content.   
* Digital content should generally fall under the same access conditions as the physical materials in a collection, unless content needs to be examined further and possibly weeded or otherwise processed before access can be provided.  
* For more information see general guidelines for [Condition governing access note](https://github.com/smith-special-collections/sc-documentation/wiki/Conditions-Governing-Access)

Example:  Digital content is closed until it can be processed.


***

# Additional resources

* [ArchivesSpace User Manual](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/909934631/ArchivesSpace+User+Manual)

* [UC "Guidelines for Born-Digital Archival Description"](https://github.com/uc-borndigital-ckg/uc-guidelines)  (good resource for more examples of born-digital description)

## CONTENTS

 * [Project overview](https://github.com/smith-special-collections/sc-documentation/wiki/Born-Digital-Description-Project-Overview)
 * [Locations of digital assets and metadata](https://github.com/smith-special-collections/sc-documentation/wiki/locations-of-digital-assets-and-metadata)
 * [Workflow](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-born-digital-description)
 * [Description guidelines](link to be added)
 * [Adding digital file lists and log files](https://github.com/smith-special-collections/sc-documentation/wiki/Adding-digital-file-lists-and-log-files)











