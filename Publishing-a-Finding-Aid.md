Our unit goal is to implement the [ArchivesSpace Public User Interface](http://public.archivesspace.org/) in early 2020. Until then, we will continue to publish finding aids on [Asteria](https://asteria.fivecolleges.edu/). We may be able to [automate this process](https://github.com/hudmol/archivesspace_export_service) to some extent in the near future, but for the moment it is a manual process consisting of the following steps:

1. EAD exported from ArchivesSpace
2. EAD converted to a version that works in Asteria in oXygen
3. EAD uploaded to Asteria using FTP
4. Finding aid display and indexing QC'd by human, errors identified and corrected
5. EAD added to GitHub repository for version control

Once staff are trained on and comfortable with this process, it should take less than 5 minutes to complete, but attention must be paid that it is done accurately and completely.

### Step 1: Export EAD
While in Edit mode for a collection-level resource record in ArchivesSpace, click on "Export" then mouse down to highlight "Download EAD" and options will appear. Uncheck and check boxes so that **only** "Use numbered <c> tags" is checked, then click on "Download EAD." 

![Download EAD menu](https://github.com/smith-special-collections/sc-documentation/blob/master/finding-aid-publication-images/download-ead.png)

The EAD file should download automatically, with an automatically generated file name that includes the collection number and a time/date stamp
> Example: SSC.MS.00483_20180131_210521_UTC__ead.xml

### Step 2: Convert EAD
In oXygen, open the .xml file you just downloaded from ArchivesSpace. 

In the "Transformation scenarios" window, under "Project," check the box next to the name of [the scenario you set up](https://github.com/smith-special-collections/sc-documentation/wiki/Setting-up-oXygen) and then press the button that looks like a red "play" button in a circle. 

![applying a scenario](https://github.com/smith-special-collections/sc-documentation/blob/master/finding-aid-publication-images/applying-scenario.png)

Save the file in your local GitHub folder at GitHub > smith-sc-eads > eads

Give the a file name consisting of its [Asteria number](https://github.com/smith-special-collections/sc-documentation/wiki/Asteria-numbers) followed by ".xml"

### Step 3: Upload EAD to Asteria

### Step 4: Check finding aid display and indexing

### Step 5: Upload EAD to GitHub repository