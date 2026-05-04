# Output Files

All output files share a common prefix specified via `<outfile>`.

## From `compute_gencov()`
| File | Description |
|---|---|
| `<outfile>.strata` | Multi-phenotype file for all strata |
| `<outfile>.pheno1` … `<outfile>.phenoK` | Per-stratum GWAS results |
| `<outfile>.ldscores` | LD scores |
| `<outfile>.hers` | SNP heritabilities per stratum |
| `<outfile>.gencov` | Genetic covariance matrix |
| `<outfile>.gencor` | Genetic correlation matrix |

## From `transform()`
| File | Description |
|---|---|
| `<outfile>.weights` | StratGWAS transformation weights |
| `<outfile>.transformed` | Transformed phenotype values |

## From `linear()`
| File | Description |
|---|---|
| `<outfile>.assoc` | Final GWAS association results |