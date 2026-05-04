# Examples

The `StratGWAS` package includes example data to run StratGWAS. The following code can be run to load the data:
```
data(pheno)
data(strat_cont)
data(cov)

filename_bed <- system.file("extdata", "data.bed", package = "StratGWAS")
filename <- gsub(".bed", "", filename_bed)
outfile <- tempfile("gwas")
```

It is also possible to load a categorical stratification variable using `data(strat_cat)`.
Next, the following functions execute the StratGWAS workflow:

```     
library(StratGWAS)

strata <- stratify(pheno, strat_cont = strat_cont, K = 5)
gencov <- compute_gencov(strata, filename, nr_blocks = 1000, outfile)
trans <- transform(strata, gencov, outfile)
linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)
```

To repeat this procedure with a categorical stratification variable, the user should specify `strat_cat = strat_cat` in the `stratify()` step. Note that it is possible to use this in combination with continuous stratification variables.

The summary statistics can be viewed by loading the file `<outfile>.assoc`
```
sum <- read.table(paste0(outfile, ".assoc"), head = T)

head(sum, 3)
  Chromosome Predictor Basepair A1 A2        Beta        SE     Chisq        P
1          1      snp0        0  A  B  0.00166251 0.0141449 0.0138142 0.906437
2          1      snp1        1  A  B -0.01600430 0.0141432 1.2805000 0.257806
3          1      snp2        2  B  A -0.02067330 0.0141419 2.1369900 0.143784
     N    MAF Miss
1 5000 0.1599    0
2 5000 0.3351    0
3 5000 0.3346    0
```

And the subgroup weights can be viewed by loading the file `<outfile>.weights`
```
weights <- read.table(paste0(outfile, ".weights"), head = T)

print(weights)
                 weights
continuous_1_1 0.2685525
continuous_1_2 0.3246365
continuous_1_3 0.3452490
continuous_1_4 0.5757911
continuous_1_5 0.6097200
```