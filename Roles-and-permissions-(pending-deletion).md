User permissions in ArchivesSpace are managed independently for each repository. Permissions are additive, that is, if someone is included in two different groups, they will be given the union group of permissions for both groups.

Removing a user from all groups will remove all of their permissions in the system, while retaining a log of their past actions.

### Full staff permissions

Code: repository-managers
Roles: Intended for advanced ArchivesSpace users who have a need to manage users or other under-the-hood aspects of ArchivesSpace. 

Permissions: 
* All

### Limited staff permissions

Code: limited_staff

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

Code: view-records

Permissions:
* view the records in this repository

### Student workers in Tech Services
Description: Use for student workers who will be doing data entry in ArchivesSpace. Does not allow to create new subjects or agents, or do any transfers.

Permissions:
* Create/update accessions in this repository
* Create/update resources in this repository
* Create/update digital objects in this repository
* Delete the major record types in this repository
* View records in this repository
* Create/update top container records
* create/update assessment records



