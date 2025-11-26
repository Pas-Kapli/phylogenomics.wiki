## Data

The Lacertidae are the family of the wall lizards or also known as true lizards, or sometimes simply lacertas, which are native to Afro-Eurasia. It is a diverse family with about 360 species in 39 genera. They represent the most common reptile group in Europe.

There have been several attempts to unravel the relationships among the lacertid genera based on both, genetic, and morphological markers. However, most phylogenetic inference efforts to date yielded unresolved or conflicting topologies. The most problematic relationships in the family are those among the 19 Lacertini genera that mostly occur across Eurasia. All attempts to unravel the relationships among its genera resulted in topologies with small internal, and long external branches, thus, resembling a “bush”.

For our tutorial, we will use a subset of the most recent publication on the Lacertini relationships by [Garcia-Porta et al, 2019](https://www.nature.com/articles/s41467-019-11943-x). In this study, they performed RNA-seq and identified orthologous sequences based on a previously compiled set of markers across vertebrates. 

<p align="center">
  <img width="350" src="https://github.com/Pas-Kapli/phylogenomics/blob/9f007995c7283a619590b072804e05e919b790ec/lacertidae.png">
</p>

The total amount of loci was 6269 and the relevant phylogeny is shown in the Figure above in panel a. 
For practical reasons, we will use a subset of 50 loci for 20 samples corresponding to 18 species and 17 genera (compared to the original data shown in a in the figure above we have removed the two most distant outgroup _Gallotia_ and _Psammodromus_ and two problematic taxa _Hellenolacerta_ and one of the _Podarcis liolepis_ samples) .

## What makes a phylogeny difficult?

<p align="center">
  <img width="600" src="https://github.com/Pas-Kapli/phylogenomics/blob/main/challenge.png">
</p>

* Short time among speciation events (limited phylogenetic signal, incomplete lineage sorting, hybridization)
* Long time since speciation events (homoplasy, heterogeneous evolution)

## Pre-processing

Prepare the folders that we will be using throughout the tutorial

```bash
mkdir lizard-exercise
cd lizard-exercise
mkdir data alignments concatenation phylo filtered_alignments


# Enter the "data" folder and download the compressed fasta files and uncompress
cd data 
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/fasta-files.tar.gz
tar -xvzf fasta-files.tar.gz
rm fasta-files.tar.gz
```

Use [`alan`](https://github.com/mpdunne/alan) to display one of the alignments in the terminal:
```
alan locus_1.fasta
```

You will notice that the sequences are not aligned! We need to align them before moving to phylogenetic inference.

Type `:q` to exit the alan viewer.


Next, [alignment and alignment filtering](https://github.com/Pas-Kapli/phylogenomics/wiki/Alignment)


[Dataset](https://github.com/Pas-Kapli/phylogenomics/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylogenomics/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Maximum-Likelihood-Gene-Tree-Inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)