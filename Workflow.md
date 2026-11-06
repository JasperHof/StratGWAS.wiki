# Step 1 – Stratification

## Function: `stratify()`

Divides cases into subgroups (strata) based on stratification variables. Controls are kept as a single group.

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
- `$multi` — multi-phenotype matrix (one column per stratum)
- `$strat_miss` — IDs of cases with missing stratification data
- `$strat_details` — details per variable (categories, K, etc.)

# Step 2 – Genetic Covariance Estimation

## Function: `compute_gencov()`

Performs a GWAS on each stratum and estimates genetic covariances and correlations between strata using an approach analogous to SumHer. This step is computationally most intensive.

## Usage

```r
gencov <- compute_gencov(strata, filename, nr_blocks = 1000, outfile)
```

## Key Arguments
| Argument | Description |
|---|---|
| `strata` | Output from `stratify()` |
| `filename` | PLINK file prefix |
| `nr_blocks` | Number of SNPs in each genotype block in GWAS analysis |
| `outfile` | Output file prefix |

## Output
- `$gencov` — genetic covariance matrix between strata
- `$gencor` — genetic correlation matrix
- `$hers` — per-stratum SNP heritabilities

# Step 3 – Compute Transformed Phenotype

## Function: `transform()`

Computes a single transformed phenotype as a weighted combination of stratum indicators. Weights are derived from the genetic covariance 
structure to maximise expected GWAS power.

## Usage

```r
trans <- transform(strata, gencov, outfile)
```

## Output
- `$transformed_pheno` — the transformed phenotype values
- `$weights` — per-stratum weights used in transformation
- `$inflation_criteria` — inflation criteria of continuous stratification variables

# Step 4 – GWAS Analysis

## Function: `linear()`

Performs genome-wide linear regression on the transformed phenotype, optionally including covariates.

## Usage

```r
results <- linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)
```

## Notes
- Uses linear regression regardless of the original phenotype scale, since the transformed phenotype is continuous
- Including covariates (especially PCs) is strongly recommended to control for population stratification
- Output is written to `<outfile>.assoc`

## Using mixed-model association analysis
Analysis using a classical linear (or logistic) regression can produce false positives when there is relatedness present in the data. In such situations, we recommend analyzing the transformed phenotype in a mixed-model association tool, such as LDAK-KVIK. This approach will control for false positives when there are related individuals in the data, moreover it can improve statistical power by conditioning on SNPs distal to the one being tested through leave-one-chromosome-out (LOCO) polygenic scores.