# robservatory

An R package with the utilities that the r-observatory pipelines share. It holds no data.
If you want data, start at [r-observatory/data](https://github.com/r-observatory/data) or
the site, [observe.rstats.dev](https://observe.rstats.dev).

It resolves an R package name, in any case, to its CRAN or Bioconductor identity. The names
come from two published tables: `cran_names_all`, in
[cran-archive](https://github.com/r-observatory/cran-archive), and `bioc_names_all`, in
[bioconductor-metadata](https://github.com/r-observatory/bioconductor-metadata). It downloads
nothing itself:

```sh
gh release download current --repo r-observatory/cran-archive --pattern cran-archive.db
gh release download current --repo r-observatory/bioconductor-metadata --pattern bioconductor-metadata.db
```

```r
# install.packages("pak")
pak::pak("r-observatory/robservatory@v0.1.0")

maps <- robservatory::load_identity("cran-archive.db", "bioconductor-metadata.db")
robservatory::resolve_identity("complexheatmap", maps = maps)
#> $origin         "bioc"
#> $canonical_name "ComplexHeatmap"
#> $identity_state "live"
#> $in_scope       TRUE
```

- `load_identity()` reads the two tables from files you have, and `resolve_identity_set()`
  makes the same lookup from two data frames.
- `resolve_identity()` resolves one name. A name in more than one table goes to live CRAN
  first, then live Bioconductor, archived CRAN and archived Bioconductor. A name in neither
  gives `origin` `"other"` and `in_scope` `FALSE`.
- `check_size()` says whether a table just fetched can be trusted: `FALSE` when it has fewer
  rows than a floor you set, or more than 2% fewer than last time.

The download pipelines pin `v0.1.0`.

## License

This repository is proprietary. Copyright (c) 2026 HJJB, LLC. All rights reserved; see [LICENSE](LICENSE).

## Feedback

Found a bug, a wrong number, or a missing package? Report it at [r-observatory/feedback](https://github.com/r-observatory/feedback/issues/new/choose). All feedback about R Observatory, the site, the data, and the pipelines, is tracked in one place.
