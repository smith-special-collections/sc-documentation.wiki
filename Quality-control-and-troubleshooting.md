## Quality Control steps

Once ingest is completed:

* Login to Compass
* Scroll to bottom of page and select “Islandora Batch Sets”
* To the right of the set you want to review, click “view items in list” 
* In the Batch Queue window ensure all objects say State: “Ingested”
* Click on the ID links to view each object
* Verify that there is a thumbnail and large image for each object.
* Scroll down to view the metadata and check for typos or missing metadata.
* For multi-page items, click through each page to ensure all images display
* Return to the Batch queue window and select the next object to review

If you have a large batch, you can spot check objects throughout the set (beginning, middle, end of batch).  But be sure to check the _last object_ on the list, and each of it's pages/components to ensure each derivative image has been generated as this is a known issue. 

ADD  [Additional QC instructions](https://docs.google.com/document/d/1rGi5m_0zOkHDc0RS5_PAaXnwkGw3VFKDhLG0YKri7Io/edit?usp=sharing) (draft)

## Troubleshooting

* If the ingest is incomplete, first review the IMI.  See [Islandora IMI ingest troubleshooting checklist](https://docs.google.com/document/d/1WaLK_umd1Nmo0OK_0oloVpE8GWEYlRi2xrGxo3mfPf8/edit?usp=sharing)

If the IMI appears to be error-free, contact the Compass manager to do further troubleshooting.  You may need to rerun the ingest.

If all the objects are ingested but some, or no, images appear:
* Is derivative generation enabled for the content model (book/newspaper)?
* Is the desired content model enabled in the target collection?
* Are files saved to the correct location on the Compass server?
* Does the OBJ column in the IMI spreadsheet contain the file location prefix?
* If ZIP ingest, does the zip archive contain a root folder?

For more information on fixing issues with objects in Compass, see [Managing objects](https://github.com/smith-special-collections/sc-documentation/wiki/Managing-objects)

To add, replace, or edit metadata, see [Metadata prep and management](https://github.com/smith-special-collections/sc-documentation/wiki/Metadata-prep-and-management)

