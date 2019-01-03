# Page table of contents

[Introduction](#Introduction)

[Levels of description](#Levels-of-description)

[Current description locations](#Current-description-locations)

[Description guidelines](#Description-guidelines)

[Recommended workflow](#Recommended-workflow)

[APPENDICES](#APPENDICES)

 * [I. Adding file lists and log files](##Adding-file-lists-and-log-files)

 * [II. When content should be flagged](##When-content-should-be-flagged)

 * [III. Interpreting the Archival Information Package (AIP)](##Interpreting-the-Archival-Information-Package)

 * [IV. Additional resources](##Additional-resources)

***
# Introduction

These description guidelines focus primarily on digital content recovered from physical computer media, primarily content addressed in the [Computer Media Preservation Project](https://drive.google.com/open?id=1KuBronnsfBL9_nyCVTe4AmGdHDShMCYp7yIdkQi5uGk) (2016-18), in which a large backlog of computer media in Special Collections (hard drives, flash drives, floppy disks, data CDs, etc.) was surveyed, prioritized, and the contents copied to the preservation storage server ( Note: audio compact discs and video dvds were not within the scope of  the computer media preservation project, only data storage discs were copied).  A  small portion of born-digital content was received electronically so there is no physical media associated with it.

While physical computer media is usually listed in container lists, the description of the contents needs to be added or enhanced, and availability of digital files made known to users, for discoverability and access.  

All of this content is currently described outside of ArchivesSpace and the finding aids.  Metadata can be found in the SSC and CA AV/Media (Inmagic) databases, as well as in the documentation that is stored with files in the Archival Information Package (AIP) on the server.  

## Scope
These guidelines address describing born-digital records, with the following exceptions:  they do not cover accessioning new digital content; or describing physical computer media,  archived websites, or oral histories, all of which have separate  guidelines. 

# Levels of description

The initial goal of this backlog description project, as with the the Access to Collections project, is to provide baseline description for all born-digital content in Special Collections.  Due to the large number of records to be updated, and amount of digital content, for the most part it will be described at the aggregate level as outlined in the guidelines for [Digital object records](https://github.com/smith-special-collections/sc-documentation/wiki/Digital-object-records#general-description-guidelines).  

It is assumed that accession container lists will have been added to the resource records before born-digital content is added. As a rule of thumb, the description of digital content should be added wherever the physical media is described in the container list.  If the physical media is not listed, add the digital content at the file level within the appropriate accession and box location, and describe the media as part of the extent. 

A small portion of born-digital content does not have physical media associated with it because it was received electronically.  If this content represents an entire accession, and there is no existing description in the resource record, then it should be added as a new series (see example 2 below).  If the digital content is part of a larger physical accession, it should be added at the file level within the series for that accession.

In a future phase of the Access to Collections project, some collections will receive more enhanced description and at that point the description of digital content may be integrated into the intellectual arrangement (regardless of the location of the physical media).  

### Example 1: 
[Old Lesbians Organizing for Change Records](https://archivesspace.smith.edu/resources/952#tree::archival_object_161102)
The contents from a flash drive are described at the resource and file level within the container list.  The title was changed from "Flash drive" to a more descriptive title of the contents: "Susan Wiseheart OLOC digital files." Since the flash drive is still in the collection, it is described in the Extent.

### Example 2: 

[The Prison Birth Project Records](https://archivesspace.smith.edu/resources/988#tree::resource_988)
This collection includes several accessions that are entirely digital and received electronically (via Google Drive). They are described at the series level. Also listed are two accessions of mixed physical and digital where the digital records are described at the file level.

# Current description locations

## 1) Master Spreadsheet
* For this project, data from the SSC and CA AV Inmagic databases and the MRBC AV/Media Survey spreadsheet has been exported to a Google “Master spreadsheet” for this project.  Each row in the Master spreadsheet represents a separate database record. 
* These databases are based on general AV/Media surveys and therefore descriptive metadata is minimal. Most records describe content at the aggregate level. 
* There are separate records for each media type and each accession. Depending on the collection, one record may refer to 1 or more media items of the same format in one or more boxes.
* For example, there are 4 records/rows for the Joann Aalfs papers in two different accessions:

| Collection | Accession | Original format | Box | No. of items |
| ----------- | --------- | ------------- | ------ | --- |
| Aalfs, Joann | 16S-79 | Compact disc | Box 12 | 8 |
| Aalfs, Joann | 16S-79 | Floppy disk, 3.5" | Boxes 12 & 14 | 83 |
| Aalfs, Joann | 16S-79 | Zip disk | Box 12 | 8 |
| Aalfs, Joann | 16S-79 | Compact disc | Box 1 | 2 |

## 2) Digital file lists 
Electronically produced file lists are created when the contents is copied from the media, and are saved as a spreadsheet or csv file.  They typically include directory/folder/filenames, creation and last modified  dates, and (sometimes) file formats.  File lists are stored with the digital files on the storage server in the Archival Information Package under the “Metadata” subfolder  (see [Appendix III. Interpreting the AIP](##Interpreting-the-Archival-Information-Package)).  

## 3) Collection finding aid and accession box lists

Finding aids and accession lists for the collection rovide context and description, such as folder title, especially when media was interfiled with paper files.  It may sometimes be helpful to look in the actual box at the surrounding materials.

## 4) Documentation: Logs and photos of media

The following can be found in the “Documentation” subfolder of the Archival Information Package (AIP) (for more information see Appendix):
* The log file: a spreadsheet created by staff to record and track the media items being copied.  Includes label information (if any), the unique object identifier, and preservation results (if the item was copied successfully, or not).   Note: if only 1 or 2 items, then this  information may have been recorded directly in the AV database (see master spreadsheet).  
* Photographs of computer media labels:  these may be useful in some cases, especially if label information in the log file is truncated, or when there is no log file.

# Description guidelines

In general, the [Smith Special Collections ArchivesSpace Manual](https://github.com/smith-special-collections/sc-documentation/wiki/SCSC-ArchivesSpace-manual) pertains to all archival materials, regardless of format, therefore links to those guidelines are provided below rather than repeating them here.  For some fields, however, the guidelines do differ for digital content as outlined below (for example, the Physical Characteristics & Technical note is optional for physical materials but required for digital).
 
Follow the instructions for creating a [Minimum resource record](https://github.com/smith-special-collections/sc-documentation/wiki/Minimum-and-Enhanced-Resource-Records), making sure to include the following information that is specific to digital content: 

### Field:  Title

Instructions:  Devise a title that portrays the intellectual content and type of the materials being described. If the computer media is simply listed by format, the title should be changed to describe the contents, not the media.  The original format is noted in the Extent container summary (see below). If there are multiple media items the title can describe the contents in aggregate.

Examples:
*  an accession in the Mary Mackey papers lists “1 flash drive” in box 1.  The title for this object should be changed to:  "Mary Mackey's digital files." 
*  5 CDs containing digital images in the [Dyke TV Records](https://archivesspace.smith.edu/resources/894#tree::archival_object_167349) are described together as a group. 

### Field: Extents

Instructions:  
* Add a new extent for born-digital content, as Portion: “Part” and enter extent in gigabytes as described in the [Extents guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Extents-sub-record).  
* Change the existing physical extent to Portion: "Part"
* Round to three decimal points when content is less than 1 GB.   If necessary, use an online calculator to convert to GB like this one (https://goodcalculators.com/data-storage-conversion-calculator/)
* At the Resource level,  the total amount of all digital content  should be totaled and entered given as only one extents. 
* Note in the container summary if you are providing the number of individual digital files or disc images.  In a few cases there may be both disc images and extracted files.
* If the extent is not recorded anywhere in the documentation, or you need the total extent for multiple objects, you will need to look it up as follows: 
  * In Windows Explorer: right click on Objects/Data folder -Properties
  * In Mac Finder: - Rt-click on Objects/Data folder- Get Info 



