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
strata <- stratify(pheno, strat_cont = strat_cont, K = 5)
gencov <- compute_gencov(strata, filename, nr_blocks = 1000, outfile)
trans <- transform(strata, gencov, outfile)
linear(trans, filename, outfile, nr_blocks = 1000, cov = cov)
```

The summary statistics can be viewed by loading the file `<outfile>.assoc`
     
