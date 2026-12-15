# Examples

The `StratGWAS` package includes example data to run StratGWAS. The following code can be run to load the data:
```
library(StratGWAS)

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
  Chromosome Predictor Basepair A1 A2        BETA        SE     Chisq        P
1          1      snp0        1  A  B  0.00157343 0.0141449 0.0123734 0.911429
2          1      snp1        2  A  B -0.01622960 0.0141431 1.3168100 0.251165
3          1      snp2        3  B  A -0.02062590 0.0141420 2.1271900 0.144706
     N    MAF Miss BETA_CaseControl P_CaseControl Pass_CaseControl
1 5000 0.1599    0        0.0104287      0.460933            FALSE
2 5000 0.3351    0       -0.0157937      0.264122            FALSE
3 5000 0.3346    0       -0.0208972      0.139493            FALSE
  P_Het_continuous_1
1          0.1973528
2          0.9791509
3          0.9826614
```

The first columns contain the results for the transformed phenotype. The remaining columns help to screen for false positives: `BETA_CaseControl` and `P_CaseControl` contain the results from case-control GWAS, `Pass_CaseControl` indicates whether the SNP reaches P < 1e-5 in case-control GWAS, and `P_Het_continuous_1` contains the p value from Cochran's Q test for heterogeneous effects across subgroups of the stratification variable. We recommend that SNPs significant for the transformed phenotype are only considered associated with the binary trait if `Pass_CaseControl` is `TRUE`.

The subgroup weights can be viewed by loading the file `<outfile>.weights`
```
weights <- read.table(paste0(outfile, ".weights"), head = T)

print(weights)
                 weights weights_SE weights_uni weights_uni_SE cont_means
continuous_1_1 0.2622772 0.06877680   0.2623039     0.06877680  0.1263042
continuous_1_2 0.3691096 0.06337536   0.3689756     0.06337536  0.3697676
continuous_1_3 0.3675119 0.07000448   0.3673791     0.07000448  0.6583630
continuous_1_4 0.4836812 0.04238631   0.4835092     0.04238631  1.0384145
continuous_1_5 0.6526533 0.04090411   0.6526529     0.04090411  1.7965665
```

Here, `weights` and `weights_SE` contain the StratGWAS weights with their jackknife standard errors, `weights_uni` and `weights_uni_SE` contain the weights obtained when analysing each stratification variable individually, and `cont_means` contains the mean of the stratification variable within each subgroup.

The labels of the subgroups are described in the file `<outfile>.strata_info`
```
info <- read.table(paste0(outfile, ".strata_info"), head = T, sep = "\t")

print(info[, c("Label", "Variable", "Stratum", "N", "N_cases")])
           Label               Variable      Stratum    N N_cases
1    casecontrol case-control phenotype         <NA> 5000    2522
2 continuous_1_1                  Phen1 quantile 1/5 2983     505
3 continuous_1_2                  Phen1 quantile 2/5 2982     504
4 continuous_1_3                  Phen1 quantile 3/5 2982     504
5 continuous_1_4                  Phen1 quantile 4/5 2982     504
6 continuous_1_5                  Phen1 quantile 5/5 2983     505
7   continuous_1                  Phen1         <NA> 5000      NA
```

Each row corresponds to a set of summary statistics written to `<outfile>.<label>.assoc`. For example, `<outfile>.casecontrol.assoc` contains the case-control GWAS, and `<outfile>.continuous_1_5.assoc` the GWAS of cases in the highest quantile of the stratification variable versus all controls.