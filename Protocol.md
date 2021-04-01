### Business Requirements
- Each study will have only one final protocol uploaded
  - When sent to the IRB, it will be placed in the _Study<>Protocol<>Document_ IRB Online bucket.
  - Subsequent uploads will replace the previous copy-
- If UVA is the IRB of record, as indicated by the absence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet......
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Study<>Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the _Study<>Application<>Document_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
- If UVA is **not** the IRB of record, as indicated by the presence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet...
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Study Protocol Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - Each study will have only one final UVA IRB of record Application uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Application_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - Each study will have only one final UVA IRB of record Non UVA IRB Approval - Initial and Last Continuation uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Continuation Approval Non-UVA IRB_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - If a Reliance Agreement is required, as indicated by the presence of the _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ document on the PB coversheet
    - Each study will have only one final _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ uploaded
      - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Reliance Agreement Request Form_ bucket
      - Subsequent uploads will replace the previous copy.

### Protocol Builder Interface
This workflow rely on PB coversheet displaying or not displaying the following documents:
- _Non UVA IRB Approval - Initial and Last Continuation_
  - If on the PB Coversheet, indicates that UVA-HSR is not the IRB of record
  - If not on the PB Coversheet, indicates that UVA-HSR is the IRB of record
- _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_
  - If on the PB Coversheet, indicates that an _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_ is required.
  - If not on the PB Coversheet, indicates that an _IRB Reliance Agreement Request Form - IRB-HSR Not IRB of Record_ is not required.
The PB questions, details/target_column and documents/auxiliary_doc associated with this interface are:
![IRB of Record.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/03781d34-d3fe-43c0-8b98-c091395d19e6)

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
|   State  | Condition |
|----------|:---------:|
| required | Always    |

### Workflow Description
The workflow starts by executing the _**Load Data**_ Script Task which executes the study_info('documents') IRB API call to determine the state of PB Coversheet documents.  If _Non UVA IRB Approval - Initial and Last Continuation_ is not required, the variable `isUVA_IRBofRec` is set as True.  If the document is required, `isUVA_IRBofRec` is set as False.  The status of the _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ document is also checked and if required, `isRelianceAgreement` is set as True and if not required, it is set as False.  The _**Upload Protocol**_ User Task is next executed which allows the Coordinator to upload a single Protocol document file which is placed in the _Study<>Protocol<>Document_ IRB Online bucket.  The Coordinator is also prompted to enter the Protocol version date and owner ID.

### Documents
The following documents are uploaded in this workflow: