[Astral](https://github.com/smirarab/ASTRAL) is a species tree inference program that takes as input a set of pre-computed unrooted gene-trees. Astral is statistically consistent under the multi-species coalescent model and it is therefore often used as an alternative to the concatenation approach for assessing whether the case under study might be affected by the Anomaly Zone. 

Download the [data](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)#dataset):

```bash
mkdir baobap-astral
cd baobap-astral

#Download the data in the new folder
wget https://github.com/Pas-Kapli/phylogenomics/raw/main/data/baobap-loci.tar.gz
tar -xvzf baobap-loci.tar.gz
rm baobap-loci.tar.gz
```

Astral runs in two steps:

## **Step 1:** Estimation of the gene-trees. 

We saw how to do that on the [first day](https://github.com/Pas-Kapli/phylogenomics/wiki/First-Day) of the workshop:

```bash
# This will take about 2 minutes
for i in locus-*.phy; do iqtree2 -m GTR+G -s $i; done

#Collect all the ML trees in a single file 
cat *treefile > baobap-mltrees.txt 

#Create a new folder
mkdir species-tree

#Move your trees in the new folder
mv baobap-mltrees.txt species-tree
cd species-tree

#Or download the file with the trees in the "species-tree" folder if you prefer:
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/data/baobap-mltrees.txt
```

## **Step 2:** Tree inference with astral.

### **Input files**
Astral requires primarily one input file, a simple text file with all the gene-trees in newick format like the one we created above. 
However, if the dataset contains multiple individuals from the same species it is also helpful to include a "mapping file" with the following format:

```
species_name [number of individuals] individual_1 individual_2 ...

species_name:individual_1,individual_2,...
```

Particularly for the baobabs the map file looks like this:
```
Adig:Adi001,Adi002
Agra:Aga001,Aga002	
Agre:Age001	
Amad:Ama006,Ama018	
Arub:Aru001,Aru127	
Smic:Smi165	
``` 

Download it as follows:
```bash
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/data/baobab.Astral.map.txt
```

### Running Astral
Having the map file ("baobab.Astral.map.txt") and the input gene-trees ("baobap-mltrees.txt"), we can now run Astral:

```bash
astral -i baobap-mltrees.txt -o baobap-astral.tre -a baobab.Astral.map.txt 2> baobap-astral.log
```
You can visualize the astral tree on your computer using e.g. seaview or figtree

On the server you can visualise it with
```bash
newick-tools --ascii --tree baobap-astral.tre --no-align-labels
```

## Astral Output

### Newick tree
The output file of Astral is an unrooted newick tree and can be viewed with any tree viewer such as Seaview, Figtree etc. 

### Branch lengths
The branch lengths in the tree are in coalescent units, i.e., a direct measure of the amount of discordance in the gene trees. As such, they are prone to underestimation because of statistical noise in gene tree estimation.
They are sensible only for internal branches and those terminal branches that correspond to species with more than one individuals sampled.

### Support values
Branch support values measure the support for a quadripartition (the four clusters around a branch) and not the bipartition, as is commonly done.

A plethora of re-implementations of the original Astral approach have been recently published in the [ASTER package](https://academic.oup.com/mbe/article/42/8/msaf172/8203509?login=false)


**Q: is your Astral tree compatible with the tree [here](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)#dataset)**


#### Next: [BPP assumptions](https://github.com/Pas-Kapli/phylogenomics/wiki/BPP-assumptions-models-and-input-files)

[Day 3](https://github.com/Pas-Kapli/phylogenomics/wiki/Third-Day) | [Species Tree Inference with Astral](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-Tree-inference-with-Astral) | [BPP assumptions](https://github.com/Pas-Kapli/phylogenomics/wiki/BPP-assumptions-models-and-input-files) | [BPP control file](https://github.com/Pas-Kapli/phylogenomics/wiki/Control-file-format-and-options) | [Species Tree Inference with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)) | [Parameter Estimation with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-(Baobab-dataset)) 