## Dataset

For the purpose of this tutorial, our dataset is a subset of baobabs (*Adansonia*) from [Karimi et al. (2020)](https://academic.oup.com/sysbio/article/69/3/462/5613901). In the original study they targeted 380 nuclear loci via hybrid enrichment but for practical reasons we will use a subset of 100 loci.

<img src="https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/Karimi2020-Fig2.png" width="900">

As an **outgroup** we use *Scleronema micranthum*. Below is the subset of species along with the number of individuals. The dataset consists of 100 loci.

<table>
<tr>
<td><b>Species</b></td>
<td><b>Acronym</b></td>
<td><b>Sequences</b></td>
</tr>
<tr>
<td><i>A. digitata</i></td>
<td>Adig</td>
<td>2</td>
</tr>
<tr>
<td><i>A. grandidieri</i></td>
<td>Agra</td>
<td>2</td>
</tr>
<tr>
<td><i>A. gregorii</i></td>
<td>Agre</td>
<td>1</td>
</tr>
<tr>
<td><i>A. madagascariensis</i></td>
<td>Amad</td>
<td>2</td>
</tr>
<tr>
<td><i>A. rubrostipa</i></td>
<td>Arub</td>
<td>2</td>
</tr>
<tr>
<td><i>S. micranthum</i></td>
<td>Smic</td>
<td>1</td>
</tr>
</table>

## Running BPP

Connect to Amazon cloud with your username and .pem file. Make sure you have changed the permission of the .pem file before connecting.

```bash
chmod 600 file.pem
ssh -i file.pem userX@IP
```

If you are running BPP on **your own PC** please follow the [Installation](Installation) instructions to obtain a BPP binary for your operating system and computer architecture.

We will use the following folder structure in your home directory:
```
`-- DAY-3
    |-- baobab
    |   |-- A00
    |   |   |-- baobab.A00.ctl
    |   |   `-- baobab.A00.msci.ctl
    |   |-- A01
    |   |   `-- baobab.A01.ctl
    |   |-- baobab.map.txt
    |   `-- baobab.phy
    `-- BPP
        `-- A01
            |-- r1
            |   `-- baobab.A01.ctl
            `-- r2
                `-- baobab.A01.ctl

9 directories, 7 files
```

Below are the steps to create the folder structure, download the data files, and copy control files to the folders where we will run BPP:

```bash
# create folder structure
cd
mkdir -p DAY-3/BPP/A01/r{1,2}

# download and extract data files
cd DAY-3
wget https://github.com/Pas-Kapli/phylogenomics/raw/main/data/baobab.tar.gz
tar zxvf baobab.tar.gz
rm baobab.tar.gz

# copy control files to the right folders
cd ~/DAY-3/BPP/A01/
cp ../../baobab/A01/baobab.A01.ctl r1
cp ../../baobab/A01/baobab.A01.ctl r2
```

You can check if your folder structure resembles the one described above using the commands:
```bash
cd ~/DAY-3
tree --charset=ascii
```

Now check that the BPP control files in the `DAY-3/BPP/A01/r1` and `DAY-3/BPP/A01/r2` point to the right PHYLIP (sequence alignment) and map files. They should have the following form:

```
 seqfile = ../../../baobab/baobab.phy
Imapfile = ../../../baobab/baobab.map.txt
```

You can check by:
```bash
cd ~/DAY-3/BPP/A01/
cat r1/baobab.A01.ctl
cat r2/baobab.A01.ctl
```
You can use the available editors to open the file, e.g.
```bash
# vi/vim editor
vi r1/baobab.A01.ctl

#emacs
emacs r1/baobab.A01.ctl

# nano or pico
nano r1/baobab.A01.ctl
pico r1/baobab.A01.ctl
```

Note: In case you open the vi/vim editor accidentally and don't know how to get out, press ESC a few times and then type `:q!`.

Finally, run bpp:

```bash
cd ~/DAY-3/BPP/A01/r1
bpp --cfile baobab.A01.ctl
```
If you run into problems with core pinning, or BPP exits with the error: "Error while pinning thread to core." then try running BPP with the `--no-pin` option:

```bash
bpp --no-pin --cfile baobab.A01.ctl
```

Typically, we need to make at least two independent runs (with different starting seeds) in order to check for convergence. We will compare runs when they finish.

For each A01 run, BPP will create the following files:
|           Filename            |                 Description                  |
| ----------------------------- | -------------------------------------------- |
| `JOBNAME.mcmc.txt`            | MCMC sample file                             |
| `JOBNAME.txt`                 | Output file (log of screen output)           |
| `JOBNAME.SeedUsed`            | Seed used for this run                       |
| `JOBNAME.compressed-aln.phy`  | Alignments with compressed site patterns     |

where `JOBNAME` is the label provided in the `jobname` control file option.

**Optional:** To make the second run, open a new terminal and connect to the server again (the first run keeps your first terminal busy until it finishes), then start BPP in the `r2` folder. The control file has `seed = -1`, so each run starts from a different random seed.

```bash
cd ~/DAY-3/BPP/A01/r2
bpp --cfile baobab.A01.ctl
```

### :zzz: Synchronization point: Make sure everybody reached this stage
***


## Output screen

The output displayed on the screen is also saved in a file named according to the `jobname` option specified in the control file, with a `.txt` extension. For instance, if `jobname = long-run`, the output file will be named `long-run.txt`. See a sample [output file](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out.baobab.A01.txt) for the Baobab dataset.

**Important note:** The output shown here will differ from the output of your run. The discrepancies can be attributed to several factors. One major reason is the variance due to different seeds used for the pseudorandom number generator. However, a more crucial distinction lies in the scale of the runs. The output presented here is from a longer run with the following settings:
```
burnin = 50000
sampfreq = 5
nsample = 100000
```
This configuration results in a total of `burnin + sampfreq * nsample = 550,000` MCMC steps, with 100,000 samples collected. In contrast, your current runs are smaller in scale, with settings:

```
burnin = 50000
sampfreq = 2
nsample = 50000
```
This corresponds to 150,000 MCMC steps, with 50,000 samples collected. As a result, the burn-in makes up a larger share of your run, and the first progress line on your screen reads -45% instead of the -5% shown here.

**The first part of the output summarizes the input data**. In particular there is a short description of the data for each locus, followed by a line reporting that the alignments were written in compressed form to the file `JOBNAME.compressed-aln.phy`: i.e. sites with the same likelihood according to the specified substitution model are collapsed into a single site and a weight (number of times observed) is set for each such cluster of sites.

```
Analysis started at: Tue Dec  1 16:20:01 2026
Using BPP version: 4.8.7
pver sha1: a84db12a15c6d7350cc3f9510a6d790972400af1
Command: bpp --cfile baobab.A01.ctl 

Seed: 1291980393 (randomly generated)
Initial species tree: (((Agra, (Smic,Amad)),(Adig,Agre)),Arub);

 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
     3 |  JC69 |        10 |   5945 |            4532 |        103 |      Fixed 
.
.
.
    98 |  JC69 |        10 |   1110 |             231 |         34 |      Fixed 
    99 |  JC69 |        10 |   2487 |            1310 |         65 |      Fixed 
   100 |  JC69 |        10 |   1443 |             612 |         33 |      Fixed 

Writing multilocus alignments with compressed site patterns in baobab.compressed-aln.phy


Per-locus sequences in data and 'species&tree' tag:
C.File | Data |                Status                | Population
-------+------+--------------------------------------+-----------
     3 |    2 | [OK]                                 | Adig      
     2 |    2 | [OK]                                 | Agra      
     1 |    1 | [OK]                                 | Agre      
     2 |    2 | [OK]                                 | Amad      
     2 |    2 | [OK]                                 | Arub      
     1 |    1 | [OK]                                 | Smic      


Initial MSC density and log-likelihood of observing data:
log-PG0 = 3877.098047   log-L0 = -483622.961673

0:00 taken to read and process data..
Restarting timer...
```

The next part provides a description of the values printed on screen during the MCMC run.
BPP prints many values on screen which we can cluster into three categories:
1. The first column is a progress indicator with the percentage of the completed MCMC run. Negative progress means we are still in the burn-in.
2. The next block of columns shows the acceptance proportions for each activated MCMC move. In our case we have 9 active proposals.
3. The remaining columns indicate information about the chain at that point in the run, e.g. running means for the root theta and tau, sum of gene tree log-densities, and mean log-likelihood.

If `finetune` was set to 1, BPP will adjust step-length values during burn-in, such that acceptance proportions (Pjump) are around 30%.

BPP typically does four rounds of adjustments and prints on screen the *Current Pjump* (acceptance proportions for each enabled MCMC move at that step), *Current finetune* (step-lengths at that step) and *New finetune* (the new adjusted step-lengths).

```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
   th1: species tree theta proposal (tips)   (sliding window)
   th2: species tree theta proposal (inner)  (sliding window)
   thg: species tree theta proposal (inner)  (gibbs sampler)
   tau: species tree tau proposal
   mix: mixing proposal
 stree: Sspr (0.8000) & Ssnl (0.2000)
theta1: root node mean theta
  tau1: root node mean tau
log-PG: log-probability of gene trees (MSC)
 log-L: mean log-L of observing data

     |              Acceptance proportions              |
Prgs | Gage Gspr  th1  th2  thg  tau  mix   Sspr   Ssnl | theta1    tau1       log-PG          log-L
---------------------------------------------------------------------------------------------------

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32842 0.40948 0.71703 0.64146 0.08512 0.00608
Current finetune:  5.00000 0.00100 0.00050 0.00200 0.00100 0.30000
New finetune:      5.56503 0.00147 0.00206 0.00622 0.00026 0.00562

=> 'finetune = 1 Gage:5.565026 Gspr:0.001471 th1:0.002060 th2:0.006217 tau:0.000264 mix:0.005623'

  -5%  0.33 0.34 0.20 0.25 0.96 0.28 0.64 0.0508 0.0000   0.0344  0.0131   3548.71974  -451080.19697  3:50

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32905 0.33807 0.20460 0.25257 0.27842 0.64480
Current finetune:  5.56503 0.00147 0.00206 0.00622 0.00026 0.00562
New finetune:      6.20829 0.00170 0.00135 0.00511 0.00024 0.01768

=> 'finetune = 1 Gage:6.208292 Gspr:0.001696 th1:0.001346 th2:0.005111 tau:0.000242 mix:0.017684'


                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32867 0.31194 0.35702 0.30904 0.31070 0.27064
Current finetune:  6.20829 0.00170 0.00135 0.00511 0.00024 0.01768
New finetune:      6.91629 0.00178 0.00166 0.00529 0.00025 0.01571

=> 'finetune = 1 Gage:6.916287 Gspr:0.001775 th1:0.001659 th2:0.005292 tau:0.000252 mix:0.015713'

   0%  0.33 0.30 0.28 0.30 0.96 0.30 0.31 0.0379 0.0000   0.0347  0.0129   3543.26438  -451079.33582  7:41

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32870 0.30383 0.27792 0.30096 0.30048 0.30728
Current finetune:  6.91629 0.00178 0.00166 0.00529 0.00025 0.01571
New finetune:      7.70579 0.00180 0.00152 0.00531 0.00025 0.01616

=> 'finetune = 1 Gage:7.705789 Gspr:0.001802 th1:0.001520 th2:0.005312 tau:0.000253 mix:0.016159'

   5%  0.33 0.30 0.32 0.31 0.96 0.30 0.30 0.0278 0.0000   0.0345  0.0131   3559.68594  -451079.70635  11:33
  10%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0317 0.0000   0.0344  0.0131   3573.91437  -451079.70802  15:24
  15%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0350 0.0000   0.0344  0.0131   3549.33912  -451079.82721  19:16
  20%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0357 0.0000   0.0345  0.0131   3517.79095  -451079.41429  23:07
  25%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0358 0.0000   0.0345  0.0131   3532.28586  -451079.53304  26:59
  30%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0347 0.0000   0.0345  0.0131   3530.27425  -451079.78277  30:50
  35%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0333 0.0000   0.0345  0.0131   3522.45118  -451079.58416  34:41
  40%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0325 0.0000   0.0345  0.0131   3481.26409  -451079.50138  38:33
  45%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0322 0.0000   0.0345  0.0131   3534.47205  -451079.51807  42:24
  50%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0320 0.0000   0.0345  0.0131   3552.28947  -451079.46584  46:16
  55%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0319 0.0000   0.0345  0.0131   3547.19650  -451079.47001  50:07
  60%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0320 0.0000   0.0345  0.0131   3560.71893  -451079.54718  53:58
  65%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0319 0.0000   0.0345  0.0130   3534.21995  -451079.44800  57:49
  70%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0315 0.0000   0.0345  0.0130   3529.70088  -451079.47961  1:01:40
  75%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0311 0.0000   0.0345  0.0130   3548.17735  -451079.43580  1:05:32
  80%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0311 0.0000   0.0345  0.0131   3570.11325  -451079.50144  1:09:23
  85%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0307 0.0000   0.0345  0.0131   3527.29221  -451079.55268  1:13:14
  90%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0305 0.0000   0.0345  0.0131   3518.09356  -451079.52304  1:17:05
  95%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0305 0.0000   0.0345  0.0131   3514.24089  -451079.47797  1:20:41
 100%  0.33 0.30 0.31 0.31 0.96 0.30 0.30 0.0306 0.0000   0.0345  0.0130   3493.62908  -451079.37442  1:24:01

1:24:01 spent in MCMC
```
**Note:** After each round of step length optimization, BPP outputs a line with the optimized step length values. This line can be directly incorporated into your control file for improved performance:

```
finetune = 1 Gage:7.705789 Gspr:0.001802 th1:0.001520 th2:0.005312 tau:0.000253 mix:0.016159
```
To improve convergence rate in subsequent runs, replace the existing `finetune` line in your control file with the updated line containing the adjusted values, and re-run BPP.

In the last part of the output, BPP summarizes the MCMC sample. There are four sections:

```
Species in order:
   1. Adig
   2. Agra
   3. Agre
   4. Amad
   5. Arub
   6. Smic

(A) Best trees in the sample (10 distinct trees in all)
    37770  0.37770  0.37770 (((Adig, (Agra, (Amad, Arub))), Agre), Smic);
    36264  0.36264  0.74033 (((Adig, Agre), (Agra, (Amad, Arub))), Smic);
    14210  0.14210  0.88243 ((Adig, ((Agra, (Amad, Arub)), Agre)), Smic);
     4671  0.04671  0.92914 (((Adig, ((Agra, Amad), Arub)), Agre), Smic);
     3804  0.03804  0.96718 (((Adig, Agre), ((Agra, Amad), Arub)), Smic);
     2052  0.02052  0.98770 ((Adig, (((Agra, Amad), Arub), Agre)), Smic);
      556  0.00556  0.99326 (((Adig, ((Agra, Arub), Amad)), Agre), Smic);
      525  0.00525  0.99851 (((Adig, Agre), ((Agra, Arub), Amad)), Smic);
      148  0.00148  0.99999 ((Adig, (((Agra, Arub), Amad), Agre)), Smic);
        1  0.00001  1.00000 (((Adig, Agre), (Agra, (Amad, Smic))), Arub);

(B) Best splits in the sample of trees (11 splits in all)
100000 0.999990  010110
100000 0.999990  111110
 88244 0.882431  000110
 42997 0.429966  110110
 40594 0.405936  101000
 16410 0.164098  011110
 10527 0.105269  010100
  1229 0.012290  010010
     1 0.000010  111101
     1 0.000010  010101
     1 0.000010  000101

(C) Majority-rule consensus tree
((Adig, (Agra, (Amad, Arub) #0.882431) #0.999990, Agre) #0.999990, Smic);

(D) Best tree (or trees from the mastertree file) with support values
(((Adig, (Agra, (Amad, Arub) #0.882431) #0.999990) #0.429966, Agre) #0.999990, Smic);   [P = 0.377696]
```

The 'Species in order:' section will be useful for the Part (B).

**Part (A) lists the best trees in the sample** (species trees) sorted in descending order of their posterior probabilities. There are four columns for each record (tree):
1. The number of times (frequency) the species tree appears in the MCMC sample
2. The posterior probability of the tree, i.e. its frequency over the number of samples in the MCMC file (`nsample`+1).
3. The cumulative posterior probability of all previous (better) trees including the current one, i.e. the sum of posteriors upto that line.
4. The species tree in newick notation.

The two best trees differ on the placement of Agre and are illustrated below:
```
    37770  0.37770  0.37770 (((Adig, (Agra, (Amad, Arub))), Agre), Smic);
    36264  0.36264  0.74033 (((Adig, Agre), (Agra, (Amad, Arub))), Smic);
```
![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/baobab-A01.png)

The red annotations indicate the differences between the two trees.

**Part (B) shows the best splits in the sample of trees** along with their posterior probabilities. Each split, often referred to as a *bipartition*, is defined by a specific branch in the tree. Removing this branch divides the tree into two distinct components or subgraphs, thereby partitioning the taxa into two distinct sets.
The figure below illustrates the concept of bipartitions (or splits):
 
![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/tree-5-bipart.png)


Back to the BPP output. There are three columns:

1. **Frequency of the split**  
   The number of times a given split appears in the MCMC sample.  
   BPP computes this by constructing bipartitions for each tree in the sample and tallying their occurrences.

2. **Posterior probability of the split**  
   The posterior probability is simply the frequency divided by the total number of trees (samples) in the MCMC file.  
   This provides a Bayesian measure of support (confidence) for that split.

3. **Bipartition in bit-vector format**  
   The split is encoded as a bit-vector, where each position corresponds to a taxon and takes value 0 or 1 depending on which side of the bipartition the taxon falls.  
   The order of taxa is specified above the Part A output.  
   In this example, the taxon order is: `Adig, Agra, Agre, Amad, Arub, Smic`.

| Frequency | Posterior probability | Bit-encoded bipartition |     Taxa encoded bipartition     |
| :-------: | :-------------------: | :---------------------: | :------------------------------: |
|  100000   |       0.999990        |        010110           | Adig,Agre,Smic \| Agra,Amad,Arub |
|  100000   |       0.999990        |        111110           | Smic \| Adig,Agra,Agre,Amad,Arub |
|   88244   |       0.882431        |        000110           | Adig,Agra,Agre,Smic \| Amad,Arub |
|   42997   |       0.429966        |        110110           | Agre,Smic \| Adig,Agra,Amad,Arub |
|   40594   |       0.405936        |        101000           | Agra,Amad,Arub,Smic \| Adig,Agre |
|   16410   |       0.164098        |        011110           | Adig,Smic \| Agra,Agre,Amad,Arub |
|   10527   |       0.105269        |        010100           | Adig,Agre,Arub,Smic \| Agra,Amad |
|    1229   |       0.012290        |        010010           | Adig,Agre,Amad,Smic \| Agra,Arub |
|       1   |       0.000010        |        111101           | Adig,Agra,Agre,Amad,Smic \| Arub |
|       1   |       0.000010        |        010101           | Adig,Agre,Arub \| Agra,Amad,Smic |
|       1   |       0.000010        |        000101           | Adig,Agra,Agre,Arub \| Amad,Smic |

**Exercise:** Calculate the RF distance between the two best trees (Tree 1 and Tree 2 in the figure above). 

**Part (C) presents the majority-rule consensus tree** in newick format. This tree is constructed by amalgamating all splits with frequency exceeding 50%. This criterion ensures that only the most robust and well-supported splits contribute to the final consensus tree. However, in cases where the available data do not provide sufficient information, the majority-rule consensus tree might contain multifurcations, which indicate instances where the data lack the necessary detail to resolve the corresponding clades. For example, the first bipartition (010110) tells us that Agra, Amad, and Arub appeared in the same clade in all but one of the samples.

```
(C) Majority-rule consensus tree
((Adig, (Agra, (Amad, Arub) #0.882431) #0.999990, Agre) #0.999990, Smic);
```

**Part (D) shows the best tree from the MCMC sample file** in newick format and its posterior probability from Part A. This tree is bifurcating as it comes from the sample file, and has support values on each inner node. The support value represents the frequency of the split (Part B) defined by its parental node.

```
(D) Best tree (or trees from the mastertree file) with support values
(((Adig, (Agra, (Amad, Arub) #0.882431) #0.999990) #0.429966, Agre) #0.999990, Smic);   [P = 0.377696]
```

## Sample result files

Below are some results from our runs. 
<table>
<tr>
  <td rowspan=2><b>#</b></td><td colspan=2><b>Long run</b></td><td colspan=2><b>Short run</b></td>
</tr>
<tr>
  <td><b>Output</b></td><td><b>Tarball</b></td><td><b>Output</b></td><td><b>Tarball</b></td>
</tr>
<tr>
  <td>1</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A01.r1.txt">out.long.A01.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.long.r1.tar.gz">A01.long.r1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A01.r1.txt">out.short.A01.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.short.r1.tar.gz">A01.short.r1.tar.gz</a></td>
</tr>
<tr>
  <td>2</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A01.r2.txt">out.long.A01.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.long.r2.tar.gz">A01.long.r2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A01.r2.txt">out.short.A01.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.short.r2.tar.gz">A01.short.r2.tar.gz</a></td>
</tr>
<tr>
  <td>3</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A01.r3.txt">out.long.A01.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.long.r3.tar.gz">A01.long.r3.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A01.r3.txt">out.short.A01.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.short.r3.tar.gz">A01.short.r3.tar.gz</a></td>
</tr>
<tr>
  <td>4</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A01.r4.txt">out.long.A01.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.long.r4.tar.gz">A01.long.r4.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A01.r4.txt">out.short.A01.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A01.short.r4.tar.gz">A01.short.r4.tar.gz</a></td>
</tr>

</table>

#### Next: [Parameter Estimation with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-(Baobab-dataset)) 
[Day 3](https://github.com/Pas-Kapli/phylogenomics/wiki/Third-Day) | [Species Tree Inference with Astral](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-Tree-inference-with-Astral) | [BPP assumptions](https://github.com/Pas-Kapli/phylogenomics/wiki/BPP-assumptions-models-and-input-files) | [BPP control file](https://github.com/Pas-Kapli/phylogenomics/wiki/Control-file-format-and-options) | [Species Tree Inference with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)) | [Parameter Estimation with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-(Baobab-dataset)) 
