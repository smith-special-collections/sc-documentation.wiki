Our unit goal is to implement the [ArchivesSpace Public User Interface](http://public.archivesspace.org/) in early 2020. Until then, we will continue to publish finding aids on [Asteria](https://asteria.fivecolleges.edu/). We may be able to [automate this process](https://github.com/hudmol/archivesspace_export_service) to some extent in the near future, but for the moment it is a manual process consisting of the following steps:

1. EAD exported from ArchivesSpace
2. EAD converted to a version that works in Asteria in oXygen
3. EAD uploaded to Asteria using FTP
4. Finding aid display and indexing QC'd by human, errors identified and corrected
5. EAD added to GitHub repository for version control

Once staff are trained on and comfortable with this process, it should take less than 5 minutes to complete, but attention must be paid that it is done accurately and completely.

### Step 1: Export EAD
From within a collection-level resource record in ArchivesSpace, click on "Export" then mouse down to highlight "Download EAD" and options will appear. Uncheck and check boxes so that **only** "Use numbered <c> tags" is checked, then click on "Download EAD." 

The EAD file should download automatically, with an automatically generated file name that includes the collection number and a time/date stamp
> Example: SSC.MS.00483_20180131_210521_UTC__ead.xml

### Step 2: Convert EAD
Open oXygen, and check that smith-aspace-to-asteria-project.xpr project is loaded. Open the .xml file you just downloaded from ArchivesSpace. In the "Transformation scenarios" window, under "Project," check the box next to "ASpaceEAD-to-AsteriaEAD" and then press the button that looks like a red "play" button in a circle (apply transformation scenarios". The converted EAD will open as a new file in oXygen.

Save the file with a file name consisting of its Asteria number followed by ".xml"

Note that the finding aid's Asteria number is different from the collection number. Asteria numbers consist of a prefix indicating the collection (manosca for Smith College Archives, mnsss for Sophia Smith Collection, or manoscr for Mortimer Rare Book Collection) followed by a 1-to-3 digit number.

If you are updating a finding aid that has already been published on Asteria, you can find its Asteria number by looking at the URL while viewing the finding aid. The Asteria number is the alphanumeric combination immediately following the last slash (/) before .html in the URL. 
> Example: for the finding aid https://asteria.fivecolleges.edu/findaids/smitharchives/manosca46_main.html, the Asteria number is "manosca46".

If you are uploading a finding aid that has never before been published on Asteria, you will have to determine the next available Asteria number manually. A reliable way to do this is to look at the current directory in your FTP client (see below) to ascertain the highest current number. Note that because leading 0's are not used in this naming schema, you will have to check carefully. **Do not re-use Asteria numbers for collections that have been deaccessioned, or otherwise removed.**

### Step 3: Upload EAD to Asteria

### Step 4: Check finding aid display and indexing

### Step 5: Upload EAD to GitHub repository