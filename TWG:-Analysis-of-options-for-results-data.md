To investigate the options for storing the results data we created example data packages using real output from the GEM Dominican Republic example model ran in Oasis. 
A proposed example results package has the following structure. 
In this specific case the package contains ground up and insured losses, and loss groupings by portfolios (all) and by geography. 
The package shown below is for the particular case of CSV data files - other options are considered below. 
Note that this is a first pass at the possible structure, and will be subject to review and refinement. 
### It is also a subset of the file types, financial perspectives and groupings that will ultimately be supported. 
```
.
├── analysis_settings.json
├── exposure
│   ├── dom-rep-146-oed-account.csv
│   └── dom-rep-146-oed-location.csv
├── output
│   ├── groundup_loss
│   │   ├── all
│   │   │   ├── aal.csv
│   │   │   ├── aep_full_uncertainty.csv
│   │   │   ├── elt.csv
│   │   │   ├── oep_full_uncertainty.csv
│   │   │   ├── plt.csv
│   │   │   └── summary_info.csv
│   │   └── by_geography
│   │       ├── aal.csv
│   │       ├── aep_full_uncertainty.csv
│   │       ├── elt.csv
│   │       ├── oep_full_uncertainty.csv
│   │       ├── plt.csv
│   │       └── summary_info.csv
│   └── insured_loss
│       ├── all
│       │   ├── aal.csv
│       │   ├── aep_full_uncertainty.csv
│       │   ├── elt.csv
│       │   ├── oep_full_uncertainty.csv
│       │   ├── plt.csv
│       │   └── summary_info.csv
│       └── by_geography
│           ├── aal.csv
│           ├── aep_full_uncertainty.csv
│           ├── elt.csv
│           ├── oep_full_uncertainty.csv
│           ├── plt.csv
│           └── summary_info.csv
└── results_package.json

```
# Option 1- HDF5
- Script to create example package in HDF5 format here: https://github.com/OasisLMF/LloydsLab2019/blob/master/TWG/option1_hdf/example/create_example.sh
- Example HDF5 file can be found here: https://www.dropbox.com/sh/1e7a7flialqdwkq/AAApgIpqDAoY1EjZK0DA-fHya?dl=0
- Size of example package: 118MB.
- Low level libraries for working with the data files (C++), higher level libraries for working with data-tables etc (Python and other languages).
- Not clear how to save structured meta-data or other file types.
- APIs, data structures and documentation are all quite complex.
- Some, but not widespread, use in the market especially for large simulation output.
- Does not work well with cloud architectures. There is an HDF specific cloud server, but this hasn't been directly evaluated and is not widely used. HDF does not integrate with modern data platforms.  
- Integrating with SQL server would require bespoke development work. No existing tooling for database interoperability. 
- HDF specific query tool and language called HFql. Seemed a bit cumbersome to install and use.

# Option 2 - Files
- Script to create example packages here: https://github.com/OasisLMF/LloydsLab2019/blob/master/TWG/option2_files/example/create_example.sh
- Example packages can be found here: https://www.dropbox.com/sh/pappjopoy0fekmp/AABBRyA5jZvRH2p3H7fd7dh5a?dl=0
- Size of example data packages: 140 MB (CSV), 43 MB (gzipped CSV), 48 MB (Parquet)
- Good language and tool support for all of these formats.
- Files will obviously work well with cloud architectures - can be put directly into object stores like S3. All the formats investigated for results will work well with modern data platforms.
- Json is the obvious format for meta-data
- Smaller results files could be CSV or Json
- We benchmarked three formats for larger results files (ELTs and PLTs), specifically CSV, gzipped CSV and Parquet. As you would expect, Parquet and Gzipped CSV give much smaller file sizes that CSV and are roughly comparable. Parquet read/writes seem to perform much better, at least using the Pandas dataframe read/write utilities.

| Num periods | Event rate | Num samples | CSV size | gzipped CSV | Parquet | CSV write (secs) | CSV load (secs) | Gzipped CSV write (secs) | Gzipped CSV read (secs) | Parquet write (secs) | Parquet read (secs) |
|-------------|------------|-------------|----------|-------------|---------|------------------|-----------------|--------------------------|-------------------------|----------------------|---------------------|
| 1,000       | 10         | 10          | 30MB     | 12MB        | 8MB     | 6.7              | 0.3             | 12.8                     | 0.6                     | 0.1                  | 0.0                 |
| 10,000      | 10         | 10          | 313MB    | 123MB       | 82MB    | 61.7             | 3.2             | 132.7                    | 5.4                     | 0.8                  | 0.3                 |
| 100,000     | 10         | 10          | 3.3GB    | 1.24GB      | 0.8GB   | 624.9            | 33.3            | 1350.0                   | 57.3                    | 7.3                  | 9.2                 |

- Parquet is generally recommended for Dask, Presto etc, and supports efficient push-down queries. 
- Python table schema could be useful for working with data packages: : https://github.com/frictionlessdata/tableschema-py See also the Frictionless Data initiative and tooling: https://frictionlessdata.io/
- Lots of tools for integration with SQL databases. Bespoke work may be required for loading large results sets efficiently. Also options to mount Parquet files into SQL tables for querying, though this hasn't been evaluated.



