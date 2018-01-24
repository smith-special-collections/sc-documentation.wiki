# Page Table of Contents

- [One-off ingest](#one-off-ingest)
- [Bulk ingest: Zip file](#bulk-ingest-zip-file)
- [Bulk ingest: FTP](#bulk-ingest-ftp)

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

# Bulk ingest: Zip file

# Bulk ingest: FTP