# Page Table of Contents
[What is spawning a resource record?](#what-is-spawning-a-resource-record)
[Mapping of Accession to Spawned Resource Record Fields](#mapping-of-accession-to-spawned-resource-record-fields)
[Spawn](#spawn)

# What is spawning a resource record?
A new resource record can be spawned from an accession record, whereby some of the description in the accession record is transferred into the newly created resource record. A single accession record can spawn two or more Resource records, provided each spawned resource has a unique identifier. An example of this is an accession, which might be be separated into multiple subject collections. 

Any edits to the spawned resource record do not change the accession record from which it came. Additionally, information and linkages to subsequent accession records will need to be made manually.

# Mapping of Accession to Spawned Resource Record Fields
| Accession record field labels | Resource record field labels |
| ------------- | ------------- | 
| Identifier | _linked under Related Accessions_ |
| Title | Title |
| Resource type | Resource type |
| Publish | Publish |
| Content description | Scope and content note |
| Condition description | Physical description note |
| Dates sub-record | Dates sub-record |
| Extents sub-record | Extents sub-record |
| Rights sub-record | Rights sub-record |
| Subjects | Subjects |
| Agent links | Agent links |
| Title | Enter |
| Title | Enter |
| Title | Enter |

# Spawn
1. In the accession record from which you want to spawn a new resource record, choose Spawn from the record toolbar.

![accession-spawn](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/accession-spawn.png)

2. Choose the type of record to spawn. To spawn a resource record, choose Resource.

![resource-spawn-resource](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/resource-spawn-resource.png)

3. The new editable resource record, containing information from the accession record, will be opened. If you want to return to the accession record, from which the resource record was created, click the Return to Accession record link. If this link is clicked, the new resource record will not be saved. Also, this link is only available until the resource record is saved.

![resource-new-spawned](https://github.com/smith-special-collections/sc-documentation/blob/master/aspace-manual-images/resource-new-spawned.png)