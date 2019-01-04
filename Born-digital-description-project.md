## Table of contents

[Overview and scope of project](#overview-and-scope-of-project)

[Levels of description](#levels-of-description)

[Locations of metadata and digital assets](#locations-of-metadata-and-digital-assets)

* [Interpreting the Archival Information Package (AIP)](#interpreting-the-archival-information-package-aip)

[Workflow](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-born-digital-description)

* [Flowchart](https://docs.google.com/drawings/d/13mQ6g94q3jKH-AoJsgk4ZBkyuuWebQLGEk639G1Lums/edit?usp=sharing)

[Description guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Born-digital-description-guidelines)

  [Adding file lists and log files](https://github.com/smith-special-collections/sc-documentation/wiki/Adding-file-lists-and-log-files-for-digital-content)

***
# Overview and scope of project

The project focuses on the description of the backlog of born-digital content in Special Collections, primarily recovered from physical computer media during the [Computer Media Preservation Project](https://drive.google.com/open?id=1KuBronnsfBL9_nyCVTe4AmGdHDShMCYp7yIdkQi5uGk) (2016-18).  Media formats that were copied in-house included hard drives, flash drives, floppy disks, data CDs and DVDs.  Disk images were created for the floppy disks, CDs and DVDs. Some older media formats and a few damaged hard drives were outsourced to data recovery specialists. The recovered digital files and disk images were copied to the Libraries' preservation storage server; file lists, documentation, and technical metadata created as part of the process and stored with the digital assets.  (note: audio CDs and video DVDs were not within the scope of the computer media preservation project, only data discs were copied).  

While the physical computer media is usually listed in container lists, the description of the contents needs to be added or enhanced, and availability of digital files made known to users, for discoverability and access.  

A small portion of older born-digital accessions are included in this description project, some of which were received electronically (via Google Drive, Dropbox or email), so there is no physical media associated with it (note: this project will not cover updating accession records, only the resource records). 

All of this content is currently described outside of ArchivesSpace and the finding aids.  Metadata can be found in the SSC and CA AV/Media (Inmagic) databases, as well as in the documentation that is stored with files in the Archival Information Package (AIP) on the server (see [Interpreting the AIP](#interpreting-the-AIP) below).  

The project will not address the following types of digital content (they are being addressed separately):
* [archived websites](https://github.com/smith-special-collections/sc-documentation/wiki/Websites)
* [oral histories](https://github.com/smith-special-collections/sc-documentation/wiki/Describing-Oral-Histories)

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

# Locations of metadata and digital assets

**Born-digital assets** are stored on the libraries networked storage server (LibPres). Each group of assets is stored within an Archival Information Package (AIP) along with file lists and other documentation.  The Digital Preservation Archivist will provide information on how to access the storage server. 

## Interpreting the Archival Information Package (AIP)

Born-digital content, whether received electronically, or copied from physical computer media, is processed using the same basic workflow: 

1. Depending on the contents and media format, a disk image may be created to ensure we have an true copy of the original.  For other media a “logical copy” is made using digital preservation software that maintains the directory structure and integrity of the files, and captures technical metadata.
2. A log file (spreadsheet) is created by the staff when there is more than 2-3 items of the same format.  The log  includes a list of the media item labels (if any), the unique object identifier, preservation events, and the results (if the item was copied successfully, or not). 
3. In addition, the original media is photographed to capture label information and any inserts.
4. A directory/file listing is created automatically during disk imaging or file transfer.
5. Disk images or files are “packaged” together with the documentation to form the Archival Submission Package (AIP).  One AIP typically corresponds to a single accession, and therefore may represent multiple media items. 
6. A unique identifier is assigned to the AIP, according to Special Collections file-naming protocols. 
7. The AIP is uploaded to Special Collections’ secure networked storage server (“LibPres”).

The AIP contains three sub-folders called:
* Objects (or Data) - contains the actual digital objects which may include:
  * individual digital files
  * a hierarchy of folders and files 
  * disk images 
  * extracted files from disk images 
* Metadata: contains directory/file lists plus captured technical metadata in the form of a spreadsheet (csv or xls) and often an xml version of the same metadata
* Documentation - may contain:
  * log file created by staff including a list of all the media by title/label (xls)
  * preservation metadata stored in log files created by disk imaging software (txt)
  * photos of media and inserts (jpg)
  * email correspondence, release forms, and possibly lists or additional description provided by donor
  * file checksums (.md5 or .txt) - this can also serve as a file list if needed)

[Examples of Archival Information Packages](https://drive.google.com/drive/folders/1ok8zS8c7YuLEIRXM0MMBNcye1DeOSX2R?usp=sharing)
* 52.48 Clark Science Center Office:  "Harriman Expedition":  includes extracted files from one compact disc preserved in their original directory structure.
* Dyke TV Records still images:  contains an unprocessed disc image (ISO file) of a compact disc; plus related metadata (file listings) and documentation for each disc
* 32. Presidents Jill Ker Conway Papers: “A Woman’s Education”: includes disk images of 16 floppy disks (E01 files), documentation, and metadata (csv file lists)

**Other things to note:**
* File lists for disc images display system files and sometimes deleted content.  That content can be ignored for description purposes; the actual content is usually found in the “root” folder. For example, in this [file list for a Jill Ker Conway floppy disk](https://docs.google.com/spreadsheets/d/1ERdmyAJFialqOlPZPze32_HZdS1sESBwItb0QHSieHk/edit?usp=sharing), there is only one valid file: AWEINT.doc
* Log files may refer to media that could not be read or copied, and disks with “bad sectors.”  The latter may mean the disk could not be copied completely.  These issues should be recorded in processing information note (see “Processing information” in the [Guidelines](https://docs.google.com/spreadsheets/d/1ERdmyAJFialqOlPZPze32_HZdS1sESBwItb0QHSieHk/edit?usp=sharing) above for sample text).  
* Do not include unrecovered media in the extent (number of media items); partially read items should be counted.  

###Metadata currently lives in the following locations:

**1) Master Spreadsheet**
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

**2) Digital file lists **
Electronically produced file lists are created when the contents is copied from the media, and are saved as a spreadsheet or csv file.  They typically include directory/folder/filenames, creation and last modified  dates, and (sometimes) file formats.  File lists are stored with the digital files in the Archival Information Package under the “Metadata” subfolder.  

**3) Collection finding aid and accession box lists**

Finding aids and accession lists for the collection rovide context and description, such as folder title, especially when media was interfiled with paper files.  It may sometimes be helpful to look in the actual box at the surrounding materials.

**4) Documentation: Logs and photos of media**

The following can be found in the “Documentation” subfolder of the AIP:
* The log file: a spreadsheet created by staff to record and track the media items being copied.  Includes label information (if any), the unique object identifier, and preservation results (if the item was copied successfully, or not).   Note: if only 1 or 2 items, then this  information may have been recorded directly in the AV database (see master spreadsheet).  
* Photographs of computer media labels:  these may be useful in some cases, especially if label information in the log file is truncated, or when there is no log file.

