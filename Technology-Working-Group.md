# Technology Working Group
## Enabling the process for efficient use of alternative models

The technology work group will focus on enabling the process for efficient use of alternative models. One of ultimate goal of the Lloyd's lab work is to deliver a sample results output package. 

## Status and current work
The kickoff work is to: 
1. Listing main technical requirements for a results data format
1. Identifying some data formats and technologies that could be used (there are many!)
1. Picking a small number good technology candidates and perform an initial POCs for assess suitability

This work will then be aligned with the results format specification work, around the Lab mid-point (2nd Oct.), to concentrate on producing concrete and complete example results packets. Ultimately this format will be incorporated into the Oasis platform but this will be beyond the Lab timeline.

A proposed set of requirements and technology options was captured [here](https://github.com/OasisLMF/LloydsLab2019/wiki/TWG:-Technical-considerations-for-results-data). This was reviewed by the TSG in two meetings on the 10 September 2019. The proposed approach and technology options was ratified by the group, with some important additonal points: 
* It was agreed that SQL Schemas are not an appropriate choice for data transfer, despite being the legacy technology used in the market. The technical reasons for this can be described as part of the group's work. It is, however, important to demonstrate how any proposed technologies would interoperate with existing SQL systems especially for reporting purposes.
* It is important to consider how rick meta-data can be captured as well as bulk results data.
* Compressed CSVs are an easy to use format that should be investigated, as well as more specialist formats like Parquet.

Over the next couple of weeks, the Oasis team will investigate three options and produce a comparison matrix. This will be presented back to the group in the first week of October, and a selection made for a more detailed example to be constructed in the second half of the Lab. The three options are:
- HDF5
- Compressed CSV + JSON meta-data
- Parquet + JSON meta-data






