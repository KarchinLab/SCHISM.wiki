## Running SCHISM

You can run SCHISM on your input data by making calls to `runSchism` master script from command line, which can be used in two operational modes. 

The first mode that is appropriate for most users will take the input data sequentially through all the steps involved in SCHISM analysis listed [below](Tutorial#analysis-steps). 
```
runSchism analyze -c experiment.yaml
```
where the input configuration file `experiment.yaml` contains the parameter settings and analysis choices. 

The second mode intended for more advanced users allows making punctuated calls to `runSchism` script to perform the specific desired analysis step. Please see the example under [advanced usage](Advanced-Usage) for more details.

## Input Data

SCHISM analysis requires two input files. The first input is a tab-delimited file that assigns each somatic mutation to a mutation cluster<a name="cluster-input"></a>, following the format:
```
mutationID    clusterID
     1              1
     2              2
     3              2
     4              2
     5              3
     6              3
     7              4
```
The second input file is dependent on choice of the computational tool to estimate mutation cellularity.<a name="mutation_raw_input"></a> If the user wishes to use SCHISM to estimate cellularity of somatic mutations in tumor samples (pick a name for this scenario), the second input will be a tab-delimited table listing somatic mutation allele specific read counts and integer copy number value formatted similar to the following example.
```
sampleID    mutationID    referenceReads    alternateReads    copyNumber
  TUM           1              120                 93             2
  TUM           2              180                140             2
  MET           1              139                 64             1
  MET           2              132                 77             2
```
<a name="mutation_cellularity_input"></a> On the other hand, if other computational tools were used to estimate the cellularity of somatic mutations, this input will be a tab-delimited list of the estimated value and standard error of cellularity for each somatic mutation in each tumor sample; e.g.

```
sampleID    mutationID    cellularity    sd
  TUM           1            0.970      0.076
  TUM           2            0.972      0.062
  MET           1            0.525      0.054
  MET           2            0.982      0.089
```
[please run the numbers above once more]
## Configuration File

The analysis configuration passes the user parameter settings and analysis choices to `runSchism` master script. The information listed in this configuration file can be divided into 4 distinct blocks. 

#### Path specifications
* `working_dir`: sets the schism working directory. All input and output paths will be relative to this directory.
* `mutation_to_cluster_assignment`: relative path to a mutation to cluster assignment tab-delimited [file](Tutorial#cluster-input)
* `mutation_raw_input`: relative path to a tab-delimited [file](Tutorial#mutation_raw_input) of mutation read counts and integer copy number values across tumor samples of a patient. This input is required when using SCHISM to estimate somatic mutation cellularity.
* `mutation_cellularity_input`: relative path to a tab-delimited [file](Tutorial#mutation_cellularity_input) of mutation cellularity estimates and standard error across samples of a patient. This input is required when external tools are used to estimate somatic mutation cellularity.
* `output_prefix`: SCHISM results will be stored in `working_dir` with names starting with `output_prefix`.

#### Mutation Cellularity Estimation
* `cellularity_estimation`: choice of computational tool to estimate mutation cellularities. If equal to `schism`, the file indicated by `mutation_raw_input` will be used to estimate cellularities. Otherwise, SCHISM expects mutation cellularities and standard errors available in `mutation_cellularity_input` 



## Analysis Steps
The SCHISM analysis of input mutation data involves the following steps:

1. Preparation of input data for the hypothesis test module
2. Performing SCHISM hypothesis test to derive mutation and cluster precedence order violation matrices
3. (optional) visualization of hypothesis test results
4. Genetic Algorithm (GA) search to sample candidate tree topologies
5. Merging the results from independent runs of the GA, and generating summary trace plots
6. Derivation and Visualization of the consensus tree
