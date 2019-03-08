User permissions in ArchivesSpace are managed independently for each repository.


### Inactive users
Description: When a user is no longer actively working with ArchivesSpace, move them to this group in order to retain information about their past actions while removing their ability to make changes.

Permissions:
* None

### Full staff permissions

Code: repository-managers
Roles: Intended for advanced ArchivesSpace users who have a need to manage users or other under-the-hood aspects of ArchivesSpace. 

Permissions: 
* All

# Limited staff permissions
Description: Allows staff to see all unsuppressed records, and have CRUD permissions on most record types. Does not grant repository management or user management, nor the ability to manage vocabulary records.

Permissions:
* create and run a background job
* cancel a background job
* create/update accessions in this repository
* create/update resources in this repository
* create/update digital objects in this repository
* create/update event records in this repository
* delete event records in this repository
* delete the major record types in this repository
* view the records in this repository
* create/update classifications and classification terms
* delete classifications and classification terms
* initiate import jobs
* cancel an import job
* create/update/delete subject records
* create/update/delete agent records
* merge agent/subject records
* merge the major record types in this repository
* manage RDE templates
* create/update top container records
* delete/bulk update top container records
* create/update/delete container profile records
* create/update assessment records
* delete assessment records

### Read only

Permissions:
* view the records in this repository

### Student workers in Tech Services
Description: Use for student workers who will be doing data entry in ArchivesSpace. Does not allow any deletes, does not allow to create new subjects or agents, or do any transfers.

Permissions:
* Create/update accessions in this repository
* Create/update resources in this repository
* Create/update digital objects in this repository
* View records in this repository
* Create/update top container records
* create/update assessment records



