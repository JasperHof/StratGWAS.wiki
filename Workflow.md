# Step 1 – Stratification

## Function: `stratify()`

Divides cases into subgroups (strata) based on stratification variables. Controls are kept as a single group and are shared across all subgroups.

## Usage

```r
strata <- stratify(pheno,
                   strat_cont = strat_cont,  # continuous variable(s) in PLINK format
                   strat_cat  = strat_cat,   # categorical variable(s) in PLINK format
                   K = 5)                    # number of quantile groups
```

## Key Arguments
| Argument | Description |
|---|---|
| `pheno` | Binary phenotype data frame (FID, IID, phenotype) |
| `strat_cont` | Continuous stratification variable(s) |
| `strat_cat` | Categorical stratification variable(s) |
| `K` | Number of quantile-based strata for continuous variables (default: 5) |

## Output
The returned object includes:
- `$info$groups` — stratum assignment per case
- `$multi` — multi-phenotype matrix, with one column for the case-control phenotype, one column per stratum, and one column for each continuous stratification variable itself
- `$strat_miss` — IDs of cases with missing stratification data
- `$strat_details` — details per variable (categories, K, etc.)

# Step 2 – Genetic Covariance Estimation

## Function: `compute_gencov()`

Performs a GWAS on each phenotype in the multi-phenotype matrix and estimates genetic covariances and correlations between them using an approach analogous to SumHer. This step is computationally most intensive.

## Usage

```r
gencov <- compute_gencov(strata, filename, nr_blocks = 1000, outfile, cov = cov)
```

## Key Arguments
| Argument | Description |
|---|---|
| `strata` | Output from `stratify()` |
| `filename` | PLINK file prefix |
| `nr_blocks` | Number of SNPs in each genotype block in GWAS analysis (default: 1000) |
| `outfile` | Output file prefix |
| `cov` | Optional covariates in PLINK format, regressed out of each phenotype before the GWAS |
| `lds` | Optional LD scores (SNP ID, LD score); computed from the genotype data if not provided |
| `jack` | Whether to compute jackknife standard errors (default: `TRUE`) |

## Output
- `$gencov` — genetic covariance matrix
- `$gencor` — genetic correlation matrix
- `$hers` — SNP heritabilities
- `$cochran` — Cochran's Q statistics per SNP, for each stratification variable

## Output files
- `<outfile>.<label>.assoc` — GWAS summary statistics for each analysed phenotype
- `<outfile>.strata_info` — key linking each label to its stratification variable, subgroup, sample size and number of cases
- `<outfile>.hers`, `<outfile>.gencov`, `<outfile>.gencor`, `<outfile>.cohers` — heritabilities, genetic covariances and genetic correlations
- `<outfile>_<variable>.cochran` — Cochran's Q statistics per SNP, for each stratification variable
- `<outfile>.ldscores` — LD scores (if not provided)

The analysed phenotypes are labelled as follows:

| Label | Phenotype |
|---|---|
| `casecontrol` | Case-control phenotype |
| `continuous_j_k` | Subgroup `k` (quantile) of continuous stratification variable `j` |
| `categorical_j_k` | Subgroup `k` (category) of categorical stratification variable `j` |
| `continuous_j` | Continuous stratification variable `j` itself (used for the inflation criterion) |

For example, one continuous stratification variable with five subgroups and one categorical stratification variable with three categories results in ten sets of summary statistics, and 10 × 10 genetic covariance and correlation matrices (where the case-control phenotype is labelled `pheno`). All summary statistics are computed using linear regression.

# Step 3 – Compute Transformed Phenotype

## Function: `transform()`

Computes a single transformed phenotype as a weighted combination of stratum indicators. Weights are derived from the genetic covariance structure between subgroups to maximise expected GWAS power. For continuous stratification variables, the weights are smoothed as a function of the stratification variable (this can be turned off using `smooth = FALSE`).

## Usage

```r
trans <- transform(strata, gencov, outfile)
```

## Output
- `$transformed_pheno` — the transformed phenotype values
- `$weights` — per-stratum weights used in transformation
- `$inflation_criteria` — inflation criteria of continuous stratification variables

## Output files
- `<outfile>.weights` — StratGWAS weights per subgroup (one row per subgroup)
- `<outfile>.transformed` — transformed phenotype file

# Step 4 – GWAS Analysis

## Function: `linear()`

Performs genome-wide linear regression on the transformed phenotype, optionally including covariates.

## Usage

```r
linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)

results <- read.table(paste0(outfile, ".assoc"), header = TRUE)
```

## Output files
Results are written to `<outfile>.assoc`. Besides the results for the transformed phenotype, this file contains:

| Column | Description |
|---|---|
| `BETA_CaseControl` | Effect size from case-control GWAS |
| `P_CaseControl` | P value from case-control GWAS |
| `Pass_CaseControl` | `TRUE` if `P_CaseControl` is below the threshold `p_cc` (default: 1e-5) |
| `P_Het_<variable>` | P value of Cochran's Q test for each stratification variable |

## Notes
- Uses linear regression regardless of the original phenotype scale, since the transformed phenotype is continuous
- Including covariates (especially PCs) is strongly recommended to control for population stratification. Covariates are regressed out of the transformed phenotype before the GWAS. To also adjust the case-control results (`P_CaseControl`), provide the same covariates to `compute_gencov()`
- `linear()` also reports the global inflation criterion of the transformed phenotype

## Screening for false positives
If a stratification variable has imperfect genetic correlation with the binary trait, StratGWAS can produce false positives. We recommend to:
- Only use transformed phenotypes with inflation criterion below 0.01
- Only consider SNPs significant in StratGWAS as associated with the binary trait if they reach P < 1e-5 in case-control GWAS (`Pass_CaseControl = TRUE`). The threshold can be changed using the `p_cc` argument
- Inspect the Cochran's Q p values (`P_Het_<variable>`), which indicate heterogeneous SNP effects across subgroups

## Using mixed-model association analysis
Analysis using a classical linear (or logistic) regression can produce false positives when there is relatedness present in the data. In such situations, we recommend analyzing the transformed phenotype (`<outfile>.transformed`) in a mixed-model association tool, such as LDAK-KVIK. This approach controls for false positives when there are related individuals in the data, and can improve statistical power by conditioning on SNPs distal to the one being tested through leave-one-chromosome-out (LOCO) polygenic scores.