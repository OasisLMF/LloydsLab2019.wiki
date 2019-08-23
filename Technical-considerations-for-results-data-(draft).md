# Technical considerations for results data

The kickoff work on technical considerations for results data will focus on: 
* List main technical requirements for a results data format
* Identify some data technologies that could be used
* Perform some initial POC work using these technologies

This will then be aligned with the results format specification work, around the Lab mid-point, to concentrate on producing concrete and complete example results packets. Ultimately this format will be incorporated into the Oasis platform but this will beyond the Lab timeline.

# Requirements
* Data modelling
    * Can the technology support appropriate data schemas for results (ELTs, PLTs etc) as well as analysis meta-data?
    * Can the results be combined with exposure data in a results package?
* Performance
   * Is the format efficient for capturing results from an analysis? Does it support parallel writes?
   * Does the format support data compression? How does this impact performance?
   * What read operations does the format support?
* Interoperability 
    * Can the technology be used for sharing results between organizations? 
    * Is it compatible with different operating systems and architectures? 
    * Does it support compression for making larger data-sets easy to store and share?
    * Is it tightly coupled to a particular vendor and/or architecture.
    * Does the technology work well with APIs?
* Appropriateness for market IT
    * Is the technology suitable for adoption and support by typical market IT teams? 
    * What level of support is available?
* Future proof
    * Is the technology a good long term solution? 
    * Will it allow the market to take advantage of modern data management capabilities?
    * Is it compatible with cloud architectures?
* Queryability
    * How easy is it to query the data using SQL and/or programmatic tools such as Python?
    * Does the querying perform well, especially for larger analyses? 
    * Can querying be performed across results to support grouping?
* Auditability
    * Can the data provenance be verified?
    * Can an audit trail of any edits be preserved?

# Technology options (not exhaustive!)
* RDBMS (SQL Server, Postgres)
    * Incumbent technology, so well supported and understood
    * Directly sharing database files is unusual approach.
    * Widespread knowledge of SQL.
    * Row-wise relational model not well suited to large data-sets - recent columnar extensions could be explored.
* HDF
    * General purpose scientific format specifically designed for sharing large scale scientific data.
    * Mature - widely used in scientific applications and other industries including financial risk modelling.
    * Not widely used in insurance.
    * Has a SQL interface, and very well supported by other data science tools.
    * HDF organization that could help with support and customization for market use - has performed a similar function in other sectors e.g. pharma. 
* Files + Query engine (e.g Parquet + Presto, but other options)
    * Highly scalable, but not portable.
    * Works well with cloud architectures.
    * Columnar format seems well suited to simulation output.

# PoC definition
Simple results dataset: Analysis settings + group attributes + simulation data (PLTs not ELTs)
Example PLT: Num periods: 10k - 100k, Num risks: 100k - 5M, Num samples: 10-100, Num events per period: 5-30

Example queries:
* AAL
* AEP
* OEP
* Top 10 risks

Grouping:
* Single cedant: 5 analyses
* Rollup: 100-1500 analyses
