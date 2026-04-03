# Coheritability MPCE

This repository distributes the MPCE R package source tarball.

## Package

- Name: MPCE
- Current release tarball: MPCE_0.1.1.tar.gz
- Purpose: weighted GEE estimation of heritability and co-heritability in four-member family data.

## Install

In R:

```r
install.packages("MPCE_0.1.1.tar.gz", repos = NULL, type = "source")
```

## Main exported functions

- GEE_continuous_single_trait_wt
- GEE_binary_single_trait_wt
- GEE_continuous_two_traits_wt
- GEE_binary_two_traits_wt
- GEE_mixed_traits_wt

## Notes

- Version 0.1.1 includes convergence safeguards that stop iterative loops at 50 iterations and issue a warning when not converged.
