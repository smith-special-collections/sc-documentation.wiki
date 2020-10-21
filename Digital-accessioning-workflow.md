### Workflow Overview

* Content received from donor via electronic transfer or on physical media			
* Accession recorded
* For physical media, items are flagged
* Digital content copied to workstation
* Submission Information Package (SIP) is backed up to temporary storage server for further processing, if necessary, or if pending documentation
* Further processing/appraisal is done, if required
* Digital content assessed; recommendations are shared with collection steward
* Archival Information Package (AIP) is transferred to preservation storage
* Metadata and documentation is completed


***
### 1. Acquisition: Digital content is received 
  * See general [Workflow for Accessioning Manuscripts & Archive](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-Accessioning-Manuscripts-&-Archives)

### 2. Digital Accession is recorded

  * Collecting steward creates skeletal accession record and creates card in Accessioning workflow Trello board
  * Accessioning Archivist:
     * Enters accession in Digital Accessions Trello board  
     * Assigns unique identifier (filename for AIP): See [Guidelines for Digital Object Identifiers](https://docs.google.com/document/d/13kN7vNVLbhnb2rER28bUpRv1Ko_UVYJ-UIeAlaBfR7A/edit?usp=sharing)
      **[note: new guidelines require the archival object identifier, which will therefore need to be created in the Resource record before digital accession is completed]**
     * Starts digital accession log (if appropriate)

### 3. Digital content is copied or transferred to workstation
  Follow transfer workflow for type of material and transfer method:

  * **Electronic transfers** (received via FTP or file-sharing service)
     * Email with attachment or link is forwarded to Accessioning Archivist
     * Content is downloaded to workstation
     * Content is scanned for viruses (auto upon download; or manually after download)
        * If infected, quarantine content for 30 days and scan again
    Note: e-transfers are considered high-priority since they may be online for a limited time.

  * **Physical media**:
    * Accessioning Archivist:
      * Flags and describes physical computer media (at aggregate level.  See [Describing computer media](https://github.com/smith-special-collections/sc-documentation/wiki/Computer-Media))
      * Adds label: “Digital content” to Trello card and description of computer media, including format(s), number of items, and box location
          * see also [Computer media workflow](https://github.com/smith-special-collections/sc-documentation/wiki/Workflow-for-computer-media)

      * Computer media is copied according to [Protocols for computer media](https://docs.google.com/document/d/1tsLq5agUdAuhO1qCdSo_Lu4czeE6Z3DjRU7EGIxXkFM/edit?usp=sharing) (Draft) and [Instructions for Copying computer media](https://docs.google.com/document/d/1o7E6DcVWH2YU2fvpQOEgODKseCSnBmSBvuj6TWAUcRI/edit?usp=sharing).

### 4. Digital content is assessed
* Accessioning Archivist performs an initial assessment of content, visually inspecting contents and file list(s) without opening files.
* If necessary, run software to identify file formats
* Compares contents to documentation and descriptions provided by donor; notes any discrepancies and if necessary, notifies collection steward to contact the donor.
 * Makes recommendations to collection steward regarding disposition of unwanted material (commercial files, software and system files, deleted files, duplicate content, etc.), as well as potentially sensitive materials; and notes if any physical media could not be copied due to technical challenges.

### 5. Submission Information Package (SIP) is prepared and backed up
* Files, documentation, and metadata are organized in 3 subfolders:
  * **Objects/Data**: original files; disk image(s) (if applicable); normalized objects
  * **Metadata**: file manifest
  * **Documentation**: (may include) log file, photos of media, checksum file, emails, release forms,  other docs received from donor
* Using a secure transfer process (such as Bag-It, Teracopy, or Data Accessioner), files are transferred to  preservation storage
* File list and checksums are generated upon transfer
* If further appraisal, weeding, or processing is required, copies can be saved on workstation (see below).
* Preservation actions are documented in log, if applicable

### 6. Archival Information Package (AIP) is prepared and moved to preservation storage
* The final Aip is packaged with processed content, metadata and documentation
* AIP is transferred to preservation storage server using a secure file transfer tool such as Data Accessioner, Bag-It, or Teracopy  
* Checksums are validated upon transfer

OR SIP may be backed up to temporary storage until for further appraisal/processing is completed, or if there is pending donor documentation

### 7. Metadata and documentation is completed

* All documentation associated with the accession is preserved in some form, and intellectually linked to the digital object, including donor agreements, release forms and  donor correspondence.
  * In the log, record unique identifiers (filename for AIP);  preservation steps taken; additional descriptive or technical metadata acquired; results (pass or fail).
  * Documentation of preservation actions (log file, documents generated by tools during accessioning) are stored in the archival information package (AIP). 
  * Preservation and processing information (more generally) is also entered in the Processing Information note in the resource record
* A human-readable file list is created
    * If necessary, convert xml files to csv/xls
    * Save a copy in the metadata subfolder of the AIP
* The accession record is completed according to the [Accession record requirements](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-requirements-for-accession-records)
* The resource record is updated according to the [Born-digital description guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/Born-digital-description-guidelines)
* Copies of the file list and log (if appropriate) are uploaded to Google Drive and link from the resource record.  



### 8. Further processing is conducted, if required

  _IMPORTANT: all processing should be performed on copies on your workstation, do not attempt to open the original files in the SIP._
* Processing may include:
  * identifying and removing duplicate files
  * weeding unwanted content (commercial files, software, system files, deleted content)
  * normalization of file formats for preservation and access
  * creation of access copies
  * additional forensic activities (e.g., identification of potentially sensitive content or PII)
* After processing, a final file manifest is created and save in the Metadata folder. The original filelist is saved in the Documentation folder and renamed "filelist-original"
* If access copied were received with the accession they are moved to a separate directory and a a separate file list is created (for online access, these can be moved to the staging server)
* Once processing is completed, the original AIP can be replaced
* Preservation actions are documented in a log file 
* Resource record is updated

For more information see [Digital processing guidelines](https://docs.google.com/document/d/1nSV-Pj7PFTfl_NUxsdXWfL00M9Ul5r55B9oLLD96KVY/edit?usp=sharing) (draft)




