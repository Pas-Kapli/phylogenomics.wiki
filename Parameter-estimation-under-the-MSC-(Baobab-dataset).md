## Running BPP

We will estimate **divergence times** and **population size** parameters using Tree 1 from the A01 analysis:
![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/tree1.png)

Connect to the Amazon cloud using your username and the .pem file. Make sure you have adjusted the .pem file permissions before connecting.

```bash
chmod 600 file.pem
ssh -i file.pem userX@IP
```

If you are running BPP on your local computer, follow the [Installation](https://github.com/Pas-Kapli/phylogenomics/wiki/Installation) instructions to obtain a BPP binary compatible with your operating system and computer architecture.

We will use the following folder structure, inside the folder `DAY-3` in your home directory:
```
.
|-- baobab
|   |-- A00
|   |   |-- baobab.A00.ctl
|   |   `-- baobab.A00.msci.ctl
|   |-- A01
|   |   `-- baobab.A01.ctl
|   |-- baobab.map.txt
|   `-- baobab.phy
`-- BPP
    |-- A00
    |   |-- r1
    |   |   `-- baobab.A00.ctl
    |   `-- r2
    |       `-- baobab.A00.ctl
    `-- A01
        |-- r1
        |   `-- baobab.A01.ctl
        `-- r2
            `-- baobab.A01.ctl

11 directories, 9 files
```
The steps below outline how to create the folder structure and copy the control files into the appropriate directories for running BPP. The section for downloading and extracting data files is commented out, as this step has already been completed.

```bash
# create folder structure
cd
mkdir -p DAY-3/BPP/A00/r{1,2}

# download and extract data files (we already did this)
# cd DAY-3
# wget https://github.com/Pas-Kapli/phylogenomics/raw/main/data/baobab.tar.gz
# tar zxvf baobab.tar.gz
# rm baobab.tar.gz

# copy control files to the right folders
cd ~/DAY-3/BPP/A00/
cp ../../baobab/A00/baobab.A00.ctl r1
cp ../../baobab/A00/baobab.A00.ctl r2
```
To verify that your folder structure matches the one described above, use the following commands:

```bash
cd ~/DAY-3
tree --charset=ascii
```
Your listing will also show the output files of your A01 runs (in `BPP/A01/r1`, and in `BPP/A01/r2` if you made the second run), so `tree` will report more than 9 files.

Ensure that the BPP control files in `DAY-3/BPP/A00/r1` and `DAY-3/BPP/A00/r2` reference the correct PHYLIP (sequence alignment) and map files. The `seqfile` and `imapfile` fields should follow the structure shown below:

```
 seqfile = ../../../baobab/baobab.phy
Imapfile = ../../../baobab/baobab.map.txt
```
You can confirm this by running the following commands:

```bash
cd ~/DAY-3/BPP/A00/
cat r1/baobab.A00.ctl
cat r2/baobab.A00.ctl
```

You can open the file using any of the available editors, such as:
```bash
# vi/vim editor
vi r1/baobab.A00.ctl

# emacs editor
emacs r1/baobab.A00.ctl

# nano or pico editor
nano r1/baobab.A00.ctl
pico r1/baobab.A00.ctl
```
**Note:** If you accidentally open the `vi` or `vim` editor and are unsure how to exit, press `ESC` a few times and then type `:q!` to quit without saving.


Finally, to run BPP, use the following commands:

```bash
cd ~/DAY-3/BPP/A00/r1
bpp --cfile baobab.A00.ctl
```

If you encounter issues with core pinning or see the error message: "Error while pinning thread to core." try running BPP with the `--no-pin` option:

```bash
bpp --no-pin --cfile baobab.A00.ctl
```
We need to run at least two independent analyses (with different starting seeds) in order to check for convergence. We will compare runs when they finish.

For each A00 run, BPP will create the following files:
|            Filename            |                      Description                    |
| ------------------------------ | --------------------------------------------------- |
| `JOBNAME.mcmc.txt`             | MCMC sample file                                    |
| `JOBNAME.txt`                  | Output file (log of screen output)                  |
| `JOBNAME.SeedUsed`             | Seed used for this run                              |
| `JOBNAME.conditional_a1b1.txt` | Theta estimates from using conditionals (NEW)       |
| `JOBNAME.FigTree.tre`          | Output tree with parameters to be used with FigTree |
| `JOBNAME.pdf`                  | Tree visualization in PDF format                    |
| `JOBNAME.compressed-aln.phy`   | Alignments with compressed site patterns            |

where `JOBNAME` is the label provided in the `jobname` control file option.

**Optional:** To make the second run, open a new terminal and connect to the server again (the first run keeps your first terminal busy until it finishes), then start BPP in the `r2` folder. The control file has `seed = -1`, so each run starts from a different random seed.

```bash
cd ~/DAY-3/BPP/A00/r2
bpp --cfile baobab.A00.ctl
```

### :zzz: Synchronization point: Make sure everybody reached this stage :zzz:
***

## Output screen

The output displayed on the screen is also saved in a file named according to the `jobname` option specified in the control file, with a `.txt` extension. For instance, if `jobname = long-run`, the output file will be named `long-run.txt`. See a sample [output file](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out.baobab.A00.txt) for the Baobab dataset.


**Important note:** The output shown here will differ from the output of your run. The discrepancies can be attributed to several factors. One major reason is the variance due to different seeds used for the pseudorandom number generator. However, a more crucial distinction lies in the scale of the runs. The output presented here is from a run with the following settings:
```
burnin = 50000
sampfreq = 5
nsample = 100000
```
This configuration results in a total of `burnin + sampfreq * nsample = 550,000` MCMC steps, with 100,000 samples stored in the MCMC file. In contrast, your current runs are smaller in scale, with settings:

```
burnin = 50000
sampfreq = 2
nsample = 50000
```
This corresponds to 150,000 MCMC steps, with 50,000 samples stored.


**The first part of the output provides a summary of the input data**. It includes a brief description of the data for each locus, followed by a line reporting that the alignments were written in compressed form to the file `JOBNAME.compressed-aln.phy`. In this compressed format, sites with identical likelihoods according to the specified substitution model are collapsed into a single site, and a weight (the number of times observed) is assigned to each cluster of such sites.

```
Analysis started at: Tue Dec  1 16:20:01 2026
Using BPP version: 4.8.7
pver sha1: a84db12a15c6d7350cc3f9510a6d790972400af1
Command: bpp --cfile baobab.A00.ctl 

Seed: 1501417167 (randomly generated)
Initial species tree: (((Adig, (Agra, (Amad, Arub))), Agre), Smic);

 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |        10 |    960 |              12 |         19 |      Fixed 
     2 |  JC69 |        10 |    933 |              72 |         18 |      Fixed 
     3 |  JC69 |        10 |   5945 |            4532 |        103 |      Fixed 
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
log-PG0 = 3824.247272   log-L0 = -476483.768819

0:00 taken to read and process data..
Restarting timer...
```

**The next part provides a description of the values printed on screen during the MCMC run**.
BPP prints several values on the screen, which we can grouped into three categories:
1. **Progress Indicator:** The first column shows the percentage of the completed MCMC run. A negative value indicates that the burn-in phase is still ongoing.
2. **Acceptance Proportions:** The following set of columns displays the acceptance proportions for each active MCMC move. In our case, there are seven active proposals.
3. **Chain Information:** The remaining columns provide details about the chain at that point in the run. This includes running means for three thetas and three taus, the sum of gene tree log-densities, and the mean log-likelihood.

If the `finetune` option is set to 1, BPP will optimize the step-length values during burn-in to ensure that acceptance proportions (Pjump) are around 30%.

BPP typically performs four rounds of optimization, during which it prints the following on the screen: 
- **Current Pjump:** The acceptance proportions for each active MCMC move at that step.
- **Current finetune**: The step-length/tuning parameters at that step..
- **New finetune**: The newly optimized tuning parameter values.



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
theta1: mean theta of node 1
theta2: mean theta of node 2
theta3: mean theta of node 4
  tau1: mean tau of node 6
  tau2: mean tau of node 7
  tau3: mean tau of node 8
log-PG: log-probability of gene trees (MSC)
 log-L: mean log-L of observing data

     |       Acceptance proportions       |
Prgs | Gage Gspr  th1  th2  thg  tau  mix | theta1 theta2 theta3    tau1   tau2   tau3       log-PG          log-L
------------------------------------------------------------------------------------------------------------------

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32783 0.41050 0.71597 0.62919 0.07835 0.00608
Current finetune:  5.00000 0.00100 0.00050 0.00200 0.00100 0.30000
New finetune:      5.55312 0.00148 0.00205 0.00596 0.00024 0.00562

=> 'finetune = 1 Gage:5.553121 Gspr:0.001476 th1:0.002052 th2:0.005959 tau:0.000243 mix:0.005623'

  -5%  0.33 0.34 0.20 0.25 0.96 0.31 0.65   0.0061 0.0054 0.0045  0.0127 0.0050 0.0048   3523.48390  -451077.24953  3:30

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32795 0.33654 0.20276 0.25067 0.31331 0.65272
Current finetune:  5.55312 0.00148 0.00205 0.00596 0.00024 0.00562
New finetune:      6.17007 0.00169 0.00133 0.00486 0.00026 0.01818

=> 'finetune = 1 Gage:6.170075 Gspr:0.001692 th1:0.001328 th2:0.004859 tau:0.000255 mix:0.018184'


                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32808 0.31191 0.37170 0.31280 0.30075 0.26104
Current finetune:  6.17007 0.00169 0.00133 0.00486 0.00026 0.01818
New finetune:      6.85867 0.00177 0.00172 0.00510 0.00026 0.01551

=> 'finetune = 1 Gage:6.858674 Gspr:0.001771 th1:0.001721 th2:0.005103 tau:0.000256 mix:0.015513'

   0%  0.33 0.30 0.26 0.30 0.96 0.29 0.33   0.0060 0.0054 0.0045  0.0131 0.0049 0.0048   3524.47060  -451078.54540  7:00

                     Gage    Gspr     th1     th2     tau     mix  
Current Pjump:     0.32819 0.30390 0.26436 0.30493 0.29435 0.32536
Current finetune:  6.85867 0.00177 0.00172 0.00510 0.00026 0.01551
New finetune:      7.62730 0.00180 0.00149 0.00520 0.00025 0.01707

=> 'finetune = 1 Gage:7.627301 Gspr:0.001798 th1:0.001490 th2:0.005201 tau:0.000251 mix:0.017073'

   5%  0.33 0.30 0.32 0.30 0.96 0.30 0.28   0.0060 0.0054 0.0045  0.0132 0.0049 0.0048   3529.12660  -451080.32517  10:30
  10%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0131 0.0049 0.0048   3489.64813  -451078.95542  14:00
  15%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3537.05154  -451078.79559  17:30
  20%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3526.33758  -451079.20201  21:00
  25%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3543.20870  -451078.62311  24:30
  30%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3502.33545  -451079.15046  28:01
  35%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3584.76566  -451079.23176  31:31
  40%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0131 0.0049 0.0048   3527.58984  -451079.34942  35:01
  45%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3526.41653  -451079.26873  38:31
  50%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3504.74684  -451079.20748  42:01
  55%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3520.93050  -451079.15307  45:32
  60%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3537.46994  -451079.17692  49:02
  65%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3541.39794  -451079.03636  52:32
  70%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3558.26335  -451079.08790  56:02
  75%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3540.92180  -451079.07940  59:32
  80%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3493.58599  -451079.04004  1:03:03
  85%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3572.90846  -451079.16980  1:06:33
  90%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3516.46156  -451079.21303  1:10:03
  95%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3540.95391  -451079.24071  1:13:33
 100%  0.33 0.30 0.32 0.30 0.96 0.30 0.29   0.0060 0.0054 0.0045  0.0130 0.0049 0.0048   3545.52081  -451079.14701  1:17:03

1:17:03 spent in MCMC
```
In the last part of the output, BPP processes the MCMC sample file and outputs summary statistics for each parameter in the model:

```
Node-Index  Node-Type  Node-Label
---------------------------------
1           Tip        Adig
2           Tip        Agra
3           Tip        Agre
4           Tip        Amad
5           Tip        Arub
6           Tip        Smic
7           Root       MRCA( Adig,Agra,Amad,Arub,Agre,Smic )
8           Inner      MRCA( Adig,Agra,Amad,Arub,Agre )
9           Inner      MRCA( Adig,Agra,Amad,Arub )
10          Inner      MRCA( Agra,Amad,Arub )
11          Inner      MRCA( Amad,Arub )

 param      mean     median      S.D       min       max       2.5%     97.5%    2.5%HPD   97.5%HPD      ESS*        Eff*      rho1  
-------------------------------------------------------------------------------------------------------------------------------------
theta:1   0.006045  0.005994   0.000715  0.003568  0.011548  0.004796  0.007588  0.004717  0.007481  86488.274348  0.864883  0.016325
theta:2   0.005396  0.005343   0.000672  0.003224  0.009839  0.004226  0.006853  0.004159  0.006752  87997.807228  0.879978  0.025726
theta:4   0.004484  0.004443   0.000555  0.002723  0.008073  0.003519  0.005694  0.003445  0.005591  88413.765431  0.884138  0.019232
theta:5   0.006324  0.006256   0.000837  0.003743  0.011175  0.004877  0.008154  0.004772  0.008003  93638.905749  0.936389  0.013509
theta:7   0.034539  0.034430   0.002801  0.023275  0.049965  0.029362  0.040326  0.029152  0.040086   3754.624247  0.037546  0.211014
theta:8   0.022560  0.022503   0.001581  0.016766  0.030064  0.019617  0.025805  0.019570  0.025743  19728.491684  0.197285  0.186816
theta:9   0.011137  0.010190   0.005651  0.000328  0.058346  0.002993  0.024747  0.001870  0.022205  48926.075466  0.489261  0.120966
theta:10  0.014427  0.014200   0.003499  0.001082  0.036019  0.008172  0.021983  0.007841  0.021549  21128.327489  0.211283  0.381029
theta:11  0.011679  0.010935   0.005426  0.000440  0.049146  0.003349  0.024245  0.002347  0.022298  46415.996572  0.464160  0.219903
tau:7     0.013037  0.013045   0.000718  0.010260  0.015839  0.011636  0.014427  0.011628  0.014417    657.154584  0.006572  0.945607
tau:8     0.004934  0.004933   0.000173  0.004035  0.005751  0.004600  0.005277  0.004600  0.005277   5401.419939  0.054014  0.825595
tau:9     0.004810  0.004812   0.000166  0.003906  0.005543  0.004482  0.005131  0.004486  0.005134   7547.997259  0.075480  0.757970
tau:10    0.003675  0.003672   0.000198  0.002851  0.004541  0.003294  0.004071  0.003293  0.004069  16466.232482  0.164662  0.623194
tau:11    0.003261  0.003268   0.000216  0.002298  0.004088  0.002821  0.003665  0.002830  0.003671  14789.753574  0.147898  0.685731

lnL       -451079.194402  -451078.879500  24.258675  -451186.461000  -450971.753000  -451127.479000  -451032.881000  -451127.400000  -451032.823000   8333.803376  0.083338  0.244552

List of nodes, taus and thetas:
Node (+1)       Tau      Theta    Label
0          0.000000   0.006045                             Adig [ Adig ]
1          0.000000   0.005396                             Agra [ Agra ]
2          0.000000  -1.000000                             Agre [ Agre ]
3          0.000000   0.004484                             Amad [ Amad ]
4          0.000000   0.006324                             Arub [ Arub ]
5          0.000000  -1.000000                             Smic [ Smic ]
6          0.013037   0.034539    Adig,Agra,Amad,Arub,Agre,Smic [ Adig Agra Agre Amad Arub Smic ]
7          0.004934   0.022560         Adig,Agra,Amad,Arub,Agre [ Adig Agra Agre Amad Arub ]
8          0.004810   0.011137              Adig,Agra,Amad,Arub [ Adig Agra Amad Arub ]
9          0.003675   0.014427                   Agra,Amad,Arub [ Agra Amad Arub ]
10         0.003261   0.011679                        Amad,Arub [ Amad Arub ]
```
BPP versions starting v4.8.0 display an additional output section, displaying posterior summaries for parameters whose conditionals are analytically available or can be approximated (thetas, migration rates, introgression probabilities).
The parameters of the conditionals are stored in the file `JOBNAME.conditional_a1b1.txt` which is summarized by BPP. Mixing efficiency is typically much higher.

```
Summarizing parameter estimates using file baobab.conditional_a1b1.txt ...

 param      mean      S.D       2.5%     97.5%    2.5%HPD   97.5%HPD    Effu      Effy       c    
--------------------------------------------------------------------------------------------------
theta:1   0.006035  0.000687  0.004834  0.007517  0.004708  0.007369  3.906622  0.871932  9.166195
theta:2   0.005386  0.000648  0.004258  0.006788  0.004149  0.006654  3.572388  0.878427  7.065817
theta:4   0.004475  0.000534  0.003542  0.005626  0.003469  0.005532  3.313780  0.871669  6.470597
theta:5   0.006306  0.000801  0.004919  0.008046  0.004797  0.007886  4.520726  0.933482  6.669081
theta:7   0.034536  0.002781  0.029386  0.040265  0.029052  0.039909  0.036178  0.035247  3.701300
theta:8   0.022561  0.001572  0.019636  0.025788  0.019498  0.025637  0.200637  0.177876  2.760631
theta:9   0.010926  0.005408  0.003044  0.023817  0.001905  0.021440  0.604502  0.522573  1.350173
theta:10  0.014406  0.003455  0.008228  0.021827  0.007759  0.021275  0.217173  0.206490  1.312695
theta:11  0.011467  0.005216  0.003411  0.023424  0.002247  0.021452  0.475609  0.422857  1.355563
```

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/baobab.A00.png)

<table>
  <tr>
  <td><b>param</b></td>
  <td><b>mean</b></td>
  <td><b>median</b></td>
  <td><b>S.D</b></td>
  <td><b>min</b></td>
  <td><b>max</b></td>
  <td><b>2.5%</b></td>
  <td><b>97.5%</b></td>
  <td><b>2.5%HPD</b></td>
  <td><b>97.5%HPD</b></td>
  <td><b>ESS</b></td>
  </tr>
  <tr>
  <td><b>theta:1</b></td>
  <td>0.006045</td>
  <td>0.005994</td>
  <td>0.000715</td>
  <td>0.003568</td>
  <td>0.011548</td>
  <td>0.004796</td>
  <td>0.007588</td>
  <td>0.004717</td>
  <td>0.007481</td>
  <td>86488.274348</td>
  </tr>
  <tr>
  <td><b>theta:2</b></td>
  <td>0.005396</td>
  <td>0.005343</td>
  <td>0.000672</td>
  <td>0.003224</td>
  <td>0.009839</td>
  <td>0.004226</td>
  <td>0.006853</td>
  <td>0.004159</td>
  <td>0.006752</td>
  <td>87997.807228</td>
  </tr>
  <tr>
  <td><b>theta:4</b></td>
  <td>0.004484</td>
  <td>0.004443</td>
  <td>0.000555</td>
  <td>0.002723</td>
  <td>0.008073</td>
  <td>0.003519</td>
  <td>0.005694</td>
  <td>0.003445</td>
  <td>0.005591</td>
  <td>88413.765431</td>
  </tr>
  <tr>
  <td><b>theta:5</b></td>
  <td>0.006324</td>
  <td>0.006256</td>
  <td>0.000837</td>
  <td>0.003743</td>
  <td>0.011175</td>
  <td>0.004877</td>
  <td>0.008154</td>
  <td>0.004772</td>
  <td>0.008003</td>
  <td>93638.905749</td>
  </tr>
  <tr>
  <td><b>theta:7</b></td>
  <td>0.034539</td>
  <td>0.034430</td>
  <td>0.002801</td>
  <td>0.023275</td>
  <td>0.049965</td>
  <td>0.029362</td>
  <td>0.040326</td>
  <td>0.029152</td>
  <td>0.040086</td>
  <td>3754.624247</td>
  </tr>
  <tr>
  <td><b>theta:8</b></td>
  <td>0.022560</td>
  <td>0.022503</td>
  <td>0.001581</td>
  <td>0.016766</td>
  <td>0.030064</td>
  <td>0.019617</td>
  <td>0.025805</td>
  <td>0.019570</td>
  <td>0.025743</td>
  <td>19728.491684</td>
  </tr>
  <tr>
  <td><b>theta:9</b></td>
  <td>0.011137</td>
  <td>0.010190</td>
  <td>0.005651</td>
  <td>0.000328</td>
  <td>0.058346</td>
  <td>0.002993</td>
  <td>0.024747</td>
  <td>0.001870</td>
  <td>0.022205</td>
  <td>48926.075466</td>
  </tr>
  <tr>
  <td><b>theta:10</b></td>
  <td>0.014427</td>
  <td>0.014200</td>
  <td>0.003499</td>
  <td>0.001082</td>
  <td>0.036019</td>
  <td>0.008172</td>
  <td>0.021983</td>
  <td>0.007841</td>
  <td>0.021549</td>
  <td>21128.327489</td>
  </tr>
  <tr>
  <td><b>theta:11</b></td>
  <td>0.011679</td>
  <td>0.010935</td>
  <td>0.005426</td>
  <td>0.000440</td>
  <td>0.049146</td>
  <td>0.003349</td>
  <td>0.024245</td>
  <td>0.002347</td>
  <td>0.022298</td>
  <td>46415.996572</td>
  </tr>
  <tr>
  <td><b>tau:7</b></td>
  <td>0.013037</td>
  <td>0.013045</td>
  <td>0.000718</td>
  <td>0.010260</td>
  <td>0.015839</td>
  <td>0.011636</td>
  <td>0.014427</td>
  <td>0.011628</td>
  <td>0.014417</td>
  <td>657.154584</td>
  </tr>
  <tr>
  <td><b>tau:8</b></td>
  <td>0.004934</td>
  <td>0.004933</td>
  <td>0.000173</td>
  <td>0.004035</td>
  <td>0.005751</td>
  <td>0.004600</td>
  <td>0.005277</td>
  <td>0.004600</td>
  <td>0.005277</td>
  <td>5401.419939</td>
  </tr>
  <tr>
  <td><b>tau:9</b></td>
  <td>0.004810</td>
  <td>0.004812</td>
  <td>0.000166</td>
  <td>0.003906</td>
  <td>0.005543</td>
  <td>0.004482</td>
  <td>0.005131</td>
  <td>0.004486</td>
  <td>0.005134</td>
  <td>7547.997259</td>
  </tr>
  <tr>
  <td><b>tau:10</b></td>
  <td>0.003675</td>
  <td>0.003672</td>
  <td>0.000198</td>
  <td>0.002851</td>
  <td>0.004541</td>
  <td>0.003294</td>
  <td>0.004071</td>
  <td>0.003293</td>
  <td>0.004069</td>
  <td>16466.232482</td>
  </tr>
  <tr>
  <td><b>tau:11</b></td>
  <td>0.003261</td>
  <td>0.003268</td>
  <td>0.000216</td>
  <td>0.002298</td>
  <td>0.004088</td>
  <td>0.002821</td>
  <td>0.003665</td>
  <td>0.002830</td>
  <td>0.003671</td>
  <td>14789.753574</td>
  </tr>
</table>

If you prefer to see the full parameter labels instead of numeric indices, you can use the `--keep-labels` option either when running BPP or when summarizing existing results. You can re-summarize a previous analysis (without re-running the inference) using the `--summary` option:

```bash
bpp --keep-labels --summary baobab.A00.ctl
```

## Convergence

Try completing 2 runs and analyze convergence. A helpful tool is [Tracer](https://github.com/beast-dev/tracer), but BPP provides some helpful summary statistics too. Here, we provide a python script ([scatter-params.py](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/scripts/scatter-params.py)) to help plot posterior means and 95% CI for theta and tau parameters. If we are satisfied, we can use one MCMC analysis from BPP or combine them to report parameter estimates. The plotting script can be executed from the command line with

```bash
# go to the folder that contains the two run folders (r1 and r2)
cd ~/DAY-3/BPP/A00

# download script
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/scripts/scatter-params.py

# add execute permission
chmod +x scatter-params.py

# run script on the mcmc files of your two runs
./scatter-params.py r1/baobab.mcmc.txt r2/baobab.mcmc.txt
```

**Note (running locally vs on AWS)**  

- **On AWS:** run `scatter-params.py` as indicated above.  
- **On your own computer:** if you are using (mini,ana)conda or a similar package manager and you get an error when running the above command, try calling the script explicitly with `python3`:

```bash
python3 scatter-params.py r1/baobab.mcmc.txt r2/baobab.mcmc.txt

# If missing packages are reported, you can install them with:
# pip install pandas
# pip install matplotlib
```
You may need to install additional packages such as `pandas` and `matplotlib`, as shown in the example above.


The script saves the plot in a file called `posterior.pdf`, in the folder where you ran it. If you ran the script on AWS, that file is on the server, so you need to download it to your own computer to view it. For example, run the following command on your own computer (not on the server):

```bash
scp -i file.pem userX@IP:DAY-3/BPP/A00/posterior.pdf .
```

The file contains scatter plots that visualise the posterior means and 95\% CI for parameters &tau; and &theta;

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/third-day/fig/posterior-short.png)

The below plot shows a longer run

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/third-day/fig/posterior.png)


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
  <td>1</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A00.r1.txt">out.long.A00.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.long.r1.tar.gz">A00.long.r1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A00.r1.txt">out.short.A00.r1.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.short.r1.tar.gz">A00.short.r1.tar.gz</a></td>
</tr>
<tr>
  <td>2</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A00.r2.txt">out.long.A00.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.long.r2.tar.gz">A00.long.r2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A00.r2.txt">out.short.A00.r2.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.short.r2.tar.gz">A00.short.r2.tar.gz</a></td>
</tr>
<tr>
  <td>3</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A00.r3.txt">out.long.A00.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.long.r3.tar.gz">A00.long.r3.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A00.r3.txt">out.short.A00.r3.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.short.r3.tar.gz">A00.short.r3.tar.gz</a></td>
</tr>
<tr>
  <td>4</td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-long/out.long.A00.r4.txt">out.long.A00.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.long.r4.tar.gz">A00.long.r4.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/out-short/out.short.A00.r4.txt">out.short.A00.r4.txt</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/third-day/output/tgz/A00.short.r4.tar.gz">A00.short.r4.tar.gz</a></td>
</tr>

</table>

[Day 3](https://github.com/Pas-Kapli/phylogenomics/wiki/Third-Day) | [Species Tree Inference with Astral](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-Tree-inference-with-Astral) | [BPP assumptions](https://github.com/Pas-Kapli/phylogenomics/wiki/BPP-assumptions-models-and-input-files) | [BPP control file](https://github.com/Pas-Kapli/phylogenomics/wiki/Control-file-format-and-options) | [Species Tree Inference with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Species-tree-inference-(Baobab-dataset)) | [Parameter Estimation with BPP](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-(Baobab-dataset))
