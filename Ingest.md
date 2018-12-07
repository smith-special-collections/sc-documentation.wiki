# Page Table of Contents

- [One-off ingest](#one-off-ingest)
- [Bulk ingest: CSV and zip file](#bulk-ingest-csv-and-zip-file)
- [Bulk ingest: CSV and FTP](#bulk-ingest-csv-and-ftp)


***

# One-off ingest
This approach should be used when ingesting one or a small number of objects into Compass. This approach utilizes the metadata forms that are available in Compass. The forms available are out-of-the-box and have not yet been customized to Compass and the partner institutions. Guidelines for creating and working with XML forms may be found here: https://github.com/Islandora/islandora/wiki/Creating-and-Working-With-XML-Forms. Creation of new forms and updates to existing forms must be done in conversation with the Compass Metadata Committee.

This method is not recommended for archival collections, as metadata for archival components, including their component URI, should be exported from ArchivesSpace, then ingested into Compass. 

1. Scroll to the footer menu, and select Islandora Repository.

2. Choose a top-level collection from the silver folder icons. At this level, the collections correspond with the partner institution.

3. Continue to drill down into the partner institution's folder to the specific collection folder, within which you would like to add an object.

4. Once in the folder, select the Manage tab, underneath the navigation breadcrumbs. This will take you to the backend management dashboard.

![manage-tab](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/manage-tab.png)

5. Select Add an Object to this Collection.

![islandora-add-collection-object](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/islandora-add-collection-object.png)

6. On the next page, select a content model to ingest from the drop-down list. Click Next.
   - Note: If the content model you wish to associate with an object does not appear in the drop-down list, you must update the collections' collection policy.

![one-off-select-content-model](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/one-off-select-content-model.png)

7. Then enter metadata in the form. (Title is required.) Click Next.

![one-off-metadata-form](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/one-off-metadata-form.png)

8. Choose the file, associated with the metadata, that you wish to upload. Once chosen, select Upload. When the file has been uploaded, select Ingest.

![one-off-object-upload](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/one-off-object-upload.png)

9. When ingest is complete, you will be taken to the object's record.

![one-off-ingest-complete](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/one-off-ingest-complete.png)

# Bulk ingest: CSV and zip file
Zip ingest is limited to zip files that are less than 4096 MB. If performing a large batch ingest, other methods are recommended.

1. Prepare the IMI CSV as is outlined [here](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-prep-and-management).

2. Prepare your zip file by 1) placing all files into a single directory; 2) selecting them all; 3) and then creating a zip archive from them. (_Note: Do not make the zip archive by selecting and compressing the parent directory. The files must be at the top level of the archive._)

3. Once metadata and zip file is prepared, scroll to the footer menu, and select Multi Import Objects.

![footer-menue](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/footer-menu.png)

4. Choose the metadata CSV file,select Upload, then, once uploaded, select Preprocess.

![batch-zip-import-metadata-ingest](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-metadata-ingest.png)

5. Once the metadata has been preprocessed, you will be taken to a page to define the metadata template, datastream and object properties mappings.

![batch-zip-import-mapping-tabs](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-mapping-tabs.png)

6. From the tabbed menu, select the Templating tab. Under Load Existing Template, select Twig_Temp_2018_08_22.

![batch-zip-import-templating](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-templating.png)

7. Then, from the tabbed menu, select CMODEL Mapping. Via this tab, you will be configuring the content models for the objects, as defined in the metadata CSV. 

   a. From the drop-down menu, select cmodel, then click Check CMODELS.

![batch-zip-import-check-cmodel](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-check-cmodel.png)

   b. For each available field, under each content model section, select the ways that you want to build each datastream. For example:

**Islandora Internet Archive Book Content Model and Page Content Model**

| Datastream | Drop-down selection |
| ------------- | ------------- |
| DC | Select "default XSLT". |
| MODS | Select "Twig_Temp_2018_08_22". |
| OBJ | Select "obj_file". |
| JP2 | Select "build using derivative from OBJ". |
| TN | Select "build using derivative from OBJ".|
| JPG | Select "build using derivative from OBJ". |
| PDF| Select “build using derivative from OBJ”  |

**Islandora Page Content Model** or **Islandora Newspaper Page Content Model** 

| Datastream | Drop-down selection |
| ------------- | ------------- |
| DC | Select "default XSLT". |
| MODS | Select "Twig_Temp_2018_08_22". |
| OBJ | Select "obj_file". |
| JP2 | Select "build using derivative from OBJ". |
| TN | Select "build using derivative from OBJ".|
| JPG | Select "build using derivative from OBJ". |
| OCR | For printed or typed material, select "build using derivative from OBJ". For  manuscript material, select “Don't Create”. |
| HOCR |For printed or typed material, select "build using derivative from OBJ". For  manuscript material, select “Don't Create”. |

![batch-zip-import-build-datastream](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-build-datastream.png)

 **Islandora Large Image Content Model**

| Datastream | Drop-down selection |
| ------------- | ------------- |
| DC | Select "default XSLT". |
| MODS | Select "Twig_Temp_2018_08_22". |
| OBJ | Select "obj_file". |
| JP | Select "build using derivative from OBJ". |
| TN | Select "build using derivative from OBJ".|
| JPG2 | Select "build using derivative from OBJ". |


8. Once you have designated how to build each datastream, select the Object Properties Mapping tab. For each field, select the following:

![batch-zip-import-obj-properties-mapping](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/compass-ingest-csv-zip-pt8.png)

| Field | Description |Source field mapping |
| ------------- | ------------- | ------------- |
| Object PID | In this field, specify which field from the metadata CSV is to be used as the object PID. | Select "parent". And check the box to let Islandora build a PID for you. |
| Parent object | In this field, specify which field from the metadata CSV is to be used as the parent object. | Select "parent". |
| Object label | In this field, designate which field from the metadata CSV is used as a label for the object. | Select "title". |
| Sequence and ordering | In this field, designate which field from the metadata CSV is used as an index of sequence order for multi-child objects. | Select "sequence". |
| Remote DS sources | In this field, specify the location from which the objects are being made accessible for ingest. | Select "zip". For FTP ingests, select "local"|

9.  Select Ingest. On the next page, choose the zip file containing the associated metadata's digital objects. Select Upload, then, once uploaded, select Ingest.

![batch-zip-import-zip-upload](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-zip-upload.png)

10. The objects and metadata have now been placed into a queue for ingest. 

![batch-zip-import-objects-queued](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-objects-queued.png)

11. To complete the ingest process, select Islandora Batch Sets in the Footer.

![batch-zip-import-reports-batch-sets](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/islandora_footer_batch_sets.png)

12. On the Islandora Batch Ingest Sets page, find the set that you just created. Select View Items. 

![batch-zip-import-batch-ingest-sets](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/islandora_batch_view_files.png)

13. On the page for the set's batch queue, you should see a list of your items with State: "Ready to ingest. 
Click "Process Set" at top, then, on the next page, click "Start Batch Processing" at the bottom. This will begin the ingest and object record creation process.

![batch-zip-import-process-set](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch_process-set.png)

![batch-zip-import-start-batch-processing](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-start-batch-processing.png)

![batch-zip-import-ingest-in-process](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-ingest-in-process.png)

14. Depending on the size of your ingest, processing may take some time. 

15. See Quality Control steps below.

16. After ingest is complete and QC is done, remove files from the FTP server location on DEV or PROD.

# Bulk ingest: CSV and FTP
This is the preferred method for ingest. It allows for a much larger set of digital objects to be ingested and is a much simpler method. However, this requires access to the Hampshire VPN and a Hampshire account.

1. Prepare the files and IMI spreadsheets. Files should be flat (no sub folders). Note: You cannot be connected to Smith storage servers and Hampshire VPN at the same time, so you will have to copy the files to a local directory or portable hard drive before uploading. 

2. Connect to the Hampshire VPN:

    * In the bottom right of your screen, click on the Network icon.
    * Click Hampshire DUO VPN
    * Click Connect
    * Login with your username and password
    * You will receive a message on your mobile device via the DUO app, which you must accept to continue. 

**Update (as of Sep 2018): ** you may now upload files via FTP without being connected to Hampshire VPN by having your workstation's IP address registered.  Contact Tristan Chambers with the IP address of a wired workstation from which you intend to upload files. Once you have been granted access you may upload files directly from a Smith networked server to the Compass server without having to first transfer the files to a local drive.


3. Open FTP client and connect to server using a private key to connect to DEV [see [instructions](https://docs.google.com/document/d/1W1D8MLA12tv06QmFyNICs4yNvYbPROK9iEh1hqOzLCk/edit?usp=sharing) on how to set this up]
    * DEV: compass-dev.fivecolleges.edu
    * PROD: compass.fivecolleges.edu 
4. Once connected to server, navigate to /mnt/ingest/smith (same for DEV and PROD) *

5. Drag the files from their local location to the staging folder. The files should be unnested (i.e. not be in a folder or zipped). Smith's staging folder is /mnt/ingest/smith

After staging on PROD or DEV:

1. Proceed to Compass to complete ingest. Follow steps 3-8 from the _Bulk ingest: CSV and Zip file_ section. However, in step 8, under the Object Properties Mapping tab, select _local_ for the field Remote DS Sources. Select ingest.

![batch-ftp-remote-ds-sources](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-ftp-remote-ds-sources.png)

2. Follow steps 10-16 to complete ingest of objects and their metadata.


# Quality Control 
 
After the ingest is complete:

* If the window has returned to the Compass homepage, scroll to bottom of page and select “Islandora Batch Sets” tab.
* Click “view items in list” next to most recent set. 
* In the Batch Queue window ensure all objects say State: “Ingested”
* Click on the ID links to view each object.  

If you have a large batch, you can spot check objects throughout the set (beginning, middle, end of batch).  But be sure to check the _last object_ on the list and all it's components/pages to ensure each derivative image has been generated  (this is a known issue).

See "Troubleshooting section for how generate missing derivatives.

 ([See additional QC instructions](https://docs.google.com/document/d/1rGi5m_0zOkHDc0RS5_PAaXnwkGw3VFKDhLG0YKri7Io/edit?usp=sharing)-draft)

