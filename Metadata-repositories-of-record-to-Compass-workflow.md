1. Metadata is created in the metadata repository of record. For archival materials, this is ArchivesSpace. For bibliographic materials, this is Aleph. Metadata should not be created in Compass.

2. Archival component metadata, as well as specific archival object metadata (collection title, EAD location, etc.) and the archival component URI, is exported from ArchivesSpace. Bibliographic metadata, as well as the bibliographic record URI, is exported from Aleph.

3. ArchivesSpace and bibliographic metadata is transformed into XML using _**___tbd___**_. Refer to [this mapping](https://github.com/smith-special-collections/sc-documentation/wiki/Mapping-archival-and-bibliographic-metadata-schemas-to-Compass-MODS) to see the correlation of archival and bibliographic metadata to MODS and Compass fields.

4. Metadata and digital objects are ingested into Compass.

5. The Compass URIs are compiled and the archival component and bibliographic records are updated with the Compass URI. For archival components, the Compass URI is entered into the File URI field in the file version sub record of the component's digital object instance (_Component: Instance: Digital object: File version: File URI_). For bibliographic records, the Compass URI is entered in the Electronic location and access field (856 4 ǂu).