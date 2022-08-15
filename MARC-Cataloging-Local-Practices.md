_This page needs additional documentation added_

## General Guidelines

### When Material Has Been Digitized

* If an item from Smith College Special Collections that has a MARC record has been digitized and ingested to Compass, add an 856 41 field to the holdings record with the url, like so:
  * 856 41 |u https://compass.fivecolleges.edu/object/smith:1316135 |zConnect to digital version

* If an item from Smith College Special Collections that has a MARC record has been digitized and added to Google drive, check the permissions on the item.
    * If it can be made publicly available, add a 583 field and an 856 field to the holdings record, like so:
        * 583 0# |adigitized |x[Link to Google Drive folder containing item] |5MNS
        * 856 41 |u[Link to PDF] |zConnect to digital version

    * If it can not be made publicly available, add only a 583 field to the holdings record, like so:
        * 583 0# |adigitized $x[Link to Google Drive folder containing item] |zContact specialcollections@smith.edu for access to digital copies. |5MNS

> Note that this is contrary to Five Colleges practice. In Five Colleges practice, a new MARC record would be created for the item **as an electronic resource**. However, from an archival perspective digitized archival material does not represent a new and distinct resource but instead is a **digital surrogate** of the existing resource. Therefore, Smith College Special Collections has elected to use the 856 with the second indicator 1 to clarify that the digital surrogate is a **version** of the existing resource.

## MRBC Guidelines
See the [MRBC Local Cataloging Guidelines](https://github.com/smith-special-collections/sc-documentation/wiki/MRBC-Local-Cataloging-Guidelines) 