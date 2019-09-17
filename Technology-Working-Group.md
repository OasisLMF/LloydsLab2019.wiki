# Technology Working Group
## Enabling the process for efficient use of alternative models

The technology work group will focus on enabling the process for efficient use of alternative models. One of ultimate goal of the Lloyd's lab work is to deliver a sample results output package. 

## Status and current work
The kickoff work is to: 
1. List main technical requirements for a results data format
1. Identify some data formats and technologies that could be used (there are many!)
1. Pick a small number good technology candidates and perform an initial POCs for assess suitability

A proposed set of requirements and technology options was captured [here](https://github.com/OasisLMF/LloydsLab2019/wiki/TWG:-Technical-considerations-for-results-data). This was reviewed by the TSG in two meetings on the 10 September 2019. The proposed approach and technology options was ratified by the group, with some important additonal points: 
* It was agreed that SQL Schemas are not an appropriate choice for data transfer, despite being the legacy technology used in the market. The technical reasons for this can be described as part of the group's work, to inform the wider community of model users. 
* It is, however, important to demonstrate how any proposed technologies would interoperate with existing SQL systems especially for reporting purposes.
* It is important to consider how rich meta-data can be captured as well as bulk results data.
* Compressed CSVs are an easy to use format that should be investigated, as well as more specialist formats like Parquet.

Next, the Oasis team will investigate three options and produce a comparison matrix. This will be presented back to the group in the first week of October, and a selection made for a more detailed example to be constructed in the second half of the Lab. The three options are:
- HDF5
- Compressed CSV + JSON meta-data
- Parquet + JSON meta-data






