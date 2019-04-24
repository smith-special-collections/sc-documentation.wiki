# Importing Data [IN PROGRESS]

## Word Inventories with Tables
Some Word inventories have data already in tables. This makes working with the data much easier.
1. Copy entire table and paste into blank Excel workbook.
2. Save workbook in desired location
3. Launch OpenRefine
4. Select Browse...
5. Select file
6. Click Next
7. Uncheck the boxes labeled "Parse next" and "Store blank rows."
8. Select Create Project on the top right

## Word Inventories without Tables
Most SSC accession inventories were created in Word without tables. These require some preparation before we can import them into OpenRefine.

First we need to remove as many of the extra tabs as possible.
1. Click on "Replace"
2. Enter `^t^t^t^t` in the first box
3. Click "Replace All"
4. Delete one of the '^t'
5. Click "Replace All"

Now, staying in find and replace, let's get rid of the text that repeats on each page.
1. Copy and paste the collection name into the first box
2. Click "Replace All"
3. Copy and paste the accession number into the first box
4. Click "Replace All"
5. Copy and paste the line with the received by date into the first box
6. Click "Replace All"
7. Enter `BOX LIST` into the first box
8. Click "Replace All"
9. Enter `Box^tFolder` into the first box
10. Click "Replace All"
11. Enter `No.^tNo.` into the first box
12. Click "Replace All"
If steps 9-12 don't work, try adding a space before the ^

Word files contain a lot of extra encoding, so save it as plain text:
1. Click on File > Save As
2. Select desired location
3. Select "Plain Text" under Save as type
4. Click Save
5. Click OK

Now that it's plain text, we want to try and make the formatting consistent.
1. Open text file
2. Click Edit > Replace
3. In "Find what:" press the spacebar 6 times
4. Copy a tab "character" from the text and paste in the "Replace with:" field (you have to copy and paste it, because pressing the tab key moves to the next field)
5. Click File > Save

Now we can load it into OpenRefine using the following steps:
1. Launch OpenRefine
2. Select Browse...
3. Select file
4. Click Next
5. Under "Parse data as" click on "CSV / TSV / separator-based files"
6. Uncheck the boxes labeled "Parse next" and "Store blank rows."
7. Select Create Project on the top right