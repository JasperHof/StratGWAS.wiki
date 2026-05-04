# Step 1 – Stratification

## Function: `stratify()`

Divides cases into subgroups (strata) based on stratification variables. Controls are kept as a single group.

## Usage

```r
strata <- stratify(pheno,
                   strat_cont = strat_cont,  # continuous variable(s)
                   strat_cat  = strat_cat,   # categorical variable(s)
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