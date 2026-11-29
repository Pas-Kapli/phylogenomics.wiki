
## Concatenation of filtered data

Using IQTree2 it is possible to concatenate multiple independent alignments into a super-alignment.
 
```bash
cd ~/lizard-exercise/concatenation
iqtree2 -p ../filtered_alignments/ --out-aln concatenated.fas
ls
concatenated.fas  concatenated.fas.nex  concatenated.fas.partitions
```

This command creates a concatenated alignment in PHYLIP (concatenated.fas, despite the .fas extension) and nexus (concatenated.fas.nex) format by stitching together all the filtered alignments found in the `filtered_alignments` folder. We will continue with the concatenated.fas file. 

### Partition file

The command also creates a partition file `concatenated.fas.partitions` that provides the order of the loci used and the start and end point of each locus. Note below that the names of the partitions correspond to the names of the fasta files used.

```
DNA, locus_1.fasta.mafft.filtered = 1-1380
DNA, locus_10.fasta.mafft.filtered = 1381-2226
DNA, locus_11.fasta.mafft.filtered = 2227-3330
DNA, locus_12.fasta.mafft.filtered = 3331-4149
DNA, locus_13.fasta.mafft.filtered = 4150-6336
DNA, locus_14.fasta.mafft.filtered = 6337-8160
DNA, locus_15.fasta.mafft.filtered = 8161-8751
DNA, locus_16.fasta.mafft.filtered = 8752-9702
DNA, locus_17.fasta.mafft.filtered = 9703-11892
DNA, locus_18.fasta.mafft.filtered = 11893-12726
...
```

<details>
<summary><b>Stuck? Download the concatenated alignment and partition files</b></summary>

```bash
cd ~/lizard-exercise
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/concatenation.tar.gz
tar -xvzf concatenation.tar.gz
rm concatenation.tar.gz
cd concatenation
```
</details>
## ML inference of concatenated alignment


There are three common ways to estimate branch lengths (sometimes called branch linkage modes):
    
**linked `-q`**: all partitions share a common set of (global) branch lengths. This is the simplest model with the fewest parameters. However, it is often considered too unrealistic, since it is known that genes (or genome regions) evolve at different speeds.

<p align="center">
  <img width="350" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/linked.png">
</p>

**scaled (proportional) `-spp`**: a global set of branch lengths is estimated like in linked mode, but each partition has an individual scaling factor; per-partition branch lengths are obtained by multiplying the global branch lengths with these individual scalers. This approach is a compromise that allows to model distinct evolutionary rates across partitions while introducing only a moderate number of free parameters.


<p align="center">
  <img width="350" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/proportional.png">
</p>

**unlinked `-sp`**: each partition has its own, independent set of branch lengths. This model allows for the highest flexibility, but it also introduces a huge number of free parameters, which makes it prone to overfitting.

<p align="center">
  <img width="350" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/unlinked.png">
</p>

For closely related taxa it might make sense to use the `linked` option while for more divergent taxa the `scaled` and `unlinked` would be more sensible. The default option in `raxml-ng` is the `scaled` which works well in most cases and would be the most sensible choice for the example dataset.

### Exercise

In this exercise we will:
1. Calculate the ML under the three branch length options and the GTR+G models
2. Retrieve the likelihoods, numbers of free parameters, AICs and BICs from the output files
3. Calculate the number of free parameters in each case
4. Compare AICs and BICs across models to identify the best 

#### 1. Maximum Likelihood under different branch length estimation options

Running all three analyses takes **~25 minutes**; you can instead download the results (see the end of this block).

```bash
# IQtree command for inferring under the linked br len model
iqtree2 -s concatenated.fas -q concatenated.fas.partitions -m GTR+G+FO -pre iqtree-linked
# raxml-ng --msa concatenated.fas --model concatenated.fas.partitions.raxml --prefix linked --brlen linked --threads 2

# IQtree command for inferring under the scaled br len model
iqtree2 -s concatenated.fas -spp concatenated.fas.partitions -m GTR+G+FO -pre iqtree-scaled
# raxml-ng --msa concatenated.fas --model concatenated.fas.partitions.raxml --prefix scaled --brlen scaled --threads 2

# IQtree command for inferring under the unlinked br len model
iqtree2 -s concatenated.fas -sp concatenated.fas.partitions -m GTR+G+FO -pre iqtree-unlinked
# raxml-ng --msa concatenated.fas --model concatenated.fas.partitions.raxml --prefix unlinked --brlen unlinked --threads 2

mkdir bl-comparisons
mv iqtree-linked.* iqtree-unlinked.* iqtree-scaled.* bl-comparisons/
cd  bl-comparisons
```

<details>
<summary><b>Stuck? Or skip the three analyses: download their results</b></summary>

```bash
cd ~/lizard-exercise/concatenation
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/bl-comparisons.tar.gz
tar -xvzf bl-comparisons.tar.gz
rm bl-comparisons.tar.gz
cd bl-comparisons
```
</details>

#### 2. Likelihoods, AICs, and free parameters from the output files

```bash
# Retrieve the information from the iqtree files:
grep -A 5 "Log-likelihood of the tree" *iqtree

# (RAxML-NG equivalent: grep -A 3 "Final LogLikelihood" *.raxml.log)
```


#### 3. Calculate manually the number of free parameters for each branch length option

**Hints:** 
1. A tree of *n* tips has 2*n*-3 branches. We have n=20 tips.
2. We have L=50 loci and each is fit to a GTR+G substitution model. GTR+G has six exchangeability rates, four frequencies and one alpha parameter (not all of these are free parameters).
3. We have three models for branch lengths, a) *linked* has only one set of branch lengths across loci, b) *scaled* is the same as (a) but has a scaler per locus (not all are free parameters), c)*unlinked* each locus has each own set of branch lengths.
4. Not all loci contain all 20 samples (check with `grep -c ">" ../../filtered_alignments/*.filtered`).

**Q. Do the calculated number of free parameters match the ones reported in the output files?**

<details>
<summary><b>Answer</b></summary>

**Substitution model** (same in all three models): GTR+G+FO has 5 free exchangeabilities (the 6th is fixed), 3 free base frequencies (they sum to 1) and 1 alpha = 9 parameters per locus, so 50 × 9 = **450**.

**Branches:** a tree of 20 tips has 2 × 20 − 3 = **37** branches.

- **linked:** 450 + 37 = **487**
- **scaled:** 487 + 49 locus scalers (one is fixed, because only the relative rates can be estimated) = **536**
- **unlinked:** if every locus had all 20 samples: 450 + 50 × 37 = 2300. But many loci lack some samples, and a locus with *n* samples has only 2*n* − 3 branches. IQ-TREE counts only these branches:

```bash
# sum of (2n - 3) over all loci, and the total including the 450 model parameters
grep -c ">" ../../filtered_alignments/*.filtered | awk -F: '{s += 2*$2 - 3} END {print s, s + 450}'
```

which gives 1682 branch lengths and 450 + 1682 = **2132**, the number in `iqtree-unlinked.iqtree`.

</details>


#### 4. Compare AICs and BICs across models

**Q1. Based on the calculated AIC scores find the best fitting model?**

**Q2. Does BIC select the same model as AIC? Why might they differ?**



## Calculate the bootstrap support for the concatenated tree

```bash

cd ../ 

# IQtree command for running under the "GTR+G" model with spp and bootstrap (several hours on a single thread - download the results instead)
iqtree2 -s concatenated.fas -spp concatenated.fas.partitions -m GTR+G -pre iqtree-T5 -b 100

# Or download the resulting files: 
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/concat-iqtree-gtr.tar.gz
tar -xvzf concat-iqtree-gtr.tar.gz
rm concat-iqtree-gtr.tar.gz

# IQtree command for running under the best fitting model per partition (several hours on a single thread - download the results instead)
iqtree2 -s concatenated.fas -spp concatenated.fas.partitions -pre iqtree-T6 -b 100 -m TEST

# Or download the resulting files: 
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/concat-iqtree-model-sel.tar.gz
tar -xvzf concat-iqtree-model-sel.tar.gz
rm concat-iqtree-model-sel.tar.gz

# RAxML-ng command:
# raxml-ng --all --msa concatenated.fas --model concatenated.fas.partitions --bs-trees 100 --brlen scaled --prefix T5
```

```bash
# Average bootstrap support of the concatenated tree:
grep -o ")[0-9][0-9]*:" concat-iqtree-gtr/iqtree-T5.contree | sed "s/[):]//g" | awk '{ total += $1 } END { print total/NR }'
```

**Q: Check the average bootstrap support, did it improve compared to the individual gene-trees?**
**Q: open the tree with figtree or seaview (or [IcyTree](https://icytree.org)), did all the support values improve?**

### Compare the two concatenated trees

Did the substitution model (GTR+G for all partitions vs. the best fitting model per partition) change the concatenated tree? Compare the two ML trees, and then the two bootstrap consensus trees, with the RF distance:

```bash
# ML trees
iqtree2 -rf concat-iqtree-gtr/iqtree-T5.treefile concat-iqtree-model-sel/iqtree-T6.treefile -pre T5-vs-T6
cat T5-vs-T6.rfdist

# Bootstrap consensus trees
iqtree2 -rf concat-iqtree-gtr/iqtree-T5.contree concat-iqtree-model-sel/iqtree-T6.contree -pre T5-vs-T6-contree
cat T5-vs-T6-contree.rfdist
```

**Q: Do the two ML trees differ? Do the two consensus trees differ? Open both consensus trees: which branches differ, and how well supported are they?**

## Compare your inferred tree to the published topology

```bash
#Download the published tree:
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/first-day/figa-topology.tre
iqtree2 -rf figa-topology.tre concat-iqtree-gtr/iqtree-T5.treefile
cat concat-iqtree-gtr/iqtree-T5.treefile.rfdist
```

## Gene concordance factor (gCF)

Concordance analysis in IQTree quantifies the proportion of gene trees supporting a specific topology or clade on a reference tree. To perform concordance analysis, you need a set of pre-computed gene trees (in newick format) and the reference topology, in our case the topology inferred based on the concatenated alignment. 

```bash
mkdir concordance
cd concordance
cat ../../phylo/all-GTR/*treefile > gene_trees-gtr.nwk
iqtree2 -t ../concat-iqtree-gtr/iqtree-T5.contree --gcf gene_trees-gtr.nwk --prefix concord
```
Open the the concord.cf.tree file with seaview or figtree and observe the comparison among gene-tree and bootstrap support across the concatenated topology.

[Dataset](https://github.com/Pas-Kapli/phylogenomics/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylogenomics/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Maximum-Likelihood-Gene-Tree-Inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)


# OPTIONAL PART
## Number of starting trees

`--tree pars{N},rand{M}` option specifies the number of starting trees

Although, the default settings is a reasonable choice for many practical cases, computational resources permitting, we might want to increase the number of starting trees to explore the tree space more thoroughly:

```bash
cd ~/lizard-exercise/concatenation
# Convert the partition file to the RAxML-NG format
sed "s/DNA,/GTR+G4m+FO,/g" concatenated.fas.partitions > concatenated.fas.partitions.raxml
raxml-ng --msa concatenated.fas --model concatenated.fas.partitions.raxml --prefix T6 --tree pars{15},rand{15}

# IQTree
# iqtree2 -s concatenated.fas -spp concatenated.fas.partitions -pre T6 -ntop 15
```
Conversely, we can perform a quick-and-dirty search from a single random starting tree using the `--search1` command:

```bash
raxml-ng --search1 --msa concatenated.fas --model concatenated.fas.partitions.raxml --prefix T7 --threads 2
```

See the difference in Final log-likelihood with the following command:

```bash
grep "Final LogLikelihood:" T*log
```

There are some differences but are they because of the topology?
`--rfdist` computes topological Robinson-Foulds (RF) distances among the trees

We can check this by using the `--rfdist` command to compute the topological Robinson-Foulds (RF) distance among all trees:

```bash
cat *bestTree > mltrees
raxml-ng --rfdist --tree mltrees --prefix RF2
```

Use `cat` to examine the .rfDistances file.

**Q: are there topological differences this time? what does this tell us?**

## Parallelization

By default, RAxML-NG will use a set of heuristics to determine the most efficient parallelization scheme given the specific dataset, analysis parameters and hardware configuration at hand. If multiple tree inferences are requested (e.g., with --search or --all command), then RAxML-NG will consider running multiple searches ("workers") in parallel (coarse-grained parallelization). If the alignment is long then it might be suitable to run with multiple threads (fine-grained parallelization).

It will automatically determine the "reasonable" number of threads based on the total number of tree searches, alignment length, available memory, and CPU cores.

**Q Check in the T6.raxml.log file, how many threads did it decide to use in this case?**

Try alternative parallelization schemes to test whether it will run faster.

[Dataset](https://github.com/Pas-Kapli/phylogenomics/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylogenomics/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Maximum-Likelihood-Gene-Tree-Inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)
