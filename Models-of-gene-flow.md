BPP implements two models of gene flow, the **multispecies coalescent with introgression (MSC-I)** (see [Flouri et al. 2020](https://doi.org/10.1093/molbev/msz296)) and the **multispecies coalescent with migration (MSC-M)** model (see [Flouri et al. 2023](https://doi.org/10.1073/pnas.2310708120)).

## Multispecies coalescent with introgression (MSC-I) model

The MSC-I model allows **episodic (one-off) introgression** between species or populations. At the moment only the **A00 analysis** is available. In other words, the user has to specify the number of introgression events, their direction, and the populations involved. The program will then estimate the parameters in the MSC-I model using MCMC. We are working on implementing MCMC moves that change the MSC-I model.
The four types of MSC-I models that are implemented are illustrated in the figure below.

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/msci-models-0.png)

* In model (a), two parental species *SH* and *TH* merge to form a **hybrid species** *H*, at time *&tau;<sub>H</sub>*
* In model (b), there is introgression from species *RSA* to species *THC* at time &tau;<sub>H</sub> = &tau;<sub>S</sub>, with introgression probability &phi;.
* In (c), species *RSA* and *RTB* come into contact to form hybrid species *H* at time &tau;<sub>S</sub>=&tau;<sub>H</sub>=&tau;<sub>T</sub>, which evolves into species *C*, while the two parent species become *A* and *B*.
* In (d), **bidirectional introgression** occurs between species *RXA* and *RYB* at time &tau;<sub>X</sub> = &tau;<sub>Y</sub>, with introgression probabilities &phi;<sub>X</sub> and &phi;<sub>Y</sub>.

The MSC-I model involves three types of parameters: the **species divergence or hybridization times** (&tau;s), the **population size** parameters (&theta;s), and the **introgression probabilities** (&phi;s).

The following illustration shows an example of an MSC-I model with one embedded gene tree.

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/msci-example.png)

### Specifying an MSC-I model

Even with a single introgression event, constructing an **extended newick format** for the MSC-I model can be tedious. BPP provides a simple tool for specifying the introgression events on a binary species tree using source and target branches, and prints out the extended newick notation for the MSC-I model.
The command operates by reading a text file that defines the model's specifications, including:

* A binary rooted species tree with **labels on its internal nodes**.
* A list of introgression events specified on the tree's edges.
* Details regarding the presence of tau parameters at the source introgression node to differentiate among models.

For more information, refer to the [--msci-create documentation](https://github.com/bpp/bpp/releases/download/v4.8.6/msci-create.pdf).
See also our slides [msci-newick.pdf](https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/msci-newick.pdf)


```bash
bpp --msci-create msci.txt
```

The following block `msci.txt` file provides the instructions for constructing model (a).
```
tree (A,(B,C));
define T as B,C
define R as A,B
hybridization R A, T C as S H tau=yes,yes phi=0.10
```
Another way of producing model (a) is to specify the inner node labels directly on the species tree instead of using the `define` directives:
```
tree (A,(B,C)T)R;
hybridization R A, T C as S H tau=yes,yes phi=0.10
```
We can construct model (b) using the following definition:
```
tree (A,(B,C)T)R;
hybridization R A, T C as S H tau=no,yes phi=0.10
```

For model (c):
```
tree (A,(B,C)T)R;
hybridization R A, T C as S H tau=no,no phi=0.4
```

For model (d):
```
tree (A,B)R;
bidirection A R, B R as X Y phi=0.1,0.2
```

Below you can see the newick formats for the four models:
```
Model A: ((H[&phi=0.100000,tau-parent=yes],A)S, (B,(C)H[&phi=0.900000,tau-parent=yes])T)R;
Model B: ((H[&phi=0.100000,tau-parent=no],A)S, (B,(C)H[&phi=0.900000,tau-parent=yes])T)R;
Model C: ((H[&phi=0.400000,tau-parent=no],A)S, (B,(C)H[&phi=0.600000,tau-parent=no])T)R;
Model D: ((A,Y[&phi=0.200000])X, (B,X[&phi=0.100000])Y)R;
```

If we remove the (necessary) **annotation of hybrid nodes**, we can get a simpler newick format which you might see some patterns of how the introgressions are represented:
```
Model A: ((H,A)S, (B,(C)H)T)R;
Model B: ((H,A)S, (B,(C)H)T)R;
Model C: ((H,A)S, (B,(C)H)T)R;
Model D: ((A,Y)X, (B,X)Y)R;
```

### Alternative way to specify MSCI models (example)
![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/tree-msci-binary.png)

The idea is to re-write the MSC-I model as a "binary tree" so that each edge in the MSC-I model appears once in its binary form. Nodes corresponding to hybridization or introgression events are end-points for two edges and thus **appear twice in the binary tree**: once as a **binary node**, and once as an **unary node**.
The newick notation of the "binary tree" corresponds to the MSC-I model.
We need to use attributes like `tau-parent=X` to define the MSC-I model.

The newick notation for the above example is:
`(((Arub,z)y,((Amad)z,Agra)e)d,Adig)c;`

To specify the MSC-I model we use the `tau-parent` attributes:
`(((Arub,z[tau-parent=yes])y,((Amad)z[tau-parent=yes],Agra)e)d,Adig)c;`

### BPP Control file

We use the same control file as for the A00 MSC analyses with the following two changes:

1. We specify the MSC-I model instead of a binary tree for the `species&tree` tag.

2. We introduce a new keyword `phiprior = a b` which specifies a **Beta(a,b) prior** for the introgression probability parameter.

## Multispecies coalescent with migration (MSC-M) model

In contrast to the MSC-I model, the MSC-M model (or isolation-with-migration model) allows for **continuous migration** between populations or species. The following figure illustrates the differences between the MSC-I and the MSC-M model in terms of model specification, parameters and the embedded gene trees.

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/msci-mscm.png)

From left to right: (a) MSC-I model, (b) MSC-M model, (c) MSC-I model from (a) with an embedded gene tree, (d) MSC-M model from (b) with embedded gene tree.

BPP implements two flavours of the MSC-M model:
1. A basic MSC-M model with gamma priors on migration rates
2. A model of variable migration rates among loci.

We use the same control file as for the A00 MSC model. A binary species tree is specified in the newick format, using labels for internal nodes, and those labels are used later in the control file to identify **source and target populations** involved in migration. We specify migrations on the species tree using the keywords `migration` and `wprior`. 

### Basic MSC-M model and gamma priors on migration rates

Suppose we have the following balanced species tree:
```
species&tree = 4 A B C D
                 2 2 2 2
                 ((A,B)S, (C,D)T)R;

migration = 2
            A C
            S C
wprior = 2 1
```

The `species&tree` specifies the binary species tree. Here *S* is the *AB* common ancestor, *T* is the *CD* common ancestor, while *R* is the *ABCD* ancestor. Not all internal nodes need to be labeled but **those involved in migration have to be**.
The `migration` line specifies 2 migration events, from the source population $A$ to the target population $C$, and from $S$ to $C$, with migration rates $\varpi_{AC}$ and $\varpi_{SC}$.

Here migration rate $\varpi_{AC}=m_{AC}/\mu$ is the **mutation-scaled migration rate** where $\mu$ is the **mutation rate per generation**. In BPP versions 4.7 and earlier, we used the **population migration rate** $M_{AC}=m_{AC}N_C$, which
is the expected number of immigrants in population $C$ that are from population $A$ per generation under the real-world view with time running forward, where $m_{AC}$ is the proportion of immigrants in population $C$ that are from population $A$.

The keyword `wprior` specifies a **default gamma prior** for all migration rates. Here, both $\varpi_{AC}$ and $\varpi_{SC}$ are assigned the gamma prior $G(2,1)$, with prior mean 2/1=2.

Another possibility is to specify a gamma prior for each migration rate when the migration event is identified using the source and target populations, and this specification **takes precedence**. For example, if we specify

```
wprior = 2 1
migration = 2
            A C 2 0.5
            S C
```

the priors are $\varpi_{AC} \sim G(2,0.5)$ with the prior mean 4 and $\varpi_{SC} \sim G(2,1)$ from the default prior specified by `wprior`.

### Model of variable migration rates among loci

In this model, the migration rate $\varpi_i$ at each locus $i$ varies according to a gamma distribution $\varpi_i \sim G(\alpha_\varpi,\alpha_\varpi / \overline{\varpi})$, with shape parameter $\alpha_\varpi$ while the mean rate $\overline{\varpi}$ is assigned the gamma prior $G(\alpha,\beta)$. Here $\alpha_\varpi$ is a parameter that characterize the variation of $\varpi_i$ among loci, with a small $\alpha_\varpi$ (say 0.5 or 1) meaning highly variable rates among loci and a large $\alpha_\varpi$ meaning nearly constant migration rates among loci (with $\alpha_\varpi = \infty$ meaning that all loci have the same rate).

```
   wprior = 2 1
migration = 2
            A C 2 0.5 5
            S C         
```

In the above example, $\varpi_{SC}$ is applied to all loci with the default prior $G(2,1)$, but $\varpi_{AC}$ varies among loci according to the shape parameter $\alpha_\varpi = 5$, and the mean rate for all loci $\overline{\varpi}_{AC}$ is assigned the gamma prior $G(2,0.5)$.

#### Next: [Demo: Parameter estimation under the MSC-I (Baobab dataset)](Parameter-estimation-under-the-MSC-I-(Baobab-dataset))

[Day 4](https://github.com/Pas-Kapli/phylogenomics/wiki/Fourth-Day) | [ABBA-BABA](https://github.com/Pas-Kapli/phylogenomics/wiki/ABBA%E2%80%90BABA) | [Models of gene flow](https://github.com/Pas-Kapli/phylogenomics/wiki/Models-of-gene-flow) | [Parameter Estimation under the MSC-I](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-I-(Baobab-dataset)) | [Hypothesis testing](https://github.com/Pas-Kapli/phylogenomics/wiki/Hypothesis-testing-with-BPP) | [Parallelization and checkpointing](https://github.com/Pas-Kapli/phylogenomics/wiki/Parallelization-and-checkpointing) | [Contact](https://github.com/Pas-Kapli/phylogenomics/wiki/Contact-questions-support)

## References

* Flouri T., Jiao X., Rannala B., Yang Z. (2020)
**A Bayesian Implementation of the Multispecies Coalescent Model with Introgression for Phylogenomic Analysis.**
*Molecular Biology and Evolution*, 37(4):1211-1223.
doi:[10.1093/molbev/msz296](https://doi.org/10.1093/molbev/msz296)

* Flouri T., Jiao X., Huang J., Rannala B., Yang Z. (2023)
**Efficient Bayesian inference under the multispecies coalescent with migration.**
*Proceedings of the National Academy of Sciences*, 120(44):e2310708120.
doi:[10.1073/pnas.2310708120](https://doi.org/10.1073/pnas.2310708120)