Each MRBC donation, purchase, or transfer receives an accession lot level accession record. Once this record is created, then additional accession records are created (or spawned from the accession lot level accession record) for each book or codex. 
 
The following instructions are intended for individual book or codex records after an [accession lot level record](https://github.com/smith-special-collections/sc-documentation/wiki/Accession-Records) is produced. If a single item is acquired, then only an accession lot level record is created and data relevant to individual records is included (i.e. title of the item, author, etc.).  

All individual bibliographic records require the following information. Some of this information can be spawned from the accession lot level record previously created. 


## Basic information sub-record
Accession numbers for individual books or codices contain four components. The first three components are derived from the accession lot record. The fourth component is unique to each bibliographic record. 

| Field | Description | Example | 
| ------------- | ------------- | ------------- | 
| Title | Enter the bibliographic title as it appears on the title page. | The Adventures of Huckleberry Finn |
| Identifier component 1 | The identifier is the accession number. Special Collections identifiers for MRBC published books are comprised of **four** components, each described individually. In component 1, enter the calendar year. | **2018**-M-0083 |
| Identifier component 2 | In component 2, enter the character identifying the Special Collections unit of which the accession is a part. For MRBC, enter 'M'. | 2018-**M**-0083 |
| Identifier component 3 | In component 3, enter the next sequential four-digit number for the calendar year's accessions. This four digit number will restart at 0001 at the beginning of the calendar year. | The 83rd collection accessioned for 2018: 2018-M-**0083** |
| Identifier component 4 | In component 4, enter the next sequential four-digit number for the collection to be accessioned. This four digit number will restart at 0001 at the beginning of each new accession. | The third book in the 83rd collection accessioned: 2018-M-0083-**0003** |
| Accession date | The accession date represents the date when the materials were received. When you create a new accession, this field is automatically filled with the current date. It may be edited to reflect the actual date of accession, as needed, by using the calendar drop-down or by entering the date using the format YYYY-MM-DD. Note the date the item was formally added to the collection. | 2018-09-03 |
| Condition description | Record any conservation issues or preservation concerns related to materials in this accession. This pertains to any material type: analog, digital, etc. Information should be specific, indicating the location of the concerned materials, the nature, severity, and extent of the problem. | Item has water damage and is falling apart from the damage. |
| Provenance | Provide source information about the accession, particularly information pertaining to the acquisition or transfer of materials to Special Collections. | Gift of the Virginia Woolf Society. |
| Retention rule | Enter the rationale for appraisal decisions that are relevant to the understanding and use of the materials being described. | Books not accessioned by the MRBC are able to be sold, per the deed of gift agreement. |
| Acquisition Type | Indicate whether the acquisition is a 1) deposit: materials that were placed in SC without transfer of title; 2) gift: materials gifted to SC; 3) purchase: materials that were purchased by or for SC; 4) transfer: materials transferred from other Smith College departments. | Purchase or gift will be the selections most frequently used. |
| Resource type | Select "publications" from the drop-down list. | |

## Agents sub-record
Add an agents sub-record for the main entry person or organization (usually the author) of the work. Remember to include the appropriate relator term. Create an [agents sub-record](https://github.com/smith-special-collections/sc-documentation/wiki/Agent-link-sub-records) for persons or organizations not present in ArchivesSpace. 

## Related accessions sub-record
This section is used to link the individual bibliographic records to the existing accession lot level accession record. 

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Total price | Price of item purchased. | $200.00 |
| Total price | Price of item purchased. | $200.00 |
| Total price | Price of item purchased. | $200.00 |

## Payment summary sub-record
This section is only used to track purchased books in the MRBC. 

| Field | Description | Example |
| ------------- | ------------- | ------------- |
| Total price | Price of item purchased. | $200.00 |
| Payment date | Date item was billed. | 2018-10-16 |
| Fund code | Use the drop-down list to select the fund used for purchasing the item. If the general fund was used, leave this field blank. | |
| Authorizer | Include the name of the curator who purchased the item for the MRBC. | |

***

