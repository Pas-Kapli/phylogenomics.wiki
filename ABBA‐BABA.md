The **D statistic** (commonly referred to as **ABBA-BABA**) is a genome scan method designed to identify recent admixture events in populations. It involves comparing the species tree (assumed to be known) with gene trees at specific sites.

The test assumes that any incongruence between the species tree and a gene tree can be due to Incomplete lineage sorting (ILS) or gene flow. It works with two sister species (1,2) a possible source (species 3) and an outgroup (species 4)

<p align="center">
  <img width="700" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/ABBA-BABA-jody.png">
</p>

_figure from [Sousa and Hey, 2013](https://www.nature.com/articles/nrg3446)_

### Logic:
Assuming A to be the ancestral and B to be the derived allele, there are three possible site patterns:
1. `BBAA` which is congruent with the species tree and suggests that `A` changed into `B` in the ancestor of sp 1 & 2. 
2. `ABBA` which is incongruent with the species tree and  can be the result of either ILS or gene flow among sp 3 & 2. 
3. `BABA` which is incongruent with the species tree and  can be the result of either ILS or gene flow among sp 3 & 1. 

Under just ILS the ABBA and BABA patterns should be equal while deviations from this expectation reflect possible gene flow from the source species (3) to either species 1 or species 2. 

### The 'D' statistic is computed using the following formula:

$$ D = \frac{{ABBA - BABA}}{{ABBA + BABA}} $$

### Interpretation of results:

* `D = 0` suggests there is no gene flow 
* `D > 0` suggests there is gene flow among sp 3 and sp 2
* `D < 0` suggests there is gene flow among sp 3 and sp 1

### 'D' statistic cannot:
* Infer gene flow between sister species
* Infer the direction of gene flow 
* Infer the intensity of gene flow
* Infer the timing of gene flow

### Exercise

Try to detect introgression patterns using bpp-tools.

```bash
cd
mkdir -p DAY-4/

# download and extract data files
cd ~/DAY-4
wget https://github.com/Pas-Kapli/phylogenomics/raw/main/data/baobab.tar.gz
tar zxvf baobab.tar.gz
rm baobab.tar.gz

```


```bash
cd ~/DAY-4/baobab
bpp-tools --dstat Amad,Agra,Arub,Adig --msa baobab.phy --map baobab.map.txt --bscount 1000 --seed 10
```

#### Next: [Models of gene flow](Models-of-gene-flow)

[Day 4](https://github.com/Pas-Kapli/phylogenomics/wiki/Fourth-Day) | [ABBA-BABA](https://github.com/Pas-Kapli/phylogenomics/wiki/ABBA%E2%80%90BABA) | [Models of gene flow](https://github.com/Pas-Kapli/phylogenomics/wiki/Models-of-gene-flow) | [Parameter Estimation under the MSC-I](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-I-(Baobab-dataset)) | [Hypothesis testing](https://github.com/Pas-Kapli/phylogenomics/wiki/Hypothesis-testing-with-BPP) | [Parallelization and checkpointing](https://github.com/Pas-Kapli/phylogenomics/wiki/Parallelization-and-checkpointing) | [Contact](https://github.com/Pas-Kapli/phylogenomics/wiki/Contact-questions-support)
