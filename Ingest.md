# Page Table of Contents

- [Batch ingest with zip file](#batch-ingest-with-zip-file)
- [Batch ingest with FTP](#batch-ingest-with-ftp)
- [One-off ingest](#one-off-ingest)
- [Quality Control](#quality-control)

***

# Batch ingest with zip file
Zip ingest is limited to zip files that are less than 4096 MB. If performing a larger batch ingest, the FTP method is recommended.

1. Prepare the IMI CSV as is outlined [here](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-prep-and-management).

2. Prepare your zip file by 1) placing all files into a single directory; 2) selecting them all; 3) and then creating a zip archive from them. (_Note: Do not make the zip archive by selecting and compressing the parent directory. The files must be at the top level of the archive._)

3. Once metadata and zip file are prepared, follow steps under [Complete ingest of objects and metadata in Compass](##complete-ingest-in-compass)

# Batch ingest with FTP
This is the preferred method for ingest. It allows for a much larger set of digital objects to be ingested and is a much simpler method. However, it requires access to the Hampshire VPN with a Hampshire account. You should also have your workstation's IP address registered so that you can upload files to the FTP server without connecting to the Hampshire VPN  (see below). Contact Tristan Chambers to obtain an account and to have your IP address registered. 

1. Prepare the IMI CSV as outlined [here](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-prep-and-management).

2. Prepare files to upload. The files must be unnested (i.e. no subfolders or zipped files).

3. Open FTP client and connect to server  
    * STAGE: [https://compass-stage.fivecolleges.edu](https://compass-stage.fivecolleges.edu/)
    * PROD: [https://compass.fivecolleges.edu](https://compass.fivecolleges.edu) 

Note: If you have an account but are working from a computer that has _not_ been registered, then you need to first connect to the Hampshire VPN before you can access the FTP server. And since you cannot be connected to the Hampshire VPN and Smith storage servers at the same time, you will have to copy the files to a local directory or portable hard drive before uploading.

How to connect to the Hampshire VPN:
* In the bottom right of your screen, click on the Network icon.
* Click Hampshire DUO VPN
* Click Connect
* Login with your username and password
* You will receive a message on your mobile device via the DUO app, which you must accept to continue. 

4. Once connected to the FTP server, navigate to /mnt/ingest/smith (same pathway in DEV, STAGE, and PROD) *

5. Drag the files from their local location to the smith folder. Smith's staging folder is **/mnt/ingest/smith** Files structure must be flat, with no subfolders. 

## Complete batch ingest in Compass:

1. Once you have uploaded your files to the FTP server, or prepared your zip folder for upload, login to Compass [STAGE](https://compass-stage.fivecolleges.edu/browse-collections) or [PROD](https://compass.fivecolleges.edu)

2. Scroll to the footer menu, and select "Multi Import Objects."

![footer-menu](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/footer-menu.png)

3. Choose Data type: "Spreadshhet file to be uploaded" and click "Next."   Click "Choose file" and browse to find your metadata CSV file, then click "Upload." Once uploaded, select "Preprocess."

![batch-zip-import-metadata-ingest](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-metadata-ingest.png)

4. Once the metadata has been preprocessed, you will be taken to the "Import settings" page to define the metadata template, datastream and object properties mappings.

![batch-zip-import-mapping-tabs](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-mapping-tabs.png)

5. From the tabbed menu, select the "Templating" tab. Under "Load Existing Template," select **Twig_Temp_2018_08_22**.

![batch-zip-import-templating](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-templating.png)

6. Then, from the tabbed menu, select "CMODEL Mapping." Via this tab, you will be configuring the content models for the objects, as defined in the metadata CSV. 

   a. From the drop-down menu, select cmodel, then click Check CMODELS.

![batch-zip-import-check-cmodel](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-check-cmodel.png)

   b. For each available field, under each content model section, select the following entries for each datastream:

**Islandora Internet Archive Book Content Model**

| Datastream | Drop-down selection | Notes
| ------------- | ------------- | ---------------- |
| DC | Select "default XSLT". |
| MODS | Select "Twig_Temp_2018_08_22". |
| TN | Select "build using islandora generated derivative".|
| PDF| Select "Don't Create" | This doesn't work for BookCM, only for PDF ContentModel|

**Islandora Page Content Model** or **Islandora Newspaper Page Content Model** 

| Datastream | Drop-down selection | Notes
| ------------- | ------------- | ---------------- |
| DC | Select "default XSLT". | |
| OBJ | Select "obj_file". | |
| JP2 | Select "build using derivative from OBJ". | |
| TN | Select "build using derivative from OBJ". | |
| JPG | Select "build using derivative from OBJ". | |
| OCR |  Select "Don't Create" | This option doesn't work in multi-importer |
| HOCR | Select "Don't Create" | This option doesn't work in multi-importer |

![batch-zip-import-build-datastream](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-build-datastream.png)

 **Islandora Large Image Content Model**

| Datastream | Drop-down selection | Notes
| ------------- | ------------- | ---------------- |
| DC | Select "default XSLT". | |
| MODS | Select "Twig_Temp_2018_08_22". | |
| OBJ | Select "obj_file". |
| JP |  Select "build using derivative from OBJ". | |
| TN |  Select "build using derivative from OBJ". | |
| JPG2 | Select "build using derivative from OBJ". | |

**Islandora PDF Content Model**

 **Islandora Large Image Content Model**

| Datastream | Drop-down selection | Notes
| ------------- | ------------- | ---------------- |
| DC | Select "default XSLT". | |
| MODS | Select "Twig_Temp_2018_08_22". | |
| OBJ | Select "obj_file". | |
| PDFA | Select "obj_file" (??) | {not sure - verify this} |
| FULL_TEXT | Select "build using derivative from OBJ". | |
| TN | Select "build using derivative from OBJ". | |
| PREVIEW | Select "build using derivative from OBJ"(??)| |


7. Once you have designated how to build each datastream, select the "Object Properties Mapping" tab. For each field, select the following:

![batch-zip-import-obj-properties-mapping](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/compass-ingest-csv-zip-pt8.png)

| Field | Description |Source field mapping |
| ------------- | ------------- | ------------- |
| Object PID | In this field, specify which field from the metadata CSV is to be used as the object PID. | Select "parent". And check the box to let Islandora build a PID for you. |
| Parent object | In this field, specify which field from the metadata CSV is to be used as the parent object. | Select "parent". |
| Object label | In this field, designate which field from the metadata CSV is used as a label for the object. | Select "title". |
| Sequence and ordering | In this field, designate which field from the metadata CSV is used as an index of sequence order for multi-child objects. | Select "sequence". |
| Remote DS sources | In this field, specify the location from which the objects are being made accessible for ingest. | For zip file upload select "zip"; for FTP ingests, select "local"|

8.  Click "Ingest."

9. (for zip file uploads only) On the next page, browse to your zip file on your computer, click "Upload," then, once uploaded, click "Ingest."

![batch-zip-import-zip-upload](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-zip-upload.png)

10. The objects and metadata have now been placed into a queue for ingest. 

![batch-zip-import-objects-queued](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-objects-queued.png)

For large ingests, at this point you will let the Compass point person for back-end ingests know that the batch is ready for ingest (currently that is Rachel Leach at MHC).  Add the Set ID number to the Islandora ingest queue and send her a message on Slack.   

If you are performing the ingest from the front end, proceed to next step below: 

11. To complete the ingest process, select "Islandora Batch Sets" in the Footer.

![batch-zip-import-reports-batch-sets](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/islandora_footer_batch_sets.png)

12. On the Islandora Batch Ingest Sets page, find the set that you just created. On the right, select "View Items." 

![batch-zip-import-batch-ingest-sets](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/islandora_batch_view_files.png)

13. On the Batch Queue page for the set, you should see a list of your items with the State: "Ready to ingest. 
Click "Process Set" at top, then, on the next page, click "Start Batch Processing" at the bottom. This will begin the ingest and object record creation process.

![batch-zip-import-process-set](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch_process-set.png)

![batch-zip-import-start-batch-processing](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-start-batch-processing.png)

![batch-zip-import-ingest-in-process](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/batch-zip-import-ingest-in-process.png)

14. Wait.... depending on the size of your ingest, processing may take some time. 

15. See [Quality Control](#quality-control) steps below.

16. After ingest is complete and QC is done, delete the files from the FTP server location on STAGE or PROD.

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


# Quality Control 
 
After the ingest is complete:

* If the window has returned to the Compass homepage, scroll to bottom of page and select “Islandora Batch Sets” tab.
* Click “view items in list” next to most recent set. 
* In the Batch Queue window ensure all objects say State: “Ingested”
* Click on the ID links to view each object.   
* Verify that there is a thumbnail and large image for each object.
* Scroll down to view the metadata and check for typos or missing metadata.
* For multi-page items, click through each page to ensure all images display 

If you have a large batch, you can spot check objects throughout the set (beginning, middle, end of batch).  But be sure to check the _last object_ on the list, and each of it's pages/components to ensure each derivative image has been generated  (this is a known issue).   See "Troubleshooting section for how generate missing derivatives.

 ([See additional QC instructions](https://docs.google.com/document/d/1rGi5m_0zOkHDc0RS5_PAaXnwkGw3VFKDhLG0YKri7Io/edit?usp=sharing)-draft)

