You can find an example usage of `runSchism` master script in sequential mode below. The input data for this example were generated from a simulated subclonal phylogenetic tree which 7 mutations clusters. Cellularity values were generated for three simulated samples. 

In this simulated example, we make the assumption that all somatic mutations are assumed to have a coverage depth of 500X and the simulated tumor samples have purity of 50% (50% normal cell contamination is present). The figure below depicts the tree topology used as the basis of simulation, along with mutation cluster cellularity values in three simulated biopsy samples S1-3.
<Image1>

The data corresponding to this example can be found in SCHISM package at `data/example1/`. Here, we will use `runSchism` master script in sequential mode and allow it run all SCHISM analysis steps in order, by calling:
```
runSchsim analyze -c E1.conf
```
The SCHISM analysis proceeds as follows. 

First, the cellularity of each somatic mutation will be inferred in each biopsy sample using read counts and copy number values listed in `E1.mutationReadsCNA.tsv` and stored in `E1.mutation.cellularity`. Also, an estimate of cellularity for each mutation cluster is calculated using `E1.mutation-to-cluster.tsv` and stored in `E1.cluster.cellularity`. The top 5 rows of `E1.mutation.cellularity` file is listed below:
```
```
[a description of columns here]
Next, SCHISM hypothesis will be applied to each pair of mutations and the p-value and test results will be stored in `E1.HT.pvalues` and `E1.HT.pov`. For each pair of mutation clusters, the test results from all pairs of mutations from the two cluster are aggregated as votes, and the result is stored in `E1.HT.cpov`. The CPOV table contains the topology cost associated with lineage relationships between each pair of mutation clusters, and is visualized as a heatmap in `E1.HT.cpov.pdf`.
<Image2>
In this example, 10 independent runs of genetic algorithm (GA), each with xxx generations and xxx tree topologies in each generation are performed in sequence. The summary statistics and characteristics from each GA run will be stored in `E1.r{runID}.ga_summary.trace`. The each run trace file is comprised of two major blocks. The first block lists summary statistics such as median/maximum of generation/population fitness values at the end of each generation in genetic algorithm, and could be used to assess genetic algorithm performance. The second block covers the population of tree topologies sampled by the genetic algorithm and lists the topology cost, mass cost, and fitness value associated with each tree topology, along with the list of GA generations it appeared in. The table below shows the first few lines of the first and second block from `E1.r1.ga_summary.trace`

After completion of all runs, the trace files from independent runs are combined to generate `E1.ga_summary.trace` which can is the contains a list of all tree topologies sampled across all runs, sorted by their fitness values. Next, two summary panel plots reporting the maximum population fitness and the number of trees with maximum fitness after each generation are created.
<Image3>
<Image4>
Finally, the 


