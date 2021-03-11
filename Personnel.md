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
The workflow starts by running the _**Load PB Personnel**_ script which pulls all personnel entered in PB and loads their LDAP information.  Based on the role entered in PB, each personnel is place in one of the following groups"
- Primary Investigator (group)
  - Principal Investigator - PI (PB role - PB role code)
- Department Chair
  - Department Chair - DEPT_CH
- Primary Coordinators
  - Study Coordinator I - SC_I
  - Study Coordinator II - SC_II
  - IRB Coordinator - IRBC
- Additional Coordinators
  - Additional Coordinators - AS_C
- Sub-Investigator
  - Sub-Investigator - SI
- Additional Personnel
  -- SCI
  -- Department Contact - DC
![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/482dfa5c-be8c-4745-9060-b597f102030b)

### Documents
No documents are produced from this workflow.