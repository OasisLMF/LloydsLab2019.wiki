# Technical considerations for results data

Initial work on technical considerations for results data: 
* Define the main technical requirements for a results data format
* Identify some data technologies that could be used
* Perform some initial POC work using these technologies. 

This work will then be combined with the more complete data specification work to produce some real example results packets. Ultimately this will be incorporated into the Oasis platform, though this will scheduled after the Lab timeline.

# Requirements
* Data modelling
    Can the technology support appropriate data schemas for results (ELTs, PLTs etc) and analysis meta-data?
    Can the results be combined with exposure data in a results package?
* Portability
    Can the technology be used for sharing results between organizations? 
    Is it compatible with different operating systems and architectures? 
    Does it support compression for making larger data-sets easy to store and share?
* Appropriateness for market IT
    Is the technology suitable for adoption and support by typical market IT teams? 
    What support is available?
* Future proof
    Is the technology a good long term solution? 
    Will it allow the market to take advantage of new data management capabilities?
    Is it compatible with cloud architectures?
* Queryability
    How easy is it to query the data using SQL and/or programmatic tools such as Python?
    Does the querying perform will for larger analyses? 
    Can querying be performed across results to support grouping, both at the small scale (single cedant  < 10 analyses) and larger scale (portfolio roll up  > 100 analyses)
* Auditability
    Can the results be verified?
    Can an audit trail if any edits be preserved?

# Technology options (not exhaustive!)
* RDBMS
    * SQL Server    
    * Postgres
Incumbent technology, so well supported and understood, even though directly sharing database files is unusual approach.
Widespread knowledge of SQL.
Row-wise relational model not well suited to large data-sets - recent columnar extensions could be explored.
* HDF
General purpose scientific format specifically designed for sharing large scale scientific data.
Mature - widely used in scientific applications and other industries including financial risk modelling.
Not widely used in insurance.
Has a SQL interface, and very well supported by other data science tools.
HDF organization that could help with support and customization for market use - has performed a similar function in other sectors e.g. pharma. 
* Files + Querytools
    * CSV + Presto
    * Parquet + Presto
Highly scalable, but not portable.
Works well with cloud architectures.
Columnar format seems well suited to simulation output.

# PoC definition
Analysis settings + group attributes + simulation data (PLTs not ELTs, as this is where the data challenge will be)
Example PLT: 
Num periods: 10k - 100k
Num risks: 100k - 5M
Num samples: 10-100
Num events per period: 5-30

Example queries:
* AAL
* AEP
* OEP
* Top N risks

Grouping:
Single cedant: 5 analyses
Rollup: 100-1500 analyses







