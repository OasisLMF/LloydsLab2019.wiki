# Overview

An important part of the initial work is to define the main technical requirements for a results data format, identify some data technologies that could be used, and perform some initial POC work using these technologies. This work will then be combined with the more complete data specification work to produce some real example results packets. Ultimately this will be incorporated into the Oasis platform, though this will scheduled after the Lab timeline.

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

# Technology options (not exhaustive)
* RDBMS
    * SQL Server
    * Postgres
* HDF
* Files + Querytools
    * CSV + Presto
    * Parquet + Presto

# PoC definition




