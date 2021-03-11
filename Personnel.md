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
The workflow starts by running the _**Load PB Personnel**_ script which pulls all personnel entered in PB and loads their LDAP information.  Based on the role entered in PB, each personnel is place in one of the following groups:
- Primary Investigator (group)
  - Principal Investigator - PI (PB role - PB role code)
- Department Chair
  - Department Chair - DEPT_CH
- Primary Coordinators
  - Study Coordinator I - SC_I
  - Study Coordinator II - SC_II
  - IRB Coordinator - IRBC
- Sub-Investigator
  - Sub-Investigator - SI
- Additional Personnel
  -- Additional Coordinators - AS_C
  -- Department Contact - DC

The workflow then confirms that a Principal Investigator and Department Chair were available in the PB Personnel, and that both have valid Computing IDs.  If any of these cases is false, a message that these are required and must be address is presented and the workflow is terminated until that time.

The workflow then checks to see if any of the other Computing IDs are invalid, and if so, lets the Coordinator know and give them the option to correct if needed before proceeding.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/482dfa5c-be8c-4745-9060-b597f102030b)

The next section of the workflow runs the PI and Dept. Chair LDAP E0 information through a script and parses out the School and Department abbreviations.  These abbreviations are then passed through respective decision tables to obtain the full name of the School and Department.  This information is then assigned to variables for later use.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/86f1fcfb-2bde-4bdc-9469-ed8a8bbd4b09)

The next section of the workflow then displays the School and Department information for the Dept. Chair and confirms if this is the Study's Responsible Organization.  If not, the Coordinator is prompted to correct this information.  If so, or after correcting the information, the Responsible Organization School and Department are stored in study datastores for future use.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/0b4b4ac8-44eb-45e5-8ed4-99ed3093d761)

### Documents
No documents are produced from this workflow.