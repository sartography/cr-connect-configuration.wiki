### Protocol Builder Interface
This workflow checks the PB study_info("documents") endpoint to see if Package Inserts and/or Investigator Brochure is a required document, i.e., found on the study cover sheet.

### CRC1 Stats
This workflow does not have any CRC1 stats.

### Study Dashboard Menu Dependencies
|   State  | Condition |
|----------|-----------|
| required | Package Inserts and/or Investigator Brochure are required |
| optional | Package Inserts and Investigator Brochure are not required |

### Workflow Description
This workflow allows the Coordinator to upload Package Inserts documents and/or Investigator Brochure documents, if either or both are required, and As Applicable Drug/Device Documents.  

The workflow begins with the _Load Data_ Script Task which starts by retrieving documents from the study_info API.  Next it checks to see if UVA is the IRB of record by determining if the _Non UVA IRB - Initial and Last Continuation_ document is required or not.  The Package Inserts and Investigator Brochure documents are next checked to see if either or both of them are required.  The script next cycles through the previously retrieved documents for any that have been designated in irb_documents.xlsx to be part of the _Drug Device Documents_ workflow.  Several actions are or each document tagged with that workflow:
- Build a label for each document type with includes a lock icon at the beginning based on the data configuration for that document in irb_documents.xlsx.
- Sets a data variable for each document as True if it is locked on IRB PreReview submission, False if not.
- Sets a data variable for each document as True if it will included in the zip file of documents sent to the IRB for PreReview submission, False if not.
- For As Applicable documents only, the drug_dev enum data dictionary that is used to populate a dropdown of document types later is built.

The script ends with checking to see if either of the required documents were previously uploaded and a refresh of PB data indicates they are no longer required.  If so, all previously updated documents no longer required are deleted.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/d17d92c9-7380-4f5c-a147-d2e18da1749c)

### Generated Documents
No documents are generated from this workflow.