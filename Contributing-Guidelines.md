August 28, 2020

# Overview

Thank you for your interest\!

The `SingleCellMultiModal` package aims to provide datasets that have
similar pre-processing techniques from several different technologies.
In particular, our initial focus is on providing data from `scNMT` and
`scM&T` technologies but all multi-modal technologies are welcome.

# List of Multi-modal Datasets

Please see this spreadsheet for a list of available datasets: [Google
Drive Sheet](https://drive.google.com/drive)

# Contributing

In order to contribute, we require data in a specific format. Aside from
the usual required `metadata.csv` documentation in the package,
contributors are required to add a name to the `DataType` column in the
metadata table that indicates the name of the contributed dataset.

``` r
library(SingleCellMultiModal)
```

``` r
meta <- system.file("extdata", "metadata.csv",
    package = "SingleCellMultiModal", mustWork = TRUE)
head(read.csv(meta))
#>             DataType           ResourceName
#> 1 mouse_gastrulation      scnmt_acc_cgi.rda
#> 2 mouse_gastrulation     scnmt_acc_CTCF.rda
#> 3 mouse_gastrulation      scnmt_acc_DHS.rda
#> 4 mouse_gastrulation scnmt_acc_genebody.rda
#> 5 mouse_gastrulation     scnmt_acc_p300.rda
#> 6 mouse_gastrulation scnmt_acc_promoter.rda
#>                                                        RDataPath DispatchClass
#> 1      SingleCellMultiModal/mouse_gastrulation/scnmt_acc_cgi.rda           Rda
#> 2     SingleCellMultiModal/mouse_gastrulation/scnmt_acc_CTCF.rda           Rda
#> 3      SingleCellMultiModal/mouse_gastrulation/scnmt_acc_DHS.rda           Rda
#> 4 SingleCellMultiModal/mouse_gastrulation/scnmt_acc_genebody.rda           Rda
#> 5     SingleCellMultiModal/mouse_gastrulation/scnmt_acc_p300.rda           Rda
#> 6 SingleCellMultiModal/mouse_gastrulation/scnmt_acc_promoter.rda           Rda
#>   RDataClass                                  Maintainer
#> 1     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#> 2     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#> 3     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#> 4     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#> 5     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#> 6     matrix Marcel Ramos <marcel.ramos@roswellpark.org>
#>                                                      DataProvider
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 2 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 3 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 4 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 5 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 6 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#>   Coordinate_1_based TaxonomyId      Species SourceVersion
#> 1                 NA      10090 Mus musculus         1.0.0
#> 2                 NA      10090 Mus musculus         1.0.0
#> 3                 NA      10090 Mus musculus         1.0.0
#> 4                 NA      10090 Mus musculus         1.0.0
#> 5                 NA      10090 Mus musculus         1.0.0
#> 6                 NA      10090 Mus musculus         1.0.0
#>                                                SourceUrl SourceType Genome
#> 1 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#> 2 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#> 3 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#> 4 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#> 5 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#> 6 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS     NA
#>   BiocVersion
#> 1        3.12
#> 2        3.12
#> 3        3.12
#> 4        3.12
#> 5        3.12
#> 6        3.12
#>                                                          Description
#> 1      scnmt_acc_cgi data specific to the MOUSE_GASTRULATION project
#> 2     scnmt_acc_CTCF data specific to the MOUSE_GASTRULATION project
#> 3      scnmt_acc_DHS data specific to the MOUSE_GASTRULATION project
#> 4 scnmt_acc_genebody data specific to the MOUSE_GASTRULATION project
#> 5     scnmt_acc_p300 data specific to the MOUSE_GASTRULATION project
#> 6 scnmt_acc_promoter data specific to the MOUSE_GASTRULATION project
#>                Title
#> 1      scnmt_acc_cgi
#> 2     scnmt_acc_CTCF
#> 3      scnmt_acc_DHS
#> 4 scnmt_acc_genebody
#> 5     scnmt_acc_p300
#> 6 scnmt_acc_promoter
```

# vignettes

Contributors are required to demonstrate user-level functionality via
examples in a vignette for each contributed dataset.

# R

Ideally, the interface for the contributed dataset should be similar to
that of `scNMT` so that users have a sense of consistency in the usage
of the package. This means having one main function that returns a
`MultiAssayExperiment` object and having options that show the user what
datasets are available for a particular technology. Contributors should
use `roxygen2` for documenting datasets.

See the current example for implementation details:

``` r
scNMT(dataType = "mouse_gastrulation", mode = "*", dry.run = TRUE)
#> Available data modes for
#>   mouse_gastrulation:
#>     acc_cgi, acc_CTCF, acc_DHS, acc_genebody,
#>     acc_p300, acc_promoter, met_cgi,
#>     met_CTCF, met_DHS, met_genebody,
#>     met_p300, met_promoter, rna
```

# inst/\*

## extdata/

The data should be organized in a data directory (`directory` argument
in `make_metadata`) that includes another folder with the name of the
dataset (`dataDir` in `make_metadata`) and documented in the
`metadata.csv` under the `DataType` name. The fields required by
`ExperimentHub` are listed here:

  - ResourceName
  - Title
  - Description
  - BiocVersion
  - Genome
  - SourceType
  - SourceUrl
  - SourceVersion
  - Species
  - TaxonomyId
  - Coordinate\_1\_based
  - DataProvider
  - Maintainer
  - RDataPath
  - RDataClass
  - DispatchClass
  - DataType

To make it easy for contributions, we’ve provided a mechanism for easy
documentation using a file from a `data.frame`.

Interested contributors should modify the file in the location here:

``` r
docu <- system.file("extdata", "docuData", "singlecellmultimodalv2.csv",
    package = "SingleCellMultiModal", mustWork = TRUE)
docu
#> [1] "/media/mr148/1D24A0EA4286043C1/bioc-devel/SingleCellMultiModal/extdata/docuData/singlecellmultimodalv2.csv"
```

Contributors should add an additional row that documents the contributed
dataset. The example below shows the currently present datasets
(`dataType = "mouse_gastrulation"`):

``` r
read.csv(docu, header = TRUE)
#>                                                      DataProvider TaxonomyId
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#> 2 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#>        Species                                              SourceUrl
#> 1 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#> 2 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#>   SourceType SourceVersion           DataType
#> 1        RDS         1.0.0 mouse_gastrulation
#> 2        RDS         2.0.0 mouse_gastrulation
#>                                    Maintainer
#> 1 Marcel Ramos <marcel.ramos@roswellpark.org>
#> 2 Marcel Ramos <marcel.ramos@roswellpark.org>
```

Contributors can create an entry to `singlecellmultimodal.csv` as a
`data.frame` and add the row. In this example, we create the data
already contained in the `.csv` file:

``` r
scmeta <- data.frame(
    DataProvider =
        "Dept. of Bioinformatics, The Babraham Institute, United Kingdom",
    TaxonomyId = "10090",
    Species = "Mus musculus",
    SourceUrl = "https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ",
    SourceType = "RDS",
    SourceVersion = c("1.0.0", "2.0.0"),
    DataType = "mouse_gastrulation",
    Maintainer = "Marcel Ramos <marcel.ramos@roswellpark.org>",
    stringsAsFactors = FALSE
)
scmeta
#>                                                      DataProvider TaxonomyId
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#> 2 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#>        Species                                              SourceUrl
#> 1 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#> 2 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#>   SourceType SourceVersion           DataType
#> 1        RDS         1.0.0 mouse_gastrulation
#> 2        RDS         2.0.0 mouse_gastrulation
#>                                    Maintainer
#> 1 Marcel Ramos <marcel.ramos@roswellpark.org>
#> 2 Marcel Ramos <marcel.ramos@roswellpark.org>
```

If the contributor can then append the metadata to the existing file.

### Saving the data

After creating the documentation `data.frame`, the contributor can save
the dataset as a `.csv` file using `write.csv` and append to the
existing documentation file.

``` r
write.csv(
    scmeta,
    file = "inst/extdata/docuData/singlecellmultimodal.csv",
    row.names = FALSE
)
```

## Documenting diverse data

In the case that the contributed data is not uniform, meaning that there
are multiple file types in the data type folder, the `data.frame` will
have to account for *all* contributed data files. For example, if the
contributed data has a number of different source types, the contributor
is required to create a `data.frame` with the number of rows equal to
the number of files to be uploaded.

In this example, we have two datasets from different source types and
formats:

``` r
data.frame(
    DataProvider = c("Institute of Population Genetics",
        "Genetic Science Center"),
    TaxonomyId = "9606",
    Species = "Homo sapiens",
    SourceUrl = c("https://science/org", "https://science/gov"),
    SourceType = c("RDS", "XML"),
    dataType = "human_genetics",
    stringsAsFactors = FALSE
)
#>                       DataProvider TaxonomyId      Species           SourceUrl
#> 1 Institute of Population Genetics       9606 Homo sapiens https://science/org
#> 2           Genetic Science Center       9606 Homo sapiens https://science/gov
#>   SourceType       dataType
#> 1        RDS human_genetics
#> 2        XML human_genetics
```

## scripts/

Once the data is ready, the user can use the function in
`make-metadata.R` in the `scripts` folder. A typical call to
`make_metadata` will either add to the metadata or replace it entirely.
The easiest for current contributors is to `append` rows to the metadata
file.

``` r
make_metadata(
    directory = "~/data/",
    dataDirs = "mouse_gastrulation", # also the name of the DataType
    ext_pattern = "\\.[Rr][Dd][Aa]$",
    doc_file = "../inst/extdata/docuData/singlecellmultimodalv3.csv",
    pkg_name = "SingleCellMultiModal",
    append = TRUE,
    dry.run = TRUE
)
```

The user may also wish to run `dry.run=TRUE` to see the output
`data.frame` to be added to the `metadata.csv` file.

``` r
make_metadata(
    directory = "~/data/",
    dataDirs = "contributed_data", # also the name of the DataType
    ext_pattern = "\\.[Rr][Dd][Aa]$",
    doc_file = "../inst/extdata/docuData/mymeta.csv",
    pkg_name = "SingleCellMultiModal",
    append = TRUE,
    dry.run = TRUE
)
```

*Note*. The `make_metadata` function should be run from the base package
directory from a GitHub / git checkout (`git clone ...`).

The contributor should then create a Pull Request on
[GitHub](https://github.com/waldronlab/SingleCellMultiModal/pulls).

If you are interested in contributing, I can help you go over the
contribution and submission. Please contact me either on the
[Bioc-community Slack](https://community-bioc.slack.com) (mramos148) or
at marcel {dot} ramos \[at\] sph (dot) cuny (dot) edu. If you need to
sign up to the community Slack channel, follow this link:
<https://bioc-community.herokuapp.com/>

## sessionInfo

<details>

<summary> sessionInfo </summary>

    #> R version 4.0.2 Patched (2020-07-19 r78887)
    #> Platform: x86_64-pc-linux-gnu (64-bit)
    #> Running under: Ubuntu 20.04.1 LTS
    #> 
    #> Matrix products: default
    #> BLAS:   /usr/lib/x86_64-linux-gnu/blas/libblas.so.3.9.0
    #> LAPACK: /usr/lib/x86_64-linux-gnu/lapack/liblapack.so.3.9.0
    #> 
    #> locale:
    #>  [1] LC_CTYPE=en_US.UTF-8       LC_NUMERIC=C              
    #>  [3] LC_TIME=en_US.UTF-8        LC_COLLATE=en_US.UTF-8    
    #>  [5] LC_MONETARY=en_US.UTF-8    LC_MESSAGES=en_US.UTF-8   
    #>  [7] LC_PAPER=en_US.UTF-8       LC_NAME=C                 
    #>  [9] LC_ADDRESS=C               LC_TELEPHONE=C            
    #> [11] LC_MEASUREMENT=en_US.UTF-8 LC_IDENTIFICATION=C       
    #> 
    #> attached base packages:
    #> [1] parallel  stats4    stats     graphics  grDevices utils     datasets 
    #> [8] methods   base     
    #> 
    #> other attached packages:
    #>  [1] SingleCellMultiModal_1.1.7  MultiAssayExperiment_1.15.3
    #>  [3] SummarizedExperiment_1.19.6 DelayedArray_0.15.7        
    #>  [5] matrixStats_0.56.0          Matrix_1.2-18              
    #>  [7] Biobase_2.49.0              GenomicRanges_1.41.6       
    #>  [9] GenomeInfoDb_1.25.10        IRanges_2.23.10            
    #> [11] S4Vectors_0.27.12           BiocGenerics_0.35.4        
    #> 
    #> loaded via a namespace (and not attached):
    #>  [1] Rcpp_1.0.5                    lattice_0.20-41              
    #>  [3] assertthat_0.2.1              digest_0.6.25                
    #>  [5] mime_0.9                      BiocFileCache_1.13.1         
    #>  [7] R6_2.4.1                      RSQLite_2.2.0                
    #>  [9] evaluate_0.14                 httr_1.4.2                   
    #> [11] pillar_1.4.6                  zlibbioc_1.35.0              
    #> [13] rlang_0.4.7                   curl_4.3                     
    #> [15] blob_1.2.1                    rmarkdown_2.3                
    #> [17] AnnotationHub_2.21.3          stringr_1.4.0                
    #> [19] RCurl_1.98-1.2                bit_4.0.4                    
    #> [21] shiny_1.5.0                   compiler_4.0.2               
    #> [23] httpuv_1.5.4                  xfun_0.16                    
    #> [25] pkgconfig_2.0.3               htmltools_0.5.0              
    #> [27] tidyselect_1.1.0              tibble_3.0.3                 
    #> [29] GenomeInfoDbData_1.2.3        interactiveDisplayBase_1.27.5
    #> [31] codetools_0.2-16              crayon_1.3.4                 
    #> [33] dplyr_1.0.2                   dbplyr_1.4.4                 
    #> [35] later_1.1.0.1                 bitops_1.0-6                 
    #> [37] rappdirs_0.3.1                grid_4.0.2                   
    #> [39] xtable_1.8-4                  lifecycle_0.2.0              
    #> [41] DBI_1.1.0                     magrittr_1.5                 
    #> [43] stringi_1.4.6                 XVector_0.29.3               
    #> [45] promises_1.1.1                ellipsis_0.3.1               
    #> [47] generics_0.0.2                vctrs_0.3.2                  
    #> [49] tools_4.0.2                   bit64_4.0.2                  
    #> [51] glue_1.4.1                    purrr_0.3.4                  
    #> [53] BiocVersion_3.12.0            fastmap_1.0.1                
    #> [55] yaml_2.2.1                    AnnotationDbi_1.51.3         
    #> [57] ExperimentHub_1.15.2          BiocManager_1.30.10.5        
    #> [59] memoise_1.1.0                 knitr_1.29

</details>
