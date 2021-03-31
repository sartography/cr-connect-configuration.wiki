### Business Requirements
- Each study will have only one final protocol uploaded
  - When sent to the IRB, it will be placed in the Study_Protocol_Document IRB Online bucket
  - Subsequent uploads will replace the previous copy
- If UVA is the IRB of record, as indicated by the absence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet......
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the Study_Coversheet IRB Online bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the Study_Application_Document IRB Online bucket
    - Subsequent uploads will replace the previous copy
- If UVA is **not** the IRB of record, as indicated by the presence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet...
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB_Study Protocol Coversheet_ bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB_Application_ bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Non UVA IRB Approval - Initial and Last Continuation uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB_Continuation Approval Non-UVA IRB_ bucket
    - Subsequent uploads will replace the previous copy
  - If a Reliance Agreement is required, as indicated by the presence of the _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ document on the PB coversheet
    - Each study will have only one final _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ uploaded
      - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Reliance Agreement Request Form_ bucket
      - Subsequent uploads will replace the previous copy
### Protocol Builder Interface
This workflow does not rely on data from PB. 

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
|   State  | Condition |
|----------|:---------:|
| required | Always    |

### Workflow Description
The workflow allows the Coordinator to upload a single file.

### Documents
No documents are produced from this workflow.