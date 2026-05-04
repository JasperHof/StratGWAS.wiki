The `StratGWAS` package includes example data to run StratGWAS. The following code can be run to load the data:
```
data(pheno)
data(strat_cont)
data(cov)

filename_bed <- system.file("extdata", "data.bed", package = "StratGWAS")
filename <- gsub(".bed", "", filename_bed)
outfile <- tempfile("gwas")
```

Next, the following functions execute the StratGWAS workflow:

```     
library(StratGWAS)

strata <- stratify(pheno, strat_cont = strat_cont, K = 5)
gencov <- compute_gencov(strata, filename, nr_blocks = 1000, outfile)
trans <- transform(strata, gencov, outfile)
linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)
```

The summary statistics can be viewed by loading the file `<outfile>.assoc`
```
sum <- read.table(paste0(outfile, ".assoc"), head = T)

head(sum)
  Chromosome Predictor Basepair A1 A2        Beta        SE     Chisq        P
1          1      snp0        0  A  B  0.00166251 0.0141449 0.0138142 0.906437
2          1      snp1        1  A  B -0.01600430 0.0141432 1.2805000 0.257806
3          1      snp2        2  B  A -0.02067330 0.0141419 2.1369900 0.143784
4          1      snp3        3  A  B  0.00613000 0.0141447 0.1878170 0.664740
5          1      snp4        4  A  B -0.00132611 0.0141450 0.0087893 0.925307
6          1      snp5        5  A  B  0.01567740 0.0141432 1.2287100 0.267657
     N    MAF Miss
1 5000 0.1599    0
2 5000 0.3351    0
3 5000 0.3346    0
4 5000 0.3778    0
5 5000 0.3795    0
6 5000 0.3830    0
```