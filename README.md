# Dissecting FATHMM-cancer

The code for CS 466 course project. Reimplementing
FATHMM-cancer (Shihab et al., 2013) and decomposing its score into its
conservation and domain-weight components, evaluated on the benchmarks of
Raimondi et al. (2021). The report can be found [here](project_report.pdf).

## The notebooks

They should run in order.

| Notebook | Purpose |
|---|---|
| `00_benchmarks.ipynb` | Load and check the four Raimondi benchmarks; compute the gene-only baselines. |
| `01_training_variants.ipynb` | Parse CanProVar and UniProt humsavar into the variant sets behind the domain weights. |
| `02_extract_fathmm_db.ipynb` | Extract the needed tables from the downloaded FATHMM database. |
| `03_scoring.ipynb` | Score a benchmark and split each score into its conservation and weight terms. Set `BENCHMARK` at the top and run once per benchmark. |
| `04_evaluation.ipynb` | AUROC/AUPRC for each component, plain and gene-weighted, with a cluster bootstrap over proteins. Saved with `BENCHMARK = "EXPDRV+ALL"`. |
| `04_evaluation_DRGN.ipynb` | The same notebook saved with `BENCHMARK = "DRGN"`, so both sets of results are visible in GitHub without re-running. |
| `05_leakage.ipynb` | Measure overlap between the benchmarks and the weight training sets, then rescore with leakage-corrected weights. |

## Data

None of the data is in this repository. Download into `data/`:

| File | Source |
|---|---|
| `raimondi/*.txt` | Additional file 1 of Raimondi et al. (2021). https://link.springer.com/article/10.1186/s12915-020-00930-0#Sec18 |
| `fathmm.v2.3.SQL.gz` | http://fathmm.biocompute.org.uk |
| `Ensembl79_homo_cancer_variation_protein.txt` | CanProVar 2.0 |
| `humsavar.txt` | UniProt |
| `HUMAN_9606_idmapping.dat.gz` | UniProt |


To download `fathmm.v2.3.SQL.gz` (8.26 GB):

```bash
curl -O http://fathmm.biocompute.org.uk/database/fathmm.v2.3.SQL.gz
gunzip -c fathmm.v2.3.SQL.gz | grep "CREATE TABLE"
```

To download `Ensembl79_homo_cancer_variation_protein.txt`, `humsavar.txt` and `HUMAN_9606_idmapping.dat.gz`:

```bash
curl -O https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/variants/humsavar.txt
curl -O https://lilab.life.sjtu.edu.cn/canprovar2/data/Ensembl79_homo_cancer_variation_protein.zip
curl -O https://ftp.uniprot.org/pub/databases/uniprot/current_release/knowledgebase/idmapping/by_organism/HUMAN_9606_idmapping.dat.gz
```

Then build the identifier map that notebooks 03 and 05 expect as input:

```bash
gunzip -c HUMAN_9606_idmapping.dat.gz | awk -F'\t' '$2=="Ensembl_PRO" || $2=="Gene_Name"' > idmap_ensembl_gene.tsv
```


## Requirements

Python 3 with `pandas`, `numpy` and `scikit-learn`. 
