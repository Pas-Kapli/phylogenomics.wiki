```bash
mkdir -p ~/DAY-4/bf-results/model-{1..6}
cd ~/DAY-4/bf-results

# download betaweights.csv files for each model
for i in {1..6}; do cd model-$i; wget https://raw.githubusercontent.com/Pas-Kapli/phylogenomics/main/fourth-day/output/bf-betaweights/model-$i/betaweights.csv; cd ../; done

# calculate marginal likelihoods
for i in {1..6}; do cut -f 2,3 -d',' model-$i/betaweights.csv | tail -n +2 | awk -F ',' '{printf "%.6f\n", $1 * $2}' | paste -sd+ | bc -l | awk '{printf "%.6f\n", $1/2}'; done
```
| Model | Marginal log-likelihood |
| :---: | :---------------------: |
|   1   |     -452699.977594      |
|   2   |     -452700.332920      |
| **3** |  **-452695.355043**     |
|   4   |     -452699.234217      |
|   5   |     -452699.765392      |
|   6   |     -452697.919162      |