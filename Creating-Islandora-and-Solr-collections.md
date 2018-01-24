# Page Table of Contents

- [Smith College collections hierarchy and PIDs](#smith-college-collections-hierarchy-and-pids)
  - [Collections hierarchy](#collections-hierarchy)
  - [Collection identifiers](#collection-identifiers)

- [Creating an Islandora collection](#creating-an-islandora-collection)

# Smith College collections hierarchy and PIDs
A collection PID is composed of a namespace and an identifier. Each college has an official namespace:

Hampshire - hampshire:

Mount Holyoke - mtholyoke:

Smith - smith:

These namespaces will be prepended to all PIDS for objects/collections from each respective institution. 

The second half of a PID is an identifier. At each institution there are three levels of collection: the top level is a repository or parent collection; the second level is a child collection, or at Smith College, a repository’s unit; and the third level, which applies only to Smith College, is a child collection. Each of these repositories, units, and collections have been assigned an identifier (either a shortname or acronym). The PID is comprised of two identifiers, an acronym/shortname of a collection and the acronym/shortname of its immediate parent collection. These two identifiers are separated by a double dash (--). Using this convention, a second-level collection would have an identifier formatted as such:

_namespace: parent first-level collection--child second-level collection_

A third-level collection, following the same convention, would be formatted similarly:

_namespace: parent second-level collection--child third-level collection_

Examples of Smith PIDs may be found below, under the collection identifiers section below.

## Collections hierarchy

**Smith College Collections**

        |___Unique collection
                |___Object listing
        |___Unique collection
                |___Object listing


**Smith College Libraries**

        |___Collection
                |___Object listing


**Smith College Special Collections**

        |___College Archives
                |___Record Group 1
                        |___Object listing
                |___Record Group 2
                        |___Object listing

        |___Mortimer Rare Book Room
                |___Collection 1
                        |___Object listing
                |___Collection 2
                        |___Object listing
                |___Rare Books
                        |___Object listing

        |___Sophia Smith Collection
                |___Collection 1
                        |___Object listing
                |___Collection 2
                        |___Object listing

## Collection identifiers

### Top level
| Collection name | Identifier | PID example |
| ------------- | ------------- | ------------- |
| Smith College Collections | sc | smith:sc |
| Smith College Libraries | scl | smith:scl |
| Smith College Special Collections | scsc | smith:scsc |


### Second level
| Collection name | Identifier | PID example |
| ------------- | ------------- | ------------- |
| Smith College Archives | sca | smith:scsc--sca |
| Mortimer Rare Book Collection| mrbc | smith:scsc--mrbc |
| Sophia Smith Collection | ssc | smith:scsc--ssc |

(For Smith College and Smith College Libraries' collections, PIDs are to be determined.)

### Third level
All manuscript collections and record group will use their local manuscript and record group numbers as identifiers. Examples are given in the table below.

| Collection name | Identifier | PID example |
| ------------- | ------------- | ------------- |
| Helle collection of Plath family photographs | MS 273 | smith:mrbr--ms0273 |
| Record Group 80.02 Classes| RG 80.02 | smith:sca--rg80-02 |
| Nkenge Toure papers | MS 563 | smith:ssc--ms0563 |



# Creating an Islandora collection

[Description of Islandora collection here.]

1. On either the Compass [PROD](https://github.com/smith-special-collections/sc-documentation/wiki/Creating-Islandora-and-Solr-view-collections) or [DEV](https://github.com/smith-special-collections/sc-documentation/wiki/Creating-Islandora-and-Solr-view-collections) environment, log into Compass using your Shibboleth account.
  - _Note: DEV is most beneficial for testing ingest and ensuring, for example, that there are no errors in the objects’ affiliated metadata that would affect its accessibility on Compass. For those at MHC and Smith, to work in DEV, you must first log onto the Hampshire VPN._

IMG HERE
IMG HERE

2. Scroll to the footer menu, and select Islandora Repository. Once selected, you should be taken to the following URL: https://compass-dev.fivecolleges.edu/object/islandora:root (if on DEV) or https://compass.fivecolleges.edu/object/islandora:root (if on PROD).

IMG HERE

3. Choose a top-level collection from the silver folder icons. At this level, the collections correspond with the partner institution. For Smith, select Smith College, the URL for which will end with _smith:root_. 

IMG HERE

4. Continue to drill down into the Smith Special Collections folder and the specific Special Collections unit folder, within which you would like to add a child collection. Children collections represent collections and record groups managed by Special Collections, i.e. Katsi Cook papers, Record Group 80.02. Undergraduates. (_Note: Individual books and codices may live within the SC units' folders as objects or a collection designated as "rare books", etc. may be created._)

IMG HERE
IMG HERE

5. Once in the folder, select the Manage tab, underneath the navigation breadcrumbs. This will take you to the backend management dashboard.

IMG HERE

6. Select Add an Object to this Collection.

IMG HERE

7. On the first page of the object creation process, enter 