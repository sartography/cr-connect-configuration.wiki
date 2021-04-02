### Business Requirements
- The Institutional Biosafety Committee (IBC) is a standing committee responsible for ensuring University research that involves the use of biological agents (which include materials derived from humans (blood, blood components, fluids, unfixed organs, tissues and primary and established cell lines), microorganisms, and Recombinant or Synthetic Nucleic Acid Molecules (as defined by NIH Guidelines) are conducted in compliance with all external regulations and applicable University policies. 
- See [Biosafety at UVA](http://ehs.virginia.edu/biosafety/bio.iar.html) for more information.
- The Coordinator should provide the IBC Number for each lab the study will use that involves the use of biological agents.

### Protocol Builder Interface
PB will display the document _IBC Number_ on the study coversheet if the lab(s) used in the study require an IBC Numbers.

### CRC1 Stats
~24% (158/660) of studies require IBC Numbers since the beginning of 2020

### Study Dashboard Menu Dependencies
|   State  | Condition |
|:--------:|:----------:|
| required | _IBC Number_ document on PB Cover Sheet |
| hidden   | _IBC Number_ document not on PB Cover Sheet |

### Workflow Description
Using the repeating section feature, the Coordinator is able to enter an IBC number for each applicable lab used by the study.

![image.png](https://images.zenhubusercontent.com/5f0623d8a1d620a9f39301dc/84645518-4fe5-409e-9340-dd4b668e1da8)

### Documents
No documents are produced from this workflow.