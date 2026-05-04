# Background & Methods

## Motivation

Standard case-control GWAS treats all cases identically, ignoring heterogeneity within the case group. Cases with early onset, a specific disease subtype, or a particular comorbidity profile may carry a higher burden of disease-associated genetic variants. Ignoring this structure reduces statistical power.

## Approach

StratGWAS addresses this by:

1. **Stratifying** cases into subgroups based on one or more continuous or categorical variables
2. **Estimating genetic covariances** between strata using an approach similar to SumHer
3. **Computing a transformed phenotype** that upweights strata with greater genetic signal
4. **Running a standard linear GWAS** on the transformed phenotype

## When to Use StratGWAS

StratGWAS is most powerful when:
- Cases are clinically heterogeneous (e.g. multiple disease subtypes)
- A continuous severity or exposure variable is available (e.g. age at diagnosis, symptom score)
- This "stratification variable" has high genetic correlation with the binary trait