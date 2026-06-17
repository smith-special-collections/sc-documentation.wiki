### Each accessioned item in FOLIO will need 3 records: an Instance record, a Holdings record, and an Item record. Follow the instructions below to create these.

1. Log in to FOLIO.
1. Go to the [Inventory App](https://fivecolleges.folio.ebsco.com/inventory).
1. Check to see whether Smith College Special Collections already holds the title using a Title search.  Make sure “Instance” is selected and “Keyword (title, etc)” is chosen from the drop-down menu.  Enter your title in the search field.  Under “Effective location (item),” search “sc” and select “SC Rare Book Collection.”  If the title exists, skip to step 12. If not, continue on to step 4.  If there is an existing record that is NOT Smith College Special Collections, create a new record.  DO NOT add an item to the existing record.

<p align="center">
<img width="199" height="388" alt="Screenshot 2026-06-10 at 3 10 30 PM" src="https://github.com/user-attachments/assets/53e67dbf-e03f-4928-8863-b834dc10ec2f" />
</p>

4. In the Inventory App, search for “Template” and filter by “Staff suppress” = yes.

<p align="center">
<img width="194" height="342" alt="Screenshot 2026-06-10 at 3 13 49 PM" src="https://github.com/user-attachments/assets/1d50789d-80ac-4acc-a9ee-83a1a8c2319b" />
</p>

5. Choose the record “SC TEMPLATE FOR SPECIAL COLLECTIONS BOOKS.”

<p align="center">
<img width="404" height="54" alt="Screenshot 2026-06-10 at 3 14 23 PM" src="https://github.com/user-attachments/assets/7b8b99f7-da13-4a86-bf4f-4e969187e6bb" />
</p>

6. Click Actions → Derive new MARC bibliographic record. (Note that although the template is suppressed, the record you derive will not be.)

<p align="center">
<img width="313" height="211" alt="Screenshot 2026-06-10 at 3 14 43 PM" src="https://github.com/user-attachments/assets/62bad278-92c3-48fc-93ab-61e020c34b0c" />
</p>

7. If the record in the [MRBC Acquisitions Airtable base](https://airtable.com/invite/l?inviteId=invY7e8HkkGgp8NVj&inviteToken=69dc1f568c19f0199d2e9e84d4c69b9900430d54d24a53fd52a097d654ee3168&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts) has an OCLC number in the “OCLC number/other useful info” field, only replace the text in field 541 in the subfields c, a, d, and e as appropriate.  (For student workers, this is usually the only field you will fill in in the Instance record.). Click "Save & Close."

<p align="center">
<img width="631" height="49" alt="Screenshot 2026-06-10 at 3 15 04 PM" src="https://github.com/user-attachments/assets/5d66f9c3-4d2d-4cec-b16a-b167a7e495cc" />
</p>

8. Before entering the OCLC number, check it in [Worldcat](https://smithlibraries.on.worldcat.org/advancedsearch) to be sure that it is for the correct book.  If the number yields a number of results, add “AND [author’s last name]” to your search and it should come up.  If the book title, author, and publication date match the item in hand, proceed to step 9.  If they do not, bring this to the attention of the Accessioning Archivist.

1. Select “Overlay source bibliographic record” from the Actions menu and enter the OCLC number in the “Enter the OCLC Worldcat identifier” field and press “Import.”  Proceed to step 12.

<p align="center">
<img width="564" height="207" alt="Screenshot 2026-06-10 at 3 15 30 PM" src="https://github.com/user-attachments/assets/7e2b086c-901c-4bc3-b7b8-39057c942b4d" />
</p>

10. For records in the [MRBC Acquisitions Airtable base](https://airtable.com/invite/l?inviteId=invY7e8HkkGgp8NVj&inviteToken=69dc1f568c19f0199d2e9e84d4c69b9900430d54d24a53fd52a097d654ee3168&utm_medium=email&utm_source=product_team&utm_content=transactional-alerts) that do not have an OCLC number, fill in the information in the following fields:
    * 008: Change the xxxx in Start date to the date of publication
    * 100: Replace the text with the actual author
    * 245: Replace the text with the title of the book.
    * 264: Replace the Date part in the subfield c with the date of publication you put in the 008
    * 300: Replace [#] with the number of volumes
    * 541: Replace the text in the subfields c, a, d, and e as appropriate.

    * Save & Close.

1. The new record *should* pop up in the Inventory record editor.

1. Add holdings

* On the new record you just created, click Add holdings.

<p align="center">
<img width="400" height="139" alt="Screenshot 2026-06-10 at 3 16 06 PM" src="https://github.com/user-attachments/assets/65c604c8-9e22-4e05-a0e5-704c845203f8" />
</p>

* In “Location” section
    * “Permanent” should be one of the following, as appropriate:
        * SC Rare Book Collection (SRBC)
        * SC College Archives (SCA)
        * SC Rare Book Collection Reference (SCBCR)
        * SC Sophia Smith Collection (SCSSC)
        * SC Special Collections browsing (SPBRO)
    * Type in the acronyms in parentheses above to find the correct repository.  The example below is for MRBC items or SC Rare Book Collection (SRBC).

<p align="center">
<img width="471" height="176" alt="Screenshot 2026-06-10 at 3 20 09 PM" src="https://github.com/user-attachments/assets/959a23d7-93b9-4497-9afa-e6b7f3d3e283" />
</p>

* Under “Holdings call number”
    * “Call number type” should be Other scheme
    * “Call number prefix” should be “Accession number”
    * “Call number” should be the actual Accession number

<p align="center">
<img width="720" height="159" alt="Screenshot 2026-06-10 at 3 20 39 PM" src="https://github.com/user-attachments/assets/af1d1120-f468-46ab-a94d-a40c344a1518" />
</p>

* Under “Holdings notes” add a note with the type “Provenance.” Put the ArchivesSpace URI of the donor or vendor in the Note field, and check the “Staff Only” box. If the donor/vendor does not already exist in ASpace, add it (or let the Accessioning Archivist know that it needs to be added).

<p align="center">
<img width="667" height="263" alt="Screenshot 2026-06-10 at 3 21 51 PM" src="https://github.com/user-attachments/assets/da78c176-4468-438d-8cfc-e674ffa2eb6d" />
</p>

* All other fields can be left blank.
* Click Save and close.

13. Add item
    * Click “Add item” next to holdings.

<p align="center">
<img width="418" height="208" alt="Screenshot 2026-06-10 at 3 22 17 PM" src="https://github.com/user-attachments/assets/331c7425-8fd8-497a-8199-e2db8706efaf" />
</p>

* If we have multiple copies of the same volume, you’ll need to add 2 items, each with its own barcode.
    * Under “Administrative data”
        * In Accession number field, put the accession number.

<p align="center">
<img width="630" height="100" alt="Screenshot 2026-06-10 at 3 22 41 PM" src="https://github.com/user-attachments/assets/46bd1e0a-0e26-4359-86d8-2d77738bc071" />
</p>

* Under “Item data”
    * In Material type field, select Book from the drop-down menu.

<p align="center">
<img width="224" height="174" alt="Screenshot 2026-06-10 at 3 23 02 PM" src="https://github.com/user-attachments/assets/a024a9ae-64fd-4885-ac98-511aec2f4e97" />
</p>


* In Permanent loan type field, select Non-circulating from the drop-down menu.

<p align="center">
<img width="190" height="335" alt="Screenshot 2026-06-10 at 3 23 37 PM" src="https://github.com/user-attachments/assets/73940865-ea87-4301-8c75-184ba80aedb2" />
</p>

* Save & close the record.

14. Click back into the item record by clicking on the carat left of the Holdings information to see the item.  Click on “No barcode” to access the item record and choose “Edit” from the “Actions” menu.

    * Click on “Add administrative note” in the “Administrative data” section and add the location of the item once shelved in the Cube.  Click “Save & close.”

<p align="center">
<img width="319" height="165" alt="Screenshot 2026-06-10 at 3 23 56 PM" src="https://github.com/user-attachments/assets/485dbc33-0410-47d9-bfe5-0e41ade5e81d" />
</p>
