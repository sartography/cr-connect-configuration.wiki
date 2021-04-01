### Business Requirements
- Each study will have only one final protocol uploaded
  - When sent to the IRB, it will be placed in the _Study<>Protocol<>Document_ IRB Online bucket.
  - Subsequent uploads will replace the previous copy-
- If UVA is the IRB of record, as indicated by the absence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet......
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Study<>Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - Each study will have only one final UVA IRB of record Application uploaded
    - The Application Type should be selected from the following list:
      - Protocol Information Form for HUD
      - Request for Medical Records
      - Determination for Non-Human Subject Research
      - Determination for Non-UVA Agent
      - Exempt Application
      - Non-engaged Application
      - Expedited Application
      - Full Board Application
    - When sent to the IRB, it will be placed in the _Study<>Application<>Document_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - If one or more non-UVA Institutional Approvals are required, as indicated by the presence of the _IRB Approval or Letter of Approval from Administration: Study Conducted at non- UVA Facilities_ document on the PB coversheet.
    - Each study will have only one final _IRB Approval or Letter of Approval from Administration: Study Conducted at non- UVA Facilities_ uploaded for each non-UVA facility used in the study.
      - When sent to the IRB, it will be placed in the _Ancillary Document<>Non-UVA Institutional Approval_ bucket
      - Multiple uploads should be allowed and file removal will be manual.

    
- If UVA is **not** the IRB of record, as indicated by the presence of the _Non UVA IRB Approval - Initial and Last Continuation_ document on the PB Cover Sheet...
  - Each study will have only one final UVA IRB of record Coversheet uploaded
    - When sent to the IRB, it will be placed in the _Non-UVAIRB<>Study Protocol Coversheet_ IRB Online bucket
    - Subsequent uploads will replace the previous copy.
  - Each study will have only one final UVA IRB of record Application uploaded
    - The Application Type should be set to: Non-UVA IRB Application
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
The workflow starts by executing the _**Load Data**_ Script Task which executes the study_info('documents') IRB API call to determine the state of PB Coversheet documents.  If _Non UVA IRB Approval - Initial and Last Continuation_ is not required, the variable `isUVA_IRBofRec` is set as True.  If the document is required, `isUVA_IRBofRec` is set as False.  The status of the _IRB Reliance Agreement Request Form- IRB-HSR Not IRB of Record_ document is checked and if required, `isRelianceAgreement` is set as True and if not required, it is set as False.  The status of the _IRB Approval or Letter of Approval from Administration: Study Conducted at non- UVA Facilities_ document is checked and if required, `isNonUVA_Facilities` is set as True and if not required, it is set as False.

The _**Upload Protocol**_ User Task is next executed which allows the Coordinator to upload a single Protocol document file which is placed in the _Study<>Protocol<>Document_ IRB Online bucket.  The Coordinator is also prompted to enter the Protocol version date and owner ID.  When saved, the Protocol document appears in the Document Pane under the Study section.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/71502eeb-8ae8-4c9a-b7b6-c097792c4909)

The workflow next uses `isUVA_IRBofRec` to determine which flow to follow coming out of the _Is UVA IRB of record?_ Exclusive Gateway.  If `isUVA_IRBofRec` is True, the workflow continues on the lower, default flow to a Parallel Gateway encasing the _**Upload UVA Coversheet**_ User Task and _**Upload UVA Application**_ User Task.  The _**Upload UVA Application**_ User Task will allow the Coordinator to select the appropriate Application type which are loaded from the IRB_HSR_Application_type.xls spreadsheet.  The _**Upload UVA Coversheet**_ User Task allows the Coordinator to upload the Coversheet document to the _Study<>Coversheet_ IRB Online bucket or the Application document to the _Study<>Application<>Document_ IRB Online bucket. As each of these tasks are saved, the document appears in the Document Pane under the Study section.

The workflow next encounters the _Are there non-UVA facilities?_ Exclusive Gateway where the `isNonUVA_Facilities` variable is evaluated and if False the workflow ends.  If True, the flow continues to the _Upload Non-UVA Institutional Approval_ User Task where the Coordinator can upload the _IRB Approval or Letter of Approval from Administration: Study Conducted at non- UVA Facilities_ document to the _Ancillary Document<>Non-UVA Institutional Approval_ IRB Online bucket.  Once saved, the document appears in the Document Pane under the Ancillary Document section and the workflow ends.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/ff577447-9479-43eb-9d21-e30b87ca76b9)

If `isUVA_IRBofRec` is False, the workflow continues to the upper flow to a Parallel Gateway encasing encasing the _**Upload non-UVA Coversheet**_ User Task, _**Upload non-UVA Application**_ User Task and _**Upload non-UVA Approval**_ User Task.  The _**Upload non-UVA Application**_ User Task sets the Application Task to: Non-UVA IRB Application.  The _**Upload non-UVA Coversheet**_ User Task allow the Coordinator to upload the Coversheet document to the _Non-UVA IRB<>Study Protocol Coversheet_ IRB Online bucket or the Application document to the _Non-UVA IRB<>Application_ IRB Online bucket or the Approval document to the _Non-UVA IRB<>Approval New Protocol Non-UVA IRB_ IRB Online bucket. As each of these tasks are saved, the documents appear in the Document Pane under the Non-UVA IRB section.  

The workflow next encounters the _Is a Reliance Agreement required?_ Exclusive Gateway where the `isRelianceAgreement` variable is evaluated and if False, the workflow ends.  If True, the flow continues to the _Upload Upload IRB Reliance Agreement Request Form_ User Task where the Coordinator can upload the _IRB Reliance Agreement Request Form: Non – UVA IRB as IRB of Record_ to the _Non-UVA IRB<>Reliance Agreement Request Form_ IRB Online bucket.  Once saved, the document appears in the Document Pane under the Non-UVA IRB section and the workflow ends.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/92f58692-f54f-408a-89e8-1f84a07c68e6)

### Documents
The following documents are uploaded to the indicated IRB Online buckets in this workflow:
<table>
  <tr><th rowspan=2>Document Name</th><th colspan=3>IRB Online Bucket</th></tr>
  <tr><th>Category 1</th><th>Category 2</th><th>Category 3</th></tr>
  <tr><td>Protocol</td><td>Study</td><td>Protocol</td><td>Document</td></tr>
  <tr><th colspan=4>If UVA-HSR is the IRB of record</th></tr>
  <tr><td>Protocol Coversheet</td><td>Study</td><td>Coversheet</td><td></td></tr>
  <tr><td>Application</td><td>Study</td><td>Application</td><td>Document</td></tr>
  <tr><th colspan=4>If UVA-HSR is the IRB of record and non-UVA Institutional Approval is required</th></tr>
  <tr><td>non-UVA Institutional Approval</td><td>Ancillary Document</td><td>Non-UVA Institutional Approval</td><td></td></tr>
  <tr><th colspan=4>If UVA-HSR is not the IRB of record</th></tr>
  <tr><td>Protocol Coversheet</td><td>Non-UVA IRB</td><td>Study Protocol Coversheet</td><td></td></tr>
  <tr><td>Application</td><td>Non-UVA IRB</td><td>Application</td><td></td></tr>
  <tr><td>Approval</td><td>Non-UVA IRB</td><td>Approval New Protocol Non-UVA IRB</td><td></td></tr>
  <tr><th colspan=4>If UVA-HSR is not the IRB of record and a Reliance agreement is required</th></tr>
  <tr><td>Reliance Agreement</td><td>Non-UVA IRB</td><td>Reliance Agreement Request Form</td><td></td></tr>
</table>