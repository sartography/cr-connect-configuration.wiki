### Business Requirements
- If a study involves an Imaging Procedure that is listed below, the Coordinator may insert the approved language for each selected procedure. 
- If the selected procedure used in the study follows the exact wording provided, the protocol and consent form will NOT need to be reviewed by the Radiation Safety Committee Subcommittee (HIRE - Human Investigations Involving Radiation Exposure).
- Include the selected procedures reviewed and confirmed exact wording provided in the study review submission to the IRB-HRS.
- All other language will need to be reviewed & approved.

### Protocol Builder Interface
This workflow is required when the _HIRE Standard Radiation Language_ document is on the PB Coversheet. 

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
This workflow is part of the **_Coversheet Documents_** workflow and will be required if the _HIRE Standard Radiation Language_ document is on the PB Coversheet.

### Workflow Description

The Coversheet Documents workflow starts by loading the IRB Documents.  The Standard Radiation Language workflow is one of the available options if the _HIRE Standard Radiation Language_ document is on the PB Coversheet and will follow the **Yes** flow arrow out of the _Standard Radiation Language required?_ Exclusive Gateway.  If the _HIRE Standard Radiation Language_ document is not on the PB Coversheet, the No flow arrow will be followed and the workflow will not be in shown as an option.

If in the PB Coversheet, a script task checks to see if the workflow was restarted and if so, the previously uploaded file is deleted.

Next the _Select Standard Radiation Language_ User Task allows the Coordinator to select from a group of CT and XRay procedures, as well as if Fluoroscopy,  Nuclear Medicine and Non-Ionizing Radiation studies will be included in the study.  Once the selections are made and the Coordinator clicks the Save button, a Word document with the approved language is generated and uploaded.  The Coordinator can then download it from the Document Pane, review and if necessary, select the completed workflow and adjust as needed.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/49e7fc73-8439-4c1c-a925-bddfee0c2d34)

### Documents
The Ionizing Radiation Consents document is produced from this workflow and automatically uploaded.