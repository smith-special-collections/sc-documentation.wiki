# DISCONTINUED

Follow these steps to set up oXygen to transform EAD files for upload to Asteria.

1. Download the latest version of the XSL file [from Github](https://github.com/smith-special-collections/aspace-to-asteria). Save it to your local computer somewhere you can find it, but also somewhere you won't want to move it from later.

2. Create a global transformation scenario in oXygen using aspace-to-asteria.xsl
* In the Transformation window on the right side of the screen, click on the plus sign and select "XML transformation with XSLT"
![opening new scenario dialog](https://github.com/smith-special-collections/sc-documentation/blob/master/finding-aid-publication-images/opening-scenario-dialogue.png)
* In the "New scenario" window that pops up, choose the following settings on the XSLT tab:
  * Give it a name like "ASpace-to-Asteria"
  * Under Storage, select "Global Options"
  * XML URL should be ${currentFileURL}
  * For XSL URL, click on the small folder icon and browse to the location where you saved aspace-to-asteria.xsl
  * For Transformer, select Saxon-PE
![New Scenario Settings](https://github.com/smith-special-collections/sc-documentation/blob/master/finding-aid-publication-images/New-scenario-settings.png)
* Click on the "Output" tab, and make sure it has the following settings
 * Select "Prompt for file"
 * Unselect any "Open in ..." options
![Output settings](https://github.com/smith-special-collections/sc-documentation/blob/master/finding-aid-publication-images/output-scenario-settings.png)
* Click on "OK"

3. To verify that your scenario is saved, or to change its settings, click on the Cog-shaped settings icon in the Transformation window and select "Show all scenarios." Your newly-created scenario should be at the top under Global Scenarios. If you ever lose the Scenario window, you can re-open it by going to Window > Show View > Transformation Scenarios.