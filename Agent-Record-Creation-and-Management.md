# Page table of contents

[Create from home page](#create-from-home-page)

[Create from record](#create-from-record)

[Import via LCNAF plugin](#import-via-lcnaf-plugin)

[Edit](#edit)

[Merge](#merge)

[Delete](#delete)


***

# Create from home page

1. On the main toolbar of the ArchivesSpace homepage, click Create, place cursor over Agent, then select the agent record type you would like to create.

![agent-home-create](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-home-create.png)

2. Enter data in the mandatory fields to create an agent record.

3. Click Save [Agent Type]. If any required information is missing, you will be prompted to enter the information, in order to save the record.

# Create from record

1. In the record that you wish to add an agent to, navigate to the Agent links sub-record. 

2. Click Add Agent Link.

![agent-links-create](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-links-create.png)

3. Enter data in the mandatory fields to create the agent link sub-record.

4. In the Agent field, first double check to ensure the agent does not already exist in ArchivesSpace. If it does not, click the down arrow button on the Agent field, place cursor over Agent, then select the agent record type you would like to create.

![agent-record-create](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-record-create.png)

4. Enter data in the mandatory fields to create an agent record.

5. Click Create and Link to Agent. If any required information is missing, you will be prompted to enter the information, in order to save the record.

# Import via LCNAF plugin
Staff may use the [Library of Congress Name Authority File](http://id.loc.gov/authorities/names.html) import plugin to determine if a person or corporate entity agent has an authorized name form and to import that name into ArchivesSpace to create an agent record. with the LCNAF import plugin.

1. At the top right of the ArchivesSpace toolbar, click on the gear icon, place cursor over Plug-ins, then select LCNAF Import.

![lcnaf-gear](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-gear.png)

![lcnaf-plugin](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-plugin.png)

2. On the LCNAF Import page, select the radio button for LCNAF, and enter the primary name and rest of name, if any, of the agent in the Primary Name field. Click Search.

![lcnaf-search](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-search.png)

3. In the search results, find the name of the agent you are searching for. 

![lcnaf-results](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-results.png)

4. Select Show Record to verify that the name you wish to select is in fact for the agent you are creating a record for. 

![lcnaf-show-record](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-show-record.png)

![lcnaf-verify-record](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-verify-record.png)

5. If it is the correct record, click the Select button. Note, multiple records may be searched for and selected prior to import. Run through steps 1-4 to continue to add records to this box prior to import, if you would like to import a batch of records. As records are selected, the authority ID of the selected records will appear in a shopping cart to the right of the search results.

6. In the selected records cart, click the Import button. This will begin the import process.

![lcnaf-selected-records](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-selected-records.png)

7. The import will be processed as a background job, and you will be taken to a background jobs page. A message will be given once the import has been completed. 

8. Refresh the background jobs page to see the record imported to ArchivesSpace.

![lcnaf-background-jobs](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-background-jobs.png)

9. Click on a record in the New & Modified Records box to open the agent record.

![lcnaf-new-records](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-new-records.png)

10. There may be formatting errors in the record, such as multiple commas. Edit the record to correct these errors.

![lcnaf-imported-record](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-imported-record.png)

11. Go to the accession or resource record to which the agent record should be linked.

![lcnaf-agent-link-1](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-agent-link-1.png)

![lcnaf-agent-link-2](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/lcnaf-agent-link-2.png)

# Edit

1. Search or browse to find the agent record to edit.

2. Enter the agent record in edit mode.

![agent-edit](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-edit.png)

3. Enter additional or modify existing data in agent record, and click Save [Agent Type].

# Merge
Agent records may be merged if there are two or more agent records for a single person, family, or corporate entity. The merge function may also be used to perform clean up and maintenance of agent records, such as when new agent records are imported into ArchivesSpace.

Merging a record will delete the agent record that is to be merged with the preferred agent record. Any records linked to the deleted agent record will be linked to the merged agent record, such as accession, resource, digital object, and related agent records. However, any information -- dates, notes, contact details, and external documents -- in the deleted agent record will not be transferred to the merged agent record.

1. Search or browse to find the agent record you would like to merge with other agent records. The record that you are searching for in this step is the preferred term you wish to retain.

2. Enter the agent record in either view or edit mode.

3. On the record toolbar, select the button Merge. 

![agent-merge](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-merge.png)

4. Use the typeahead or browse to enter the name that you wish to merge with the agent record you are currently in. 

![agent-merge-search](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-merge-search.png)

5. Select Merge. You will be asked to confirm the merge of these records. Select Merge.

![agent-merge-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-merge-confirm.png)

# Delete
Deleted records are permanently removed from the database.

1. Search or browse to find the agent record to delete.

2. Enter the agent record in either view or edit mode.

3. On the record toolbar, select the button Delete. You will be asked to confirm the deletion of the record. Select Delete.

![agent-delete](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-delete.png)

![agent-delete-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/agent-delete-confirm.png)