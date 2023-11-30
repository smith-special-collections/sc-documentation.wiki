Optical media comes in two forms: there are playable CDs and DVDs that can be played in a traditional CD player or DVD player without being connected to a computer, and there are data CDs and DVDs that are used to simply store files like you would on a USB drive. While you can simply copy (drag/drop) the files from a data disc to your computer, this method will not be successful for transferring the contents from a playable optical disc.

This process will take a playable CD or DVD, and generate WAV or MOV files that can be preserved long-term.

## Outcomes
* MOV or WAV files saved to LibStaging, from which they can be [ingested to LibPres](https://docs.google.com/document/d/1-L0PVhqq_ElU7O9zrHJ3VOi7HdZ5h2QtdyUhWHd6gaY/edit#heading=h.1dn18drfigp4) and/or [shared through Panopto](https://docs.google.com/document/d/12rNKVDF7arorgHrCCbVFWm28gmkefzzfVYTmZFzx5yM/edit#heading=h.7bzv1hkziaas)
* If they have not previously been numbered, pieces of media will be assigned unique identifiers
## Tools
* Optical disc reader with USB-to-USB-c adapter
* WinX (full license) and Audacity – both are on the MacBook Pro in Neilson 106B
* [Digital Ingests Workflow](https://docs.google.com/document/d/1-L0PVhqq_ElU7O9zrHJ3VOi7HdZ5h2QtdyUhWHd6gaY/edit#heading=h.1dn18drfigp4)
* Thin Sharpie, Micron or other permanent pen to write on discs
## Preparation
* Log in to the MacBook Pro in Neilson 106B using the SCSC generic login
* Connect to LibStaging
     * Once logged in, open Finder, and select “Connect to Server” under the “Go” menu
<img width="331" alt="Screenshot 2023-11-30 at 1 22 52 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/544a5092-0823-407e-bc7e-6731723a702d">

* Connect to smb://ad.smith.edu/files/Resources/libstaging

<img width="453" alt="Screenshot 2023-11-30 at 1 23 43 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/cdfbde70-f148-4c67-9c33-174aab5ab722">

* Set up a folder on /Volumes/libstaging/CD_DVD_ripping where you will temporarily store the files from the CDs and DVDs you rip. Follow the instructions in the [Digital Ingests Workflow](https://docs.google.com/document/d/1-L0PVhqq_ElU7O9zrHJ3VOi7HdZ5h2QtdyUhWHd6gaY/edit#heading=h.1dn18drfigp4) for setting up this working directory. 
* Look at the disc(s) to see if they have had identifiers applied to them yet. If they are not yet numbered, you will need to assign each one an identifier based on the relevant Archival Object identifier or Digital Object identifier, depending on [how the description is set up](https://docs.google.com/document/d/1-L0PVhqq_ElU7O9zrHJ3VOi7HdZ5h2QtdyUhWHd6gaY/edit#heading=h.rblcokf2fqmy) and how many discs you have
    * For processing/accessioning student assistants, the identifier can be generated as follows (unless you’ve specifically been told otherwise):
          *smith_[repository]_ms[collection #]_as[archival object ID]_001
          * repository is ca, mrbc, or ssc
          * collection # is the 5 digit number at the end of the full collection identifier
archival object ID is the number at the end of the URL (or URI) of the archival object
          * So for [this example](https://findingaids.smith.edu/repositories/3/archival_objects/164147) in ArchivesSpace, the identifier is smith_mrbc_ms00045_as164147_001
          * Physically mark the discs with the identifiers you have assigned them. 
          * For optical media, write on the small interior hub of the disc or on the envelope/case it came in. [Avoid writing on the big, main space of the disc, as this can cause damage over time.](https://tapeonline.com/using-permanent-ink-markers-on-cds-dvds)
## How to Rip DVDs Using WinX

NOTE: This method does not work for BluRay. We do not currently have a method for ripping BluRay. 

1. Insert DVD into disc drive and open WinX. Close out of the DVD viewer if it opens, so the rip will go faster. 

2. Make sure the Output Profile is MOV. This is under “General Profiles.” Once selected, click Done
.
<img width="853" alt="Screenshot 2023-11-30 at 1 24 37 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/acb8232f-b360-4068-a3b8-95c07d298528">



3. Select DVD disc in the top left corner. The DVD will automatically populate. Keep the default settings and click OK. 


<img width="912" alt="Screenshot 2023-11-30 at 1 24 59 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/08615d35-64d2-47db-bad1-670f3080c2ca">


4. Select the track you want to rip. It’s usually the track with the longest runtime, but you can double click to make sure. You can rip multiple tracks at a time, which is helpful for TV shows. Make sure you have the preferred audio and subtitle tracks selected. 

5. Change the Destination Folder to the folder you previously set up for this project on LibStaging. Click Browse to select the folder.

6. Check Deinterlacing on the bottom right. Click Run. 

<img width="858" alt="Screenshot 2023-11-30 at 1 25 26 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/667a8963-c039-4e26-802e-7aab4a7a10b3">


7. If you leave the check box checked, the folder where the file(s) are saved will automatically open once the DVD is done ripping. 


<img width="852" alt="Screenshot 2023-11-30 at 1 25 56 PM" src="https://github.com/smith-special-collections/sc-documentation/assets/150961434/ea956c0f-2bdd-4467-aaf0-0500f0e757a4">

## How to Rip Audio CDs using Audacity

1. Plug the optical media drive into the MacBook Pro. Insert the CD into the reader. 
1. Double click on the Audacity icon on the desktop to open Audacity.  
1. Click on File > Open. Select the CD and audio track(s) to rip, and click Open. 
1. A popup that says “Importing AIFF” will appear while the tracks are imported.
1. For each track that was imported, Click on File > Export > Export as WAV. 
     1. In the Save As: field, name the file according to our file naming conventions,
     1. File type: WAV (Microsoft)
     1. Encoding: Signed 16-bit PCM 
     1. Save in the folder you set up previously on Libstaging.
1. On the “Edit Metadata Tags” screen, click “OK.” Check in your destination folder to see when the export has been done (depending on the file size, the popup may disappear quickly).
1. Click on File>Close or on the red button in the window corner to close the file. When asked if you want to save changes, select “No.”
1. Eject the disc by dragging and dropping the CD icon on the desktop to the Trash bin

***
## Contents for Tech Services student manual 
* Smith College Special Collections
    * [Our repositories](https://github.com/smith-special-collections/sc-documentation/wiki/Our-Repositories)
    * [Workspaces](https://github.com/smith-special-collections/sc-documentation/wiki/Workspaces)
    * [Student expectations](https://github.com/smith-special-collections/sc-documentation/wiki/Student-expectations)
* Overview
    * [The records life cycle](https://github.com/smith-special-collections/sc-documentation/wiki/The-records-life-cycle)
    * [Structure of collections](https://github.com/smith-special-collections/sc-documentation/wiki/Structure-of-collections)
    * [How much time to spend](https://github.com/smith-special-collections/sc-documentation/wiki/How-much-time-to-spend)
* Accessioning 
    * [Adding to an existing collection (two options)](https://github.com/smith-special-collections/sc-documentation/wiki/Adding-to-an-existing-collection-(two-options))
    * [Creating a new collection](https://github.com/smith-special-collections/sc-documentation/wiki/Creating-a-new-collection)
    * [Small CA (College Archives) accessions](https://github.com/smith-special-collections/sc-documentation/wiki/Small-CA-(College-Archives)-accessions)
* Processing
    * [Overview of processing workflow](https://github.com/smith-special-collections/sc-documentation/wiki/Overview-of-the-processing-workflow)
* Appraisal
    * [Restricted materials](https://github.com/smith-special-collections/sc-documentation/wiki/Restricting-Materials)
    * [Deaccessioning](https://github.com/smith-special-collections/sc-documentation/wiki/Deaccessioning)
* Arrangement
    * [Intellectual vs physical arrangement](https://github.com/smith-special-collections/sc-documentation/wiki/Intellectual-vs.-physical-arrangement)
    * [Rehousing](https://github.com/smith-special-collections/sc-documentation/wiki/Rehousing)

* Description 
     * [Collection level description](https://github.com/smith-special-collections/sc-documentation/wiki/Collection-level-description)
     * [Series and sub series level description](https://github.com/smith-special-collections/sc-documentation/wiki/Series-and-sub-series-level-description)
     * [File level description](https://github.com/smith-special-collections/sc-documentation/wiki/File-level-description)
     * [Finding aid notes](https://github.com/smith-special-collections/sc-documentation/wiki/Finding-aid-notes)

* Appendices
    * [CD and DVD ripping](https://github.com/smith-special-collections/sc-documentation/wiki/CD-and-DVD-ripping)  
    * [How to read a processing plan](https://github.com/smith-special-collections/sc-documentation/wiki/How-to-read-a-processing-plan)
    * [Record values](https://github.com/smith-special-collections/sc-documentation/wiki/Record-values)