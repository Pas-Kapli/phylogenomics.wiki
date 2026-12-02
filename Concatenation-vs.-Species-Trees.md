So far we have seen how to estimate phylogenies in a Maximum Likelihood and Bayesian Inference context either with single loci or multiple concatenated loci. In concatenation, the underlying assumption is that all loci reflect the same speciation history. However, that's not always the truth. Often gene trees reflect alternative evolutionary scenarios due to processes such as incomplete lineage sorting (ILS), gene flow or paralog sampling. Under such circumstances, concatenation approaches are not suitable and are prone to producing erroneous results (e.g. in the anomaly zone). The methods that implement the multi-species coalescent model accommodate gene tree incongruence due to ILS.



<p align="center">
  <img width="700" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/ConcatVsSpecies.jpg">
</p>

Schematic of the concatenation and coalescent paradigms in phylogenetics. 

At the top is depicted a multilocus data set consisting of five species (A–E) and four genes (1–4). On the left is indicated the classic supermatrix approach, in which all genes are concatenated to produce a single supergene, which is then subjected to phylogenetic analysis by classical or updated traditional algorithms, like the ones we used so far, i.e., [RAxML](https://academic.oup.com/bioinformatics/article/35/21/4453/5487384?login=true), [IQTree](https://academic.oup.com/mbe/article/37/5/1530/5721363?login=true) and [MrBayes](https://academic.oup.com/sysbio/article/61/3/539/1674894?login=true). Although the resulting tree at the lower left is in truth a gene tree, it is often called a species tree or phylogeny because it is the result of analysis of a complete data set. 

In the centre is depicted a class of species tree (coalescent) methods in which both gene trees and species trees are estimated concurrently according to multilocus sequence data, priors, and a multispecies coalescent likelihood model. Examples of algorithms estimating species trees in this way include [BPP](https://academic.oup.com/mbe/article/35/10/2585/5057515?login=true) that we will use in this tutorial and [*BEAST](https://academic.oup.com/mbe/article/27/3/570/999753?login=true). 

On the right are depicted so-called two-step species tree methods, in which gene trees are first estimated using classical approaches and then used as input data to estimate a species tree using algorithms such as [Astral](https://academic.oup.com/bioinformatics/article/30/17/i541/200803?login=true) that we will use in this tutorial.

_Figure and caption (edited) from [Liu et al., 2015](https://nyaspubs.onlinelibrary.wiley.com/doi/full/10.1111/nyas.12747)_

#### Next: [Species Tree Inference with Astral](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-Tree-inference-with-Astral)

[Day 3](https://github.com/Pas-Kapli/phylogenomics/wiki/Third-Day) | [Species Tree Inference with Astral](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-Tree-inference-with-Astral) | [BPP assumptions](https://github.com/Pas-Kapli/phylogenomics/wiki/BPP-assumptions-models-and-input-files) | [BPP control file](https://github.com/Pas-Kapli/phylogenomics/wiki/Control-file-format-and-options) | [Species Tree Inference with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)) | [Parameter Estimation with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-(Baobab-dataset)) 