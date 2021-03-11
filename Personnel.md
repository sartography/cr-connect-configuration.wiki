### Business Requirements
- Within the Personnel entered in PB and pulled into CRC2, the Principal Investigator and Department Chair must be included
- All Personnel entered in PB will be presented to the Coordinator, who will set whether they...
  - Should have full access to the study in CRC2
  - Should receive email notifications
- The Coordinator should be able to confirm that the Department Chair's department is the Responsible Organization for the study and if not, either change the Department Chair to the Chair of the correct department or correct the incorrect School and/or Department.

### Protocol Builder Interface
This workflow pulls all personnel information from PB using study_info('investigators'). 

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
| State | Condition |
|-------|-----------|
| Required | PI and Department Chair have been specified in PB |
| Disabled | PI and/or Department Chair have not been specified in PB |

### Workflow Description


### Documents
No documents are produced from this workflow.