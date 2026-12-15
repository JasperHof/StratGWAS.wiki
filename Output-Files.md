# Output Files

All output files share a common prefix specified via `<outfile>`.

## From `compute_gencov()`
| File | Description |
|---|---|
| `<outfile>.strata` | Multi-phenotype file for all analysed phenotypes |
| `<outfile>.strata_info` | Key linking each label to its stratification variable, subgroup, sample size and number of cases |
| `<outfile>.<label>.assoc` | GWAS results for each analysed phenotype |
| `<outfile>.ldscores` | LD scores (if not provided by the user) |
| `<outfile>.hers` | SNP heritabilities on observed and liability scale, with standard errors |
| `<outfile>.gencov` | Genetic covariance matrix |
| `<outfile>.gencor` | Genetic correlation matrix |
| `<outfile>.cohers` | Heritabilities and genetic covariances in long format, with standard errors |
| `<outfile>_<variable>.cochran` | Cochran's Q statistics per SNP, for each stratification variable |

### Labels of analysed phenotypes
`compute_gencov()` performs a GWAS for each of the following phenotypes, using linear regression:

| Label | Phenotype |
|---|---|
| `casecontrol` | Case-control phenotype |
| `continuous_j_k` | Subgroup `k` (quantile) of continuous stratification variable `j` |
| `categorical_j_k` | Subgroup `k` (category) of categorical stratification variable `j` |
| `continuous_j` | Continuous stratification variable `j` itself (used for the inflation criterion) |

For example, one continuous stratification variable with five subgroups and one categorical stratification variable with three categories results in ten sets of summary statistics (1 + 5 + 1 + 3). The same labels are used for the rows and columns of the `.hers`, `.gencov` and `.gencor` files, which therefore have ten rows in this example (here, the case-control phenotype is labelled `pheno`).

### Columns of `<outfile>.strata_info`
| Column | Description |
|---|---|
| `Label` | Label of the analysed phenotype |
| `File` | File containing its GWAS results |
| `Variable` | Name of the stratification variable, as provided by the user |
| `Stratum` | Quantile (continuous variables) or category (categorical variables) |
| `N` | Sample size (cases in the subgroup plus all controls) |
| `N_cases` | Number of cases in the subgroup |

### Columns of `<outfile>_<variable>.cochran`
| Column | Description |
|---|---|
| `snp` | SNP identifier |
| `beta_bar` | Inverse-variance weighted mean effect size across subgroups |
| `Q` | Cochran's Q statistic |
| `I2` | I² heterogeneity statistic (%) |
| `P_het` | P value of Cochran's Q test |

## From `transform()`
| File | Description |
|---|---|
| `<outfile>.weights` | StratGWAS weights per subgroup |
| `<outfile>.transformed` | Transformed phenotype values |

### Columns of `<outfile>.weights`
The file contains one row per subgroup (eight rows in the example above).

| Column | Description |
|---|---|
| `weights` | StratGWAS weight of the subgroup |
| `weights_SE` | Jackknife standard error of the weight |
| `weights_uni` | Weight when analysing each stratification variable individually |
| `weights_uni_SE` | Jackknife standard error of `weights_uni` |
| `cont_means` | Mean of the stratification variable within the subgroup (continuous variables only) |

Standard errors and `weights_uni` are only reported when `jack = TRUE` in `compute_gencov()` (the default).

## From `linear()`
| File | Description |
|---|---|
| `<outfile>.assoc` | Final GWAS association results |

### Columns of `<outfile>.assoc`
| Column | Description |
|---|---|
| `Chromosome`, `Predictor`, `Basepair`, `A1`, `A2` | SNP information |
| `BETA`, `SE`, `Chisq`, `P` | Association results for the transformed phenotype |
| `N`, `MAF`, `Miss` | Sample size, minor allele frequency and missingness rate |
| `BETA_CaseControl`, `P_CaseControl` | Effect size and p value from case-control GWAS |
| `Pass_CaseControl` | `TRUE` if `P_CaseControl` is below the threshold `p_cc` (default: 1e-5) |
| `P_Het_<variable>` | P value of Cochran's Q test for each stratification variable |

We recommend that SNPs significant for the transformed phenotype are only considered associated with the binary trait if `Pass_CaseControl` is `TRUE`.