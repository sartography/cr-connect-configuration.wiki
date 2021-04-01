### Business Requirements
- Each study will have only one final protocol uploaded
  - When sent to the IRB, it will be placed in the _Study<>Protocol<>Document_ IRB Online bucket
  - Subsequent uploads will replace the previous copy
- If UVA is the IRB of record, as indicated by the absence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet......
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Study<>Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the _Study<>Application<>Document_ IRB Online bucket
    - Subsequent uploads will replace the previous copy
- If UVA is **not** the IRB of record, as indicated by the presence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet...
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Study Protocol Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Application_ IRB Online bucket
    - Subsequent uploads will replace the previous copy
  - Each study will have only one final UVA IRB of record Non UVA IRB Approval - Initial and Last Continuation uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Continuation Approval Non-UVA IRB_ IRB Online bucket
    - Subsequent uploads will replace the previous copy
  - If a Reliance Agreement is required, as indicated by the presence of the _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ document on the PB coversheet
    - Each study will have only one final _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ uploaded
      - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Reliance Agreement Request Form_ bucket
      - Subsequent uploads will replace the previous copy

### Protocol Builder Interface
This workflow rely on PB coversheet displaying or not displaying the following documents:
- _Non UVA IRB Approval - Initial and Last Continuation_
  - If on the PB Coversheet, indicates that UVA-HSR is not the IRB of record
  - If not on the PB Coversheet, indicates that UVA-HSR is the IRB of record
- _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_
  - If on the PB Coversheet, indicates that an _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_ is required.
  - If not on the PB Coversheet, indicates that an _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_ is not required.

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