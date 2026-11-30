## Background
Identifying homologous residues across genes entails aligning the genes, through the addition of gaps within the sequences so that, in the final multiple sequence alignment, the residues in each column of the alignment should have descended from the same ancestral residue.

The most commonly used methods adopt the progressive approach, including Muscle, Clustal and MAFFT. These methods first make a rough estimate of how similar each pair of sequences is and use this information to produce an approximate guide tree of relationships between sequences. They then build up the alignment by first aligning the most similar pair of sequences and progressively adding more distantly related sequences, according to the guide tree, to this fixed alignment. The major drawback of this approach is that the alignment errors early on propagate throughout the alignment of all sequences. To address this problem most of these aligners include refinement steps, in which they improve the guide tree and subsequently the alignment.

In this tutorial we will use [mafft](https://mafft.cbrc.jp/alignment/software/) that has been shown across several independent studies to perform consistently better.

## Alignment with mafft

There are three major "accuracy-oriented" algorithms for aligning with Mafft:

1. **L-INS-i** (Large - Iterative Refinement method with local pairwise alignment): Combines the local pairwise alignment method with iterative refinement and is recommended for <200 sequences. L-INS-i can align a set of sequences containing sequences flanking around one alignable domain like in the alignment below where 'X's indicate alignable residues, 'o's indicate unalignable residues and '-'s indicate gaps. **In several independent studies comparing different alignment methods, mafft L-INS-i has been shown to be the most accurate in variable conditions.** 

```
ooooooooooooooooooooooooooooooooXXXXXXXXXXX-XXXXXXXXXXXXXXX------------------
--------------------------------XX-XXXXXXXXXXXXXXX-XXXXXXXXooooooooooo-------
------------------ooooooooooooooXXXXX----XXXXXXXX---XXXXXXXooooooooooo-------
--------ooooooooooooooooooooooooXXXXX-XXXXXXXXXX----XXXXXXXoooooooooooooooooo
--------------------------------XXXXXXXXXXXXXXXX----XXXXXXX------------------
```


2. **E-INS-i** (Express - Iterative Refinement method with local pairwise alignment). This approach is suitable for sequences containing large unalignable regions in the middle of the sequences as shown in the alignment below. It is recommended for <200 sequences.

```
oooooooooXXX------XXXXooooooooooo---------------oooooooXXXXXooooooooooooooooo--oooooooooooooooo
---------XXXXX----XXXXoooooooooooooooooooooooooooooooooXXXXX-ooooooooooooooooooooooo-----------
oooooooo-XXXXX----XXXX---------------------------------XXXXX---oooooooooo--oooooooooooo--------
---------XXXXXX---XXXX---------------------------------XXXXX-----------------------------------
---------XXXXXXXXXXXXX---------------------------------XXXXX-----------------------------------
---------XX-------XXXX---------------------------------XXXXX-----------------------------------
```


3. **G-INS-i** (Global - Iterative Refinement method with global pairwise alignment): It assumes that the entire regions can be aligned and tries to align them globally using the [Needleman-Wunsch algorithm](https://en.wikipedia.org/wiki/Needleman%E2%80%93Wunsch_algorithm). It is suitable for sequences of similar lengths as shown below. 

```
XXXXXXXXXXX-XXXXXXXXXXXXXXX
XX-XXXXXXXXXXXXXXX-XXXXXXXX
XXXXX----XXXXXXXX---XXXXXXX
XXXXX-XXXXXXXXXX----XXXXXXX
XXXXXXXXXXXXXXXX----XXXXXXX
```

For more details check [here](https://mafft.cbrc.jp/alignment/software/manual/manual.html) and [here](https://mafft.cbrc.jp/alignment/software/algorithms/algorithms.html). 

We will use the L-INS-i algorithm for our alignments:

```bash
# Make sure you are in the "data" folder 
pwd
# This should return:
~/lizard-exercise/data

# If you are in the right folder run mafft

mafft --localpair --maxiterate 1000 --preservecase locus_1.fasta > locus_1.fasta.mafft

# with "--preservecase" we maintain the upper lower case of the sequences, if this is not defined mafft will convert all sequences to lower case.
```

Now let's run mafft for all our loci - this takes about **7-8 minutes**, so if you prefer, skip the loop and download the alignments instead (see *Stuck?* below):

```bash
for i in *fasta; do mafft --localpair --maxiterate 1000 --preservecase $i > $i.mafft; done
mv *mafft ../alignments
cd ../alignments
```

<details>
<summary><b>Stuck? Download the alignments</b></summary>

```bash
cd ~/lizard-exercise/alignments
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/alignments.tar.gz
tar -xvzf alignments.tar.gz
rm alignments.tar.gz
```
</details>

Use alan to display one of the alignments in the terminal:

```bash
alan locus_1.fasta.mafft
```

You will now notice that the sequences are now aligned!


## Alignment Filtering

In phylogenetics, we are interested in accurately reconstructing orthologous sequences and often aim to avoid misaligned areas that might assume false site homology that might affect phylogenetic inference. A common strategy is to filter ambiguously aligned regions. Filtering can be based on ad hoc criteria regarding alignment quality such as gappyness and sequence similarity or by retaining only the alignment positions that are robust to changes in alignment parameters. Reports on the impact of alignment trimming on the quality of downstream phylogenetic analysis vary (e.g., [Tan et al., 2015](https://academic.oup.com/sysbio/article/64/5/778/1685763), [Talavera and Castresana, 2007](https://academic.oup.com/sysbio/article/56/4/564/1682121)), and hence trimming using automated pipelines should be used cautiously.

We will use a custom Python script for a mild trimming approach that:
1. removes alignment **columns** in which more than 50% of the sequences have a gap or N (`--column_missing_threshold 0.5`),
2. discards **alignments** that are shorter than 100 positions after this trimming (`--min_alignment_length 100`),
3. removes highly divergent **sequences**, i.e., sequences whose average pairwise difference to the other sequences is >40% (`--diff_threshold 0.4`).

The script also requires the options `--missing_threshold` and `--alignment_missing_threshold`, but they are not used in the current version, i.e., there is no filter on the total amount of missing data per sequence or per alignment.

Go to the "filtered_alignments" folder and download the `filtering.py`
```bash
cd ../filtered_alignments
wget https://github.com/Pas-Kapli/CoME-Tutorials/raw/refs/heads/main/tutorial1/filtering.py
chmod +x filtering.py
```

For filtering a single alignment:
```bash
./filtering.py ../alignments/locus_10.fasta.mafft test.fasta.filtered --diff_threshold 0.4 --missing_threshold 0.5 --alignment_missing_threshold 0.5 --column_missing_threshold 0.5 --format fasta --min_alignment_length 100

rm test.fasta.filtered
```

For filtering all of the alignments with a `for loop`:
```bash
for i in ../alignments/*mafft; do ./filtering.py $i $(basename "$i").filtered --diff_threshold 0.4 --missing_threshold 0.5 --alignment_missing_threshold 0.5 --column_missing_threshold 0.5 --format fasta --min_alignment_length 100; done

mv filtering.py ../
```

<details>
<summary><b>Stuck? Download the filtered alignments</b></summary>

```bash
cd ~/lizard-exercise
wget https://github.com/Pas-Kapli/phylogenomics/raw/refs/heads/main/first-day/filtered_alignments.tar.gz
tar -xvzf filtered_alignments.tar.gz
rm filtered_alignments.tar.gz
cd filtered_alignments
```
</details>

Compare the length of an alignment before and after filtering:
```bash
for f in ../alignments/locus_*.fasta.mafft locus_*.fasta.mafft.filtered; do awk '/^>/{n++; next} n==1{l+=length($0)} END{print FILENAME, l}' $f; done
```

## **Q: How many loci, sequences and alignment columns were removed? Do you think filtering is necessary for this dataset?**

<details>
<summary><b>Show the commands for counting loci, sequences and columns</b></summary>

```bash
# run from the "filtered_alignments" folder
# Number of loci before and after filtering
ls ../alignments/*.mafft | wc -l
ls *.filtered | wc -l

# Number of sequences before and after filtering
cat ../alignments/*.mafft | grep -c ">"
cat *.filtered | grep -c ">"

# Total number of alignment columns before and after filtering
for f in ../alignments/*.mafft; do awk '/^>/{n++; next} n==1{l+=length($0)} END{print l}' $f; done | awk '{s+=$1} END{print s}'
for f in *.filtered; do awk '/^>/{n++; next} n==1{l+=length($0)} END{print l}' $f; done | awk '{s+=$1} END{print s}'
```
</details>

Next, [Gene Tree reconstruction with Maximum Likelihood](https://github.com/Pas-Kapli/phylogenomics/wiki/Maximum-Likelihood-Gene-Tree-Inference)

[Dataset](https://github.com/Pas-Kapli/phylogenomics/wiki/Dataset) | [Alignment](https://github.com/Pas-Kapli/phylogenomics/wiki/Alignment) | [Gene-Tree ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Maximum-Likelihood-Gene-Tree-Inference) | [Concatenation ML Inference](https://github.com/Pas-Kapli/phylogenomics/wiki/Concatenation%E2%80%90Partitioned-Maximum-Likelihood-inference)