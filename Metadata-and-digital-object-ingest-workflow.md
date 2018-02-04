# Page Table of Contents

* [Current workflow: IMI spreadsheet](#current-workflow-imi-spreadsheet)
* [Current YWCA workflow: Metadata export and XML](#current-ywca-workflow-metadata-export-and-xml)
* [Future workflow](#future-workflow)


***

# Current workflow: IMI spreadsheet

![compass-ingest-workflow-2018-01-31](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/compass-ingest-workflow-2018-01-31.png)
[Zoomable workflow visualization here](https://drive.google.com/a/smith.edu/file/d/19nkXG9yiM699U1wtEwCIlg73r14CY265/view?usp=sharing)

1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. In Compass, staff create an Islandora collection. A collection landing page is automatically created, which staff update in preparation for digital object and metadata ingest.

3. An IMI metadata spreadsheet is prepared for ingest of metadata and digital objects to Compass. Metadata is copied from ArchivesSpace or Aleph. The spreadsheet is downloaded as a CSV. (Conversely, metadata could be exported from each system, transformed to CSV, then formatted appropriately in the IMI spreadsheet.)

4. [Metadata and objects are ingested into Compass, using the FTP or zip method.](https://github.com/smith-special-collections/sc-documentation/wiki/Ingest)

5. A list of Compass digital object URIs is compiled with their corresponding ArchivesSpace digital object instance identifiers or Aleph identifiers. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).


# Current YWCA workflow: Metadata export and XML
This workflow is being used for the CLIR YWCA grant project.

1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. In Compass, staff create an Islandora collection. A collection landing page is automatically created, which staff update in preparation for digital object and metadata ingest.

3. An IMI metadata spreadsheet is prepared for ingest of digital objects to Compass. The fields used are parent, cmodel, sequence, obj_file, identifier, and title. The digital object instance identifier is entered as a temporary title in the row for the parent of the compound object. The filename for each item of the compound object is given as the title.

![ywca-imi-title-setup](https://github.com/smith-special-collections/sc-documentation/blob/master/compass-manual-images/ywca-imi-title-setup.png)

4. Archival component metadata, as well as specific archival object metadata (collection title, EAD location, etc.) and the archival component URI, is exported from ArchivesSpace. Bibliographic metadata, as well as the bibliographic record URI, is exported from Aleph as MARC XML.

5. ArchivesSpace metadata is transformed into XML using a script. Refer to [this mapping](https://github.com/smith-special-collections/sc-documentation/wiki/Mapping-archival-and-bibliographic-metadata-schemas-to-Compass-MODS) to see the correlation of archival metadata to Compass MODS.

6. Metadata is ingested to the Compass digital object records' MODS datastreams. The digital object instance identifier is used to match the metadata to the digital object.

7. A list of Compass digital object URIs is compiled with their corresponding ArchivesSpace digital object instance identifiers or Aleph identifiers. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).


# Future workflow

1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. Archival component metadata, as well as specific archival object metadata (collection title, EAD location, etc.) and the archival component URI, is exported from ArchivesSpace. Bibliographic metadata, as well as the bibliographic record URI, is exported from Aleph as MARC XML.

3. ArchivesSpace metadata is transformed into XML using a script. Refer to [this mapping](https://github.com/smith-special-collections/sc-documentation/wiki/Mapping-archival-and-bibliographic-metadata-schemas-to-Compass-MODS) to see the correlation of archival metadata to Compass MODS.

4. Metadata and digital objects are ingested into Compass.

5. The Compass URIs are compiled and the archival component and bibliographic records are updated with the Compass URI. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).