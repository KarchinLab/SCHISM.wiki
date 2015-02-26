## Running SCHISM

You can run SCHISM on your input data by making calls to `runSchism` master script from command line, which can be used in two operational modes. 

The first mode that is appropriate for most users will take the input data sequentially through all the steps involved in SCHISM analysis listed [below](Tutorial#analysis-steps). 
```
runSchism analyze -c example.yaml
```
where the input configuration file `example.yaml` lists the parameter settings and analysis choices. 

The second mode intended for more advanced users allows making punctuated calls to `runSchism` script to perform the specific desired analysis step. Please see the example under [advanced usage](Advanced-Usage) for more details.

## Input Data

SCHISM analysis requires two input files. The first input is a tab-delimited file that assigns each somatic mutation to a mutation cluster, following the format:
```
sample format here
```
The second input file is dependent on choice of the computational tool to estimate mutation cellularity. If the user wishes to use SCHISM to estimate cellularity of somatic mutations in tumor samples (pick a name for this scenario), the second input will be a tab-delimited table listing somatic mutation allele specific read counts and integer copy number value formatted similar to the following example.

[say something about missing data here]
On the other hand, if other computational tools were used to estimate the cellularity of somatic mutations, this input will be a tab-delimited list of the estimated value and standard error of cellularity for each somatic mutation in each tumor sample; e.g.

```

```










If the user wishes to use SCHISM to estimate cellularity of somatic mutations from deep sequencing data, this step involves inference of cellularity by combining mutation read counts, tumor sample purity and copy number estimates. 


# Analysis Steps
The SCHISM analysis of input mutation data involves the following steps:

1. Preparation of input data for the hypothesis test module
2. Performing SCHISM hypothesis test to derive mutation and cluster precedence order violation matrices
3. (optional) visualization of hypothesis test results
4. Genetic Algorithm (GA) search to sample candidate tree topologies
5. Merging the results from independent runs of the GA, and generating summary trace plots
6. Derivation and Visualization of the consensus tree


