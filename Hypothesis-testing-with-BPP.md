## Background

In **model selection** we want to choose between two models $M_1$ and $M_0$ on the basis of observed data $X$. The parameters of each model are represented by vectors $\theta_1$ and $\theta_0$. We assess the two models using the **Bayes Factor**, i.e. the **ratio of marginal likelihood values** for the two models:

$$ B_{10} = \frac{f(X\ |\ M_1)}{f(X\ |\ M_0)} $$

where 

$$ f(X\ |\ M) = \int_\theta f(X\ |\ \theta, M) f(\theta\ |\ M)d\theta $$

is the **marginal likelihood** for model $M$, i.e. the probability of the data under the model, **averaged over the parameter values allowed by the prior**.

(**Start of note:** If you want to consider the probability of a model given the data, you could use Bayes' theorem:

$$ P(M_k\ |\ X) = \frac{f(X\ |\ M_k)P(M_k)}{P(X)} $$

where $P(M_k)$ is the prior probability of model $M_k$ and $P(X) = \sum_j f(X\ |\ M_j)P(M_j)$ is the total probability of the data over all models under consideration. For two models this gives $\frac{P(M_1\ |\ X)}{P(M_0\ |\ X)} = B_{10} \times \frac{P(M_1)}{P(M_0)}$, so with equal prior probabilities $P(M_1\ |\ X) = \frac{B_{10}}{1+B_{10}}$; for example, $B_{10} = 100$ corresponds to a posterior probability of 0.99 for $M_1$. **End of note**)

For $B_{10}>1$ we have evidence in favor of $M_1$, while $B_{10}<1$ means evidence in favor of $M_0$. We typically operate on log-scale, and we consider the test is significant when $|\log B_{10}| > 4.6$ (i.e., $B_{10} > 100$ or $B_{10} < 0.01$). Below is the **scale of Jeffreys (1961)**, whose categories are half-units of $\log_{10}(B_{10})$.

| $\log_{10}(B_{10})$ | $\log_e(B_{10})$ |  $B_{10}$ |      Evidence against $M_0$        |
| ------------------- | :--------------: | :-------: | :--------------------------------: |
| 0 to 0.5            | 0 to 1.15        | 1 to 3.2  | not worth more than a bare mention |
| 0.5 to 1            | 1.15 to 2.3      | 3.2 to 10 | substantial                        |
| 1 to 1.5            | 2.3 to 3.45      | 10 to 32  | strong                             |
| 1.5 to 2            | 3.45 to 4.6      | 32 to 100 | very strong                        |
| >2                  | >4.6             | >100      | decisive                           |

To approximate the marginal likelihood, we will use the **path-sampling** or **thermodynamic integration** approach, which requires us to generate a series of so-called **power posteriors**, defined as

$$ f_\beta(\theta\ |\ X) \propto f(X\ |\ \theta)^\beta f(\theta), \quad \beta \in [0,1] $$

which becomes the prior if $\beta = 0$ or the posterior if $\beta=1$, so that different values of $\beta$ form a **path from the prior to the posterior**. The rationale is that varying $\beta$ smoothly interpolates between the prior and posterior, allowing us to connect the two distributions. The logarithm of the marginal likelihood $f(X) = \int_\theta f(\theta)f(X\ |\ \theta)d\theta,$ is then given by

$$ \log f(X\ |\ M) = \int_0^1 {\cal E}_\beta \\{ \log f(X\ |\ \theta) \\} d\beta $$

We use **Gaussian quadrature** to approximate the integral over $\beta$, using $n=8$ **integration points** in the **Gauss-Legendre rule**. The $\beta$ values are given as $\beta_i = \frac{1}{2}(x_i + 1)$, for $i=1,\ldots,n$, where $x_i$, with $-1 < x_i < 1$, are the standard Gauss-Legendre points. **For each $\beta_i$, we run an MCMC algorithm** to generate a sample from the power posterior distribution, and then calculate the **average of $\log f(X | \theta)$ over the MCMC sample** as an approximation to the expectation ${\cal E}_{\beta_i}\\{ \log f(X\ |\ \theta)\\}$. The integral is then approximated by

$$ \log f(X\ |\ M) \approx \frac{1}{2} \sum_{i=1}^n w_i \times {\cal E}_{\beta_i} \\{\log f(X\ |\ \theta)\\} $$

Determining the number of steps required can be challenging, but we can repeat the analysis with increasing numbers of steps to check the stability of the marginal lnL estimate.
We will use 8 steps here to expedite the process, but we will also examine some results with 16 steps to assess the impact of the number of steps on marginal lnL estimates and model selection outcomes.

**In summary:** To compare two models we need, for each one, its marginal likelihood: how well the model explains the data on average over everything its prior allows, not just at its best parameter values. We cannot compute that average directly, and an ordinary MCMC run does not give it either, because it only visits the parameter values that fit well. So we build a bridge from the prior to the posterior. We raise the likelihood to a power $\beta$ between 0 and 1: at $\beta = 0$ the data are ignored and we sample from the prior, at $\beta = 1$ we sample from the usual posterior, and in between the data are switched on gradually. For each $\beta$ we run an MCMC and write down one number, the average log-likelihood of that run. If we plot these averages against $\beta$, the area under the curve is the log marginal likelihood. We cannot run every $\beta$, so we run a handful of well-chosen ones: the Gauss-Legendre rule tells us which $\beta$ values to use and how much weight each gets, so that a few points give a good estimate of the area. With 8 points that means 8 MCMC runs per model. We multiply each average by its weight, add them up and halve the sum. Doing this for two models and subtracting gives the log Bayes factor, and a difference of more than 4.6 means one model is favoured by a factor of 100.

## Practical

Here, we will compare the following six models:

![](https://github.com/Pas-Kapli/phylogenomics/blob/main/figs/adansonia-models.png)

<table>
  <tr>
    <td><b>Model</b></td><td><b>Description</b></td><td><b>Control file</b></td>
  </tr>
  <tr>
    <td>1</td><td>The backbone species tree from Karimi et al. (2020)</td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model1.ctl">model1.ctl</a></td>
  </tr>
  <tr>
    <td>2</td><td>Episodic introgression from <i>A. digitata</i> into <i>A. grandidieri</i></td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model2.ctl">model2.ctl</a></td>
  </tr>
  <tr>
    <td>3</td><td>Episodic introgression from <i>A. rubrostipa</i> into <i>A. madagascariensis</i></td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model3.ctl">model3.ctl</a></td>
  </tr>
  <tr>
    <td>4</td><td>Two episodic introgression events</td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model4.ctl">model4.ctl</a></td>
  </tr>
  <tr>
    <td>5</td><td>Species tree we inferred on Day 3</td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model5.ctl">model5.ctl</a></td>
  </tr>
  <tr>
    <td>6</td><td>An alternative hybridisation hypothesis</td><td><a href="https://github.com/Pas-Kapli/phylogenomics/blob/main/fourth-day/adansonia/bayes-factors/model6.ctl">model6.ctl</a></td>
  </tr>
</table>

For each model we will generate the necessary folder structure and the control files for each of the $n=8$ points. The control files for each model are identical except one line that specifies the beta value for the power posterior. 
To run our analyses, we will use the following folder structure:

```
|-- baobab
|   |-- A00
|   |   |-- baobab.A00.ctl
|   |   `-- baobab.A00.msci.ctl
|   |-- A01
|   |   `-- baobab.A01.ctl
|   |-- baobab.map.txt
|   `-- baobab.phy
`-- BPP
    `-- bf
        |-- model1
        |   |-- 1
        |   |   `-- model1.ctl.1
        |   |-- 2
        |   |   `-- model1.ctl.2
        |   |-- 3
        |   |   `-- model1.ctl.3
        |   |-- 4
        |   |   `-- model1.ctl.4
        |   |-- 5
        |   |   `-- model1.ctl.5
        |   |-- 6
        |   |   `-- model1.ctl.6
        |   |-- 7
        |   |   `-- model1.ctl.7
        |   |-- 8
        |   |   `-- model1.ctl.8
        |   |-- betaweights.csv
        |   |-- model1.ctl
  ....
        `-- model6
            |-- 1
            |   `-- model6.ctl.1
            |-- 2
            |   `-- model6.ctl.2
            |-- 3
            |   `-- model6.ctl.3
            |-- 4
            |   `-- model6.ctl.4
            |-- 5
            |   `-- model6.ctl.5
            |-- 6
            |   `-- model6.ctl.6
            |-- 7
            |   `-- model6.ctl.7
            |-- 8
            |   `-- model6.ctl.8
            |-- betaweights.csv
            |-- model6.ctl

```

To generate the above folder structure run the two for loops below:
```bash
# create folder structure
cd
mkdir -p DAY-4/BPP/bf/model{1..6}/{1..8}

# download control files
cd ~/DAY-4/BPP/bf
for i in {1..6}; do cd model$i; wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/adansonia/bayes-factors/model${i}.ctl; cd ../; done

# create control files with different beta values
cd ~/DAY-4/BPP/bf
for i in {1..6}; do cd model$i; bpp --bfdriver model${i}.ctl --points 8; cd ../; done

# copy each of the 8 files of each model to separate subfolders
cd ~/DAY-4/BPP/bf
for i in {1..6}; do cd model$i; for j in {1..8}; do mv model$i.ctl.$j $j; done; cd ../; done
```
**We now have 48 control files (6 models $\times$ 8 points). Each one of us picks 1-2 control files and runs them.**

You can check that your directory and file structure resembles the diagram above (Note: the above diagram is shortened and does not show the directories for models 2 to 5).
```bash
cd ~/DAY-4
tree
# or:  tree --charset=ascii
```

Select a model (say X) and one of the 8 files (say Y), and run bpp. **IMPORTANT: Change X and Y in the following command to the numbers you picked:**
```bash
cd ~/DAY-4/BPP/bf/modelX/Y
bpp --cfile modelX.ctl.Y
```

Each `modelX` folder contains a file called `betaweights.csv` (depending on BPP version, it may be called `modelX.ctrl.betaweights.csv`; we will refer to it as `betaweights.csv`, therefore simply rename to `betaweights.csv`). We can make use of that file to calculate the marginal log-likelihood once the 8 runs for model X finish. The file has three columns: *beta* (beta value), *weight* (quadrature weight), *ElnfX* (average log-likelihood for power beta). The first two columns are already filled by BPP, and we need to fill the last column with the output from BPP.
At the end of each run you will notice a line:

```
BFbeta = B E_b(lnf(X)) = L
```
you can also obtain the value by grepping the output file with BFbeta, once your run finishes:
```bash
grep BFbeta modelX.txt
```

you can copy value L into the corresponding line in `betaweights.csv`. Make sure the value in the *beta* column matches the BPP output.

As we might not be able to finish all runs in time during the tutorial, the below table contains the output files of the 48 runs:

| Model |   8 output files   |
| ----- | :----------------: |
| 1     | [bf-small-out1.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out1.tar.gz) |
| 2     | [bf-small-out2.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out2.tar.gz) |
| 3     | [bf-small-out3.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out3.tar.gz) |
| 4     | [bf-small-out4.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out4.tar.gz) |
| 5     | [bf-small-out5.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out5.tar.gz) |
| 6     | [bf-small-out6.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/bf-small-out6.tar.gz) |

The betaweights files are here: [betaweights-small.tar.gz](https://github.com/Pas-Kapli/phylogenomics/raw/main/fourth-day/bf/betaweights-small.tar.gz)

Once the `betaweights.csv` is complete, we can calculate the marginal log-likelihood for the model with the Equation:

$$ \log f(X\ |\ M) \approx \frac{1}{2} \sum_{i=1}^n w_i \times {\cal E}_{\beta_i} \\{\log f(X\ |\ \theta)\\} $$

In other words, **pairwisely multiply** the columns **weight** and **ElnfX**, **add up** the products and **divide** by two.  You can do that with the following command:

```bash
cut -f 2,3 -d',' betaweights.csv | tail -n +2 | awk -F ',' '{printf "%.6f\n", $1 * $2}' | paste -sd+ | bc -l | awk '{printf "%.6f\n", $1/2}'
```

Create a table of marginal log-likelihoods for the six models:

| Model | $\log f(X \mid M)$ |
| ----- | :----------------: |
| 1     |                    |
| 2     |                    |
| 3     |                    |
| 4     |                    |
| 5     |                    |
| 6     |                    |

and we should be able to calculate log-scale Bayes factors by subtracting marginal log-likelihoods. For example, to compare model 3 and 6:

$$ \log B_{36} = \log f(X \mid M_3) - \log f(X \mid M_6) $$

**Exercise:** Below is a table with our completed larger runs with 16 points. You can download the completed `betaweights.csv` and try to calculate the marginal log-likelihood for each model, and then decide which model is the most probable. Compare also the marginal likelihoods with the ones produced from the smaller runs with 8 points.

The first two columns of the table hold the BPP output of the 16 runs of each model: one folder per point, with the control file and the output file of that run, together with the completed `betaweights.csv`. The two archives of a model contain the same runs and differ only in size. The archives in the first column (147 to 234 MB each) also include the MCMC sample files of every run (`modelX.mcmc.txt` and `modelX.conditional_a1b1.txt`), while those in the second column (about 0.4 MB each) leave these files out. For this exercise the small archive, or just the `betaweights.csv` file in the third column, is all you need.

<table>
<tr>
  <td><b>Model (with mcmc)</b></td><td><b>Model (without mcmc)</b></td><td><b>Beta weights file</b></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-1-complete.tar.gz">model-1-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-1.tar.gz">model-1.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-1/betaweights.csv">betaweights.csv</a></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-2-complete.tar.gz">model-2-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-2.tar.gz">model-2.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-2/betaweights.csv">betaweights.csv</a></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-3-complete.tar.gz">model-3-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-3.tar.gz">model-3.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-3/betaweights.csv">betaweights.csv</a></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-4-complete.tar.gz">model-4-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-4.tar.gz">model-4.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-4/betaweights.csv">betaweights.csv</a></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-5-complete.tar.gz">model-5-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-5.tar.gz">model-5.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-5/betaweights.csv">betaweights.csv</a></td>
</tr>
<tr>
  <td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-6-complete.tar.gz">model-6-complete.tar.gz</a></td><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/h-t/model-6.tar.gz">model-6.tar.gz</a></td><td><a href="https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-6/betaweights.csv">betaweights.csv</a></td>
</tr>
</table>

Marginal likelihood calculation [results](results).

#### Plotting E[log-likelihood] vs β for Thermodynamic Integration

[This script](https://raw.githubusercontent.com/bpp/smbe-2025-workshop/refs/heads/main/scripts/bf-plot.py) reads a CSV file (`bf.txt`) containing three columns:

- `beta`: the power posterior parameter (β), ranging from 0 (prior) to 1 (posterior),
- `weight`: the Gauss–Legendre quadrature weights,
- `ElnfX`: the average log-likelihood computed from MCMC samples at each β.

and plots the expected log-likelihood  

$$ \mathbb{E}_{\beta}[\log p(X \mid \theta)] $$

against β to assess the smoothness of the thermodynamic integration path.

Below is an example plot for the MSCI model.
![](https://github.com/bpp/smbe-2025-workshop/blob/main/figs/bfplot.png)


## Bayes factor approximation with the Savage-Dickey density ratio

When comparing **nested models**, we can approximate the Bayes factor using the **Savage–Dickey density ratio**. This method avoids the computational cost of thermodynamic integration and quadrature, making it a convenient alternative when applicable.

Suppose we have a scalar parameter $\phi$ (e.g., an introgression probability), and we want to compare:
* Model $M_1$: $\phi$ is a free parameter (e.g., introgression is allowed),
* Model $M_0$: $\phi = \phi_0$ is fixed (e.g., no introgression, so $\phi_0 = 0$).

These models are nested, since $M_0$ is a special case of $M_1$ with a fixed parameter value.

Let $(\phi^{(1)},\phi^{(2)},\ldots,\phi^{(N)})$ be an MCMC sample from the **posterior distribution** $\pi(\phi\ |\ X)$ under model $M_1$. These are the $\phi$ values (introgression probability) sampled during the MCMC, with the values for other parameters ignored.

To approximate the Bayes factor, we define a *null region* or region of null effects, around $\phi_0$, for example:

 $$ ø := \\{ \phi\ :\ |\phi - \phi_0| < \varepsilon\\} $$

The null region is a small part of the parameter space for $M_1$ that represents $M_0$, i.e. represents values of $\phi$ that are "effectively zero" within a small tolerance $\varepsilon$.

The Bayes factor in favor of $M_1$ over $M_0$ is then approximated by:

$$ B_{10,\varepsilon} = \frac{1 - \mathbb{P}(ø\ |\ X)}{\mathbb{P}(ø\ |\ X)} / \frac{1 - \mathbb{P}(ø)}{\mathbb{P}(ø)} \approx \frac{\mathbb{P}(ø)}{\mathbb{P}(ø\ |\ X)}$$

Here:
* $\mathbb{P}(ø)$ is the **prior probability** that $\phi$ lies in the null region (under model $M_1$),
* $\mathbb{P}(ø \mid X)$ is the **posterior probability** that $\phi$ lies in the null region (based on the MCMC samples under $M_1$).

The approximation reflects how much more (or less) plausible the null region becomes after observing the data.

**Note**: this is **not** a log Bayes factor.


### Intuition Behind the Savage–Dickey Ratio

Think of the Bayes factor as a measure of how much the data **compress** or **concentrate** the probability mass around $\phi_0$ (the null hypothesis). If the data strongly support the null, then the posterior will place **more mass** near $\phi_0$ than the prior did, and the Bayes factor will favor $M_0$.

- If the **posterior concentrates** around $\phi = 0$ compared to the prior, we gain evidence *against* gene flow.
- If the **posterior spreads away** from $\phi = 0$, placing less mass in the null region, we gain evidence *for* gene flow (i.e., support for $M_1$).

This method is especially useful because it allows us to quantify support for or against the null without requiring marginal likelihood estimation over the full parameter space.

### Comparison of Model 2 against Model 1

For comparing Model 2 (introgression from *A. digitata* into *A. grandidieri*) against Model 1 (no gene flow) we have $\phi_0 = 0$ (no gene flow) and use a cutoff value of 0.01. We calculate the posterior as the proportion of $\phi$ samples inside Model 2 MCMC file **smaller** than the cutoff. The prior is simply the cumulative density function for our cutoff value. In our case the prior is $Beta(a,b)$. The Bayes factor is the ratio of the prior and the posterior.
The python code below illustrates the calculation.

```python
import pandas as pd
import scipy

def savage_dickey(cutoff, column, alpha, beta, mcmc_filename):
  
  # read the MCMC file for model 2 as a table
  data = pd.read_table(mcmc_filename)
  
  # posterior is the proportion of phi samples smaller than cutoff
  posterior = len(data.loc[data[column] < cutoff]) / len(data)
  
  # prior
  prior = scipy.stats.beta.cdf(cutoff, a=alpha, b=beta)

  # calculate bayes factor
  bf = prior / posterior

```

You can download the following [script file](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/scripts/savage-dickey.py):
```
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/scripts/savage-dickey.py
chmod +x savage-dickey.py
./savage-dickey.py 0.01 "phi:14<-10:x<-w" 1 1 model2-large.mcmc.txt
```
**Note:** it's important to enclose the column name "phi_x<-w" in quotes to escape the character <-, which may otherwise cause issues with the linux shell (bash).

The syntax is: `./savage-dickey.py cutoff column beta_prior_a beta_prior_b mcmcfile`

Below is a table of completed long runs for the six models. You can use those to calculate the Savage-Dickey density ratio.

<table>
<tr><td><b>Model</b></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model1-large.tar.bz2">model1-large.tar.bz2</a></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model2-large.tar.bz2">model2-large.tar.bz2</a></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model3-large.tar.bz2">model3-large.tar.bz2</a></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model4-large.tar.bz2">model4-large.tar.bz2</a></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model5-large.tar.bz2">model5-large.tar.bz2</a></td></tr>
<tr><td><a href="https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model6-large.tar.bz2">model6-large.tar.bz2</a></td></tr>
</table>

**Exercise:** Compare models 2 and 3 against model 1. Use the MCMC files from the above table and the [savage-dickey.py](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/scripts/savage-dickey.py) script.

Below is an example for comparing model 2 against model 1.
```bash
mkdir -p ~/DAY-4/SD
cd ~/DAY-4/SD
wget https://www.homepages.ucl.ac.uk/~ucbtlou/fourth-day/bf/model2-large.tar.bz2
tar xvjf model2-large.tar.bz2
cd model2-large
wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/scripts/savage-dickey.py
chmod +x savage-dickey.py
./savage-dickey.py 0.01 "phi:14<-10:x<-w" 1 1 model2-large.mcmc.txt
```
**Do we accept model 2? How about model 3? To test for model 3 use the command `head MCMCFILE` to find the name of the column containing the `phi` column name**

Results as figures (prior and posterior of $\phi$, with the null region enlarged): [Model 2 against model 1](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/figs/savage-dickey-model2.png) | [Model 3 against model 1](https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/figs/savage-dickey-model3.png)

#### Next: [Parallelization and checkpointing](Parallelization-and-checkpointing)

[Day 4](https://github.com/Pas-Kapli/phylogenomics/wiki/Fourth-Day) | [ABBA-BABA](https://github.com/Pas-Kapli/phylogenomics/wiki/ABBA%E2%80%90BABA) | [Models of gene flow](https://github.com/Pas-Kapli/phylogenomics/wiki/Models-of-gene-flow) | [Parameter Estimation under the MSC-I](https://github.com/Pas-Kapli/phylogenomics/wiki/Parameter-estimation-under-the-MSC-I-(Baobab-dataset)) | [Hypothesis testing](https://github.com/Pas-Kapli/phylogenomics/wiki/Hypothesis-testing-with-BPP) | [Parallelization and checkpointing](https://github.com/Pas-Kapli/phylogenomics/wiki/Parallelization-and-checkpointing) | [Contact](https://github.com/Pas-Kapli/phylogenomics/wiki/Contact-questions-support)
