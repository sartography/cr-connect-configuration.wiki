### Business Requirements
- One IDE with one Holder shall be required for a study when the IRB PB Coversheet requires an IDE.

### Protocol Builder Interface
If the Coordinator specify in PB an Investigational Device is used in the study, the IRB API Details variable IS_IDE is set to 1 (true). If true, PB provides a field to enter the IDE #, if available, in the IRB API Details variable IDE. The Coordinator is also asked if the device was developed at UVA, and if so, the IRB API Details variable IS_UVA_IDE is set to 1 (true).

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
|   State  | Condition |
|:--------:|-----------|
| required | IRB API Details variable IS_IDE is 1 |
|  hidden  | IRB API Details variable IS_IDE is 0 or Null |

### Workflow Description

### Documents
No documents are produced from this workflow.