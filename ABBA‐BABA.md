The **D statistic** (commonly referred to as **ABBA-BABA**) is a genome scan method designed to identify recent admixture events in populations. It involves comparing the species tree (assumed to be known) with gene trees at specific sites.

The test assumes that any incongruence between the species tree and a gene tree can be due to Incomplete lineage sorting (ILS) or gene flow. It works with two sister species (1,2) a possible source (species 3) and an outgroup (species 4)

<p align="center">
  <img width="700" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/ABBA-BABA-jody.png">
</p>

_figure from [Sousa and Hey, 2013](https://www.nature.com/articles/nrg3446)_

Both panels show the same species tree in blue: species 1 and 2 are sisters, 3 is their relative, and 4 is the outgroup. The black line is the gene tree at one site, and the star is a mutation from the ancestral allele A to the derived allele B. In both panels the tips read A, B, B, A, so species 2 and 3 share the derived allele although they are not sisters. On the left this happens by chance: going back in time, the lineage of species 2 fails to join the lineage of species 1 in their common ancestor and joins the lineage of species 3 first. That is incomplete lineage sorting. On the right it happens because a piece of DNA moved from species 3 into species 2, which is gene flow. From a single site we cannot tell the two apart. The trick is that chance is symmetric: with incomplete lineage sorting alone, species 3 is just as likely to group with species 1, giving the pattern BABA, as with species 2, giving ABBA. Gene flow is not symmetric: it adds extra sites of one kind only. So we count both patterns across all loci and compare them. D is the difference of the two counts divided by their sum. If D is about zero, chance alone explains the data. If there are clearly more ABBA sites, there was gene flow between 3 and 2, and if there are more BABA sites, between 3 and 1.

<p align="center">
  <img width="380" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/BABA-ancestral-polymorphism.png">
</p>

_BABA figure by [Tomas Flouri](http://github.com/xflouris)_

### In summary...
Assuming A to be the ancestral and B to be the derived allele, there are three possible site patterns:
1. `BBAA` which is congruent with the species tree and suggests that `A` changed into `B` in the ancestor of sp 1 & 2. 
2. `ABBA` which is incongruent with the species tree and  can be the result of either ILS or gene flow among sp 3 & 2. 
3. `BABA` which is incongruent with the species tree and  can be the result of either ILS or gene flow among sp 3 & 1. 

Under just ILS the ABBA and BABA patterns should be equal while deviations from this expectation reflect possible gene flow from the source species (3) to either species 1 or species 2. 

### The 'D' statistic is computed using the following formula:

$$ D = \frac{{ABBA - BABA}}{{ABBA + BABA}} $$

We will compute D with [bpp-tools](http://github.com/xflouris/bpp-tools/). For every arrangement of the three species it reports D together with the ABBA and BABA counts and a confidence interval, so that we can see all the details behind each value.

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

We will test for gene flow between Arub and Amad. This is the introgression of model 3, one of the models that we will compare later today in [Hypothesis testing](Hypothesis-testing-with-BPP):

<p align="center">
  <img width="420" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/adansonia-model3.png">
</p>

```bash
cd ~/DAY-4/baobab
bpp-tools --dstat Amad,Agra,Arub,Adig --msa baobab.phy --map baobab.map.txt --bscount 1000 --seed 10
```

The four names are given in the order sp 1, sp 2, sp 3, outgroup. The program prints one line for each of the six ways of arranging the first three species, always with the last name (here Adig) as the outgroup:

```
    D         f(abba)        f(baba)              95% CI                      tree
=============================================================================================
 -0.329319     132.250000     262.125000     (-0.522623,-0.089866) (((Amad,Agra),Arub),Adig);
 -0.383450     132.250000     296.750000     (-0.573995,-0.153646) (((Amad,Arub),Agra),Adig);
  0.329319     262.125000     132.250000       (0.091061,0.522659) (((Agra,Amad),Arub),Adig);
 -0.061955     262.125000     296.750000      (-0.329352,0.185107) (((Agra,Arub),Amad),Adig);
  0.383450     296.750000     132.250000       (0.156477,0.575008) (((Arub,Amad),Agra),Adig);
  0.061955     296.750000     262.125000      (-0.184534,0.329624) (((Arub,Agra),Amad),Adig);
```

Read the line whose tree matches the species tree you assume. In the backbone tree of Karimi et al. (2020), Amad and Agra are sister species, so this is the first line. There D is negative and its 95% interval does not include 0, which suggests gene flow between sp 3 (Arub) and sp 1 (Amad).

### How the confidence interval is computed

The interval is obtained with a two-stage bootstrap, which resamples first the loci and then the sites within each locus:

1. **Resample loci.** Draw as many loci as the data have (here 100), with replacement. Some loci are drawn more than once and others not at all.
2. **Resample sites.** For each drawn locus, draw as many sites as it has, with replacement from the sites of that locus.
3. **Compute D.** Count the ABBA and BABA patterns in the resampled data and compute D.
4. **Repeat.** Steps 1 to 3 are repeated many times (option `--bscount`, here 1000), which gives 1000 values of D.
5. **Interval.** The values are sorted. The 95% interval runs from the value 2.5% of the way up the sorted list to the value 97.5% of the way up.

If the interval does not include 0, D differs significantly from 0 at the 5% level. The level is set with the `--alpha` switch (default 0.05). For example, `--alpha 0.01` gives a 99% interval:

```bash
bpp-tools --dstat Amad,Agra,Arub,Adig --msa baobab.phy --map baobab.map.txt --bscount 1000 --seed 10 --alpha 0.01
```

**Note:** bpp-tools sums per-site scores computed from allele frequencies, which is why the counts are not whole numbers.

**Exercise:** Now test for gene flow between Adig and Agra, the introgression of model 2 shown below. Adig is now the possible source (sp 3), so another species must take its place as the outgroup. Does the 95% interval of D include 0?

<p align="center">
  <img width="420" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/adansonia-model2.png">
</p>

#### Next: [Models of gene flow](Models-of-gene-flow)

[Day 4](https://github.com/Pas-Kapli/phylogenomics/wiki/Fourth-Day) | [ABBA-BABA](https://github.com/Pas-Kapli/phylogenomics/wiki/ABBA%E2%80%90BABA) | [Models of gene flow](https://github.com/Pas-Kapli/phylogenomics/wiki/Models-of-gene-flow) | [Parameter Estimation under the MSC-I](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-I-(Baobab-dataset)) | [Hypothesis testing](https://github.com/Pas-Kapli/phylogenomics/wiki/Hypothesis-testing-with-BPP) | [Parallelization and checkpointing](https://github.com/Pas-Kapli/phylogenomics/wiki/Parallelization-and-checkpointing) | [Contact](https://github.com/Pas-Kapli/phylogenomics/wiki/Contact-questions-support)
