# Page Table of Contents
[Create](#create)

[Edit](#edit)

[Suppress and Unsuppress](#suppress-and-unsuppress)

[Delete](#delete)

[Fields](#fields)

# Create
Digital object records must be created within the accession, resource, or archival object component record to which it is associated. While they can be created from the Create list on the homepage toolbar, there is not a means to easily affiliate and link the digital object record to an accession, resource, or archival object component record, as well as provide context about the digital object.

1. Enter the accession, resource, or archival object component record that you would like to add a digital object record instance to. Open it in edit mode.

2. Go to the Instances sub-record.

3. Select Add Digital Object on the top right of the sub-record section.

![digital-object-add-instance](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-add-instance.png)

4. In the container instance, select the arrow on the Digital Object field.

5. Then select Create. An empty digital object record will open in a pop-up window.

![digital-object-record-template](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-record-template.png)

6. Enter data in the mandatory fields to create top container record.

7. Click Create and Link to Digital Object. If any required information is missing, you will be prompted to enter the information, in order to save the record.

# Edit

1. Open the accession, resource, or archival object record with the top container record you would like to edit. Navigate to the Instances sub-record.

2. Click on the digital object record in blue. Select View. This will take you to the digital object record page.

![digital-object-record-view](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-record-view.png)

3. Select Edit to edit the digital object record.

![digital-object-record-edit](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-record-edit.png)

4. Add or update information in the digital object record.

5. Click Save Digital Object.

# Suppress and Unsuppress
Only staff with permission to suppress records have the ability to do so. Suppressing records does not remove the record from ArchivesSpace, but it makes accessible and viewable only to staff with permission to view and edit suppressed records. Suppressed records exist as evidence or references when materials or records are transferred, merged, or deaccessioned. Suppressed records may unsuppressed, at which point they will be made accessible and viewable by staff.

1. Open the accession, resource, or archival object record with the digital object record you would like to edit. Navigate to the Instances sub-record.

2. Click on the digital object record in blue. Select View to go to the digital object record page.

3. _**To suppress the record:**_ On the record toolbar, select the button Suppress. You will be asked to confirm the suppression of the record. Select Suppress.

![digital-object-suppress](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-suppress.png)

![digital-object-suppress-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-suppress-confirm.png)

4. _**To unsuppress the record:**_ On the record toolbar, select the button Unsuppress. You will be asked to confirm the unsuppression of the record. Select Unsuppress.

![digital-object-unsuppress](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-unsuppress.png)

![digital-object-unsuppress-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-unsuppress-confirm.png)

# Delete
Only staff with permission to delete records have the ability to do so. Deleted records are permanently removed from the database. 

1. Open the accession, resource, or archival object record with the digital object record you would like to edit. Navigate to the Instances sub-record.

2. Click on the digital object record in blue. Select View to go to the digital object record page.

3. On the top right of the digital object record page, select Delete. You will be asked to confirm the deletion of the record. Select Delete.

![digital-object-delete](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-delete.png)

![digital-object-delete-confirm](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/digital-object-delete-confirm.png)

# Fields

## Basic information sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| Title | The title of the digital object record should carry over the title of the archival object record to which it is attached. | Kate Pearson interview with Jodi Schmidt (title for archival object and digital object records) | Y |
| Identifier | Enter an identifier that uniquely identifies the digital object as a whole. | smith_ca_80-07_b3036_f019_002 | N |

## File versions sub-record

| Field | Description | Example | PUI* |
| ------------- | ------------- | ------------- | ------------- |
| File URI | Enter an identifier for the digital object that is accessible on the web or in a file directory. | https://compass.fivecolleges.edu/object/smith:731 | Y |

*PUI = public user interface