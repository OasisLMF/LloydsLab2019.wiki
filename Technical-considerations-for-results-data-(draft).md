# Technical considerations for results data

The technology work group will focus on enabling the process for efficient use of alternative models. One of ultimate goal of the Lloyd's lab work is to deliver a sample results output package. The proposed kickoff work is: 
1. Listing main technical requirements for a results data format
1. Identifying some data formats and technologies that could be used (there are many!)
1. Picking a small number good technology candidates and perform an initial POCs for assess suitability

This work will then be aligned with the results format specification work, around the Lab mid-point (2nd Oct.), to concentrate on producing concrete and complete example results packets. Ultimately this format will be incorporated into the Oasis platform but this will be beyond the Lab timeline.

**The note below are a first stab at defining the three bullets above. This will all evolve subject to input from the group.**

# Requirements
* Data modelling
    * Can the technology support appropriate data schemas for results (ELTs, PLTs etc) as well as analysis meta-data?
    * Can the results be combined with exposure data in a results package?
* Performance
   * Is the format efficient for capturing results from an analysis?
   * Does the format support data compression? How does this impact performance?
   * What read operations does the format support?
   * How does it handle read/write concurrency?
* Interoperability 
    * Can the technology be used for sharing results between organizations? 
    * Is it compatible with different operating systems and architectures? 
    * Is it tightly coupled to a particular vendor and/or architecture.
    * Does the technology work well with API frameworks?
* Appropriateness for market IT
    * Is the technology suitable for adoption and support by typical market IT teams? 
    * What level of support is available?
* Future proof
    * Is the technology a good long term solution? 
    * Will it allow the market to take advantage of modern data capabilities?
    * Is it compatible with cloud architectures and highly parallel systems?
* Queryability
    * How easy is it to query the data using SQL and/or programmatic tools such as Python?
    * Interoperability with modern analytics/big data tools such as spark and presto.
    * Does the querying perform well, especially for larger analyses? 
    * Can querying be performed across results to support grouping?
* Auditability
    * Can the data provenance be verified?
    * Can an audit trail of any edits be preserved?
* Data migration
    * As data models evolve over time, result sets must be interoperable.

# Technology options (not exhaustive!)
* RDBMS (SQL Server, Postgres, MySQL)
    * Incumbent technology (SQL server), so well supported and understood
    * Directly sharing database files is unusual approach.
    * Widespread knowledge of SQL in cat modelling community.
    * Row-wise relational model not well suited to large data-sets - recent columnar extensions could be explored.
* HDF
    * General purpose scientific format specifically designed for sharing large scale scientific data.
    * Mature - widely used in scientific applications and other industries including financial risk modelling.
    * Not widely used in insurance.
    * Has a SQL interface, and very well supported by other data science tools.
    * HDF organization that could help with support and customization for market use - has performed a similar function in other sectors e.g. pharma. 
* Files + Query engine (e.g Parquet + Presto, but many other options)
    * Highly scalable.
    * De facto standard with cloud deployments.
    * Has SQL interface.
    * Columnar format seems well suited to simulation output.

# PoC definition
Simple results dataset: Analysis settings + group attributes + simulation data (use PLTs not ELTs for test examples)
Example PLT data ranges: 
* Num periods: 10k - 500k
* Num locations: 100k - 5M
* Num of output groupings: 1-10
* Num of fields in output groupings: 1-10
* Num of groups per output grouping: 10-100k
* Num samples: 10-1000
* Num events per period: 5-100

Example queries:
* AAL
* AEP
* OEP
* Top 10 risks

Grouping:
* Single cedant: 1-5 analyses
* Rollup: 100-1500 analyses
