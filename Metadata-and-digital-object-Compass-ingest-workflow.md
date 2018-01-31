# Current
This workflow is being used for the CLIR YWCA grant project. It may be the workflow until the mass ingest feature is developed for Compass.

1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. An IMI metadata spreadsheet is created for ingest of digital objects to Compass. The fields used are parent, cmodel, sequence, obj_file, identifier, and title. The digital object instance identifier is entered as a temporary title for the Compass digital object record.

2. Archival component metadata, as well as specific archival object metadata (collection title, EAD location, etc.) and the archival component URI, is exported from ArchivesSpace. Bibliographic metadata, as well as the bibliographic record URI, is exported from Aleph as MARC XML.

3. ArchivesSpace metadata is transformed into XML using a script. Refer to [this mapping](https://github.com/smith-special-collections/sc-documentation/wiki/Mapping-archival-and-bibliographic-metadata-schemas-to-Compass-MODS) to see the correlation of archival metadata to Compass MODS.

4. Metadata is ingested to the Compass digital object records' MODS datastreams.

5. A list of Compass digital object URIs is compiled with their corresponding ArchivesSpace digital object instance identifiers or Aleph identifiers. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).

# Future

1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. Archival component metadata, as well as specific archival object metadata (collection title, EAD location, etc.) and the archival component URI, is exported from ArchivesSpace. Bibliographic metadata, as well as the bibliographic record URI, is exported from Aleph as MARC XML.

3. ArchivesSpace metadata is transformed into XML using a script. Refer to [this mapping](https://github.com/smith-special-collections/sc-documentation/wiki/Mapping-archival-and-bibliographic-metadata-schemas-to-Compass-MODS) to see the correlation of archival metadata to Compass MODS.

4. Metadata and digital objects are ingested into Compass.

5. The Compass URIs are compiled and the archival component and bibliographic records are updated with the Compass URI. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).