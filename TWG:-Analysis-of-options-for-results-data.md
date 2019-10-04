To investigate the options for storing the results data, example data packages were created using output from the GEM Dominican Republic example model ran in Oasis. The proposed results package had the following structure with ground up and insured losses, overall and by geography. The structure below is for the particular case of CSV data files - other options are considered below.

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
# HDF5
- Script to create example package here: https://github.com/OasisLMF/LloydsLab2019/blob/master/TWG/option1_hdf/example/create_example.sh
- Size of example data package: 118MB.
- Low level libraries for working with the data files, higher level libraries for working with data-tables etc
- Not clear how to save structured meta-data or other file types.
- Complex APIs and documentation.
- Some, but not widespread, use in the market especially for large simulation output.
- Does not work well with cloud architectures. There is an HDF specific cloud server, but this hasn't been evaluated and is not widely used.

# Files
- Script to create example packages here: https://github.com/OasisLMF/LloydsLab2019/blob/master/TWG/option2_files/example/create_example.sh
- Size of example data packages: 140 MB (CSV), 43 MB (gzipped CSV), 48 MB (Parquet)
- Json is the obvious format for meta-data
- 

| Num periods | Event rate | Num samples | CSV size | gzipped CSV | Parquet | CSV write (secs) | CSV load (secs) | Gzipped CSV write (secs) | Gzipped CSV read (secs) | Parquet write (secs) | Parquet read (secs) |
|-------------|------------|-------------|----------|-------------|---------|------------------|-----------------|--------------------------|-------------------------|----------------------|---------------------|
| 1,000       | 10         | 10          | 30MB     | 12MB        | 8MB     | 6.7              | 0.3             | 12.8                     | 0.6                     | 0.1                  | 0.0                 |
| 10,000      | 10         | 10          | 313MB    | 123MB       | 82MB    | 61.7             | 3.2             | 132.7                    | 5.4                     | 0.8                  | 0.3                 |
| 100,000     | 10         | 10          | 3.3GB    | 1.24GB      | 0.8GB   | 624.9            | 33.3            | 1350.0                   | 57.3                    | 7.3                  | 9.2                 |
 
- Integrates very easily with Pandas etc
- Range of files - select appropriate format for different use cases.
- Use of table schema: https://github.com/frictionlessdata/tableschema-py
