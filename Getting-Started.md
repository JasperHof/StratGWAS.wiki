# Getting Started

## Installation

You can install StratGWAS from GitHub using `devtools`:

```r
# install.packages("devtools")
devtools::install_github("jasperhof/StratGWAS")
```

StratGWAS depends on PLINK-format genotype data for genetic covariance estimation. Make sure you have a `.bed/.bim/.fam` fileset available.

## Quick Start

```r
library(StratGWAS)

# Load example data
data(pheno)       # Binary phenotype (0 = control, 1 = case)
data(strat_cont)  # Continuous stratification variable (e.g. age at diagnosis)
data(cov)         # Covariates (e.g. PCs, sex, age)

# Point to your PLINK genotype file (without extension)
filename <- "path/to/your/genotypes"
outfile  <- "path/to/output/prefix"

# Run the four-step workflow
strata  <- stratify(pheno, strat_cont = strat_cont, K = 5)
gencov  <- compute_gencov(strata, filename, cov = cov, nr_blocks = 1000, outfile)
trans   <- transform(strata, gencov, outfile)
linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)
```