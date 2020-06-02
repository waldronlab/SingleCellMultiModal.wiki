June 02, 2020

# Overview

Thank you for your interest\!

The `SingleCellMultiModal` package aims to provide datasets that have
similar pre-processing techniques from several different technologies.
In particular, our initial focus is on providing data from `scNMT` and
`scM&T` technologies but all multi-modal technologies are welcome.

# List of Multi-modal Datasets

Please see this spreadsheet for a list of available datasets: [Google
Drive Sheet](https://docs.google.com/spreadsheets/d/14Eq_Bt_3tKx_t1UDwan0qZZGWNyK-d2WLXtmoPGB5To/edit)

# Contributing

In order to contribute, we require data in a specific format. Aside from
the usual required `metadata.csv` documentation in the package,
contributors are required to add a name to the `DataType` column in the
metadata table that indicates the name of the contributed dataset.

``` r
library(SingleCellMultiModal)
```

``` r
meta <- system.file("extdata", "metadata.csv", package = "SingleCellMultiModal",
    mustWork = TRUE)
head(read.csv(meta))
#>                Title
#> 1      scnmt_acc_cgi
#> 2     scnmt_acc_CTCF
#> 3      scnmt_acc_DHS
#> 4 scnmt_acc_genebody
#> 5     scnmt_acc_p300
#> 6 scnmt_acc_promoter
#>                                                          Description
#> 1      scnmt_acc_cgi data specific to the MOUSE_GASTRULATION project
#> 2     scnmt_acc_CTCF data specific to the MOUSE_GASTRULATION project
#> 3      scnmt_acc_DHS data specific to the MOUSE_GASTRULATION project
#> 4 scnmt_acc_genebody data specific to the MOUSE_GASTRULATION project
#> 5     scnmt_acc_p300 data specific to the MOUSE_GASTRULATION project
#> 6 scnmt_acc_promoter data specific to the MOUSE_GASTRULATION project
#>   BiocVersion Genome SourceType
#> 1        3.11     NA        RDS
#> 2        3.11     NA        RDS
#> 3        3.11     NA        RDS
#> 4        3.11     NA        RDS
#> 5        3.11     NA        RDS
#> 6        3.11     NA        RDS
#>                                                SourceUrl SourceVersion
#> 1 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#> 2 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#> 3 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#> 4 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#> 5 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#> 6 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ         1.0.0
#>        Species TaxonomyId Coordinate_1_based
#> 1 Mus musculus      10090                 NA
#> 2 Mus musculus      10090                 NA
#> 3 Mus musculus      10090                 NA
#> 4 Mus musculus      10090                 NA
#> 5 Mus musculus      10090                 NA
#> 6 Mus musculus      10090                 NA
#>                                                      DataProvider
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 2 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 3 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 4 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 5 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 6 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#>                                    Maintainer RDataClass DispatchClass
#> 1 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#> 2 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#> 3 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#> 4 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#> 5 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#> 6 Marcel Ramos <marcel.ramos@roswellpark.org>     matrix           Rda
#>             ResourceName
#> 1      scnmt_acc_cgi.rda
#> 2     scnmt_acc_CTCF.rda
#> 3      scnmt_acc_DHS.rda
#> 4 scnmt_acc_genebody.rda
#> 5     scnmt_acc_p300.rda
#> 6 scnmt_acc_promoter.rda
#>                                                        RDataPath
#> 1      SingleCellMultiModal/mouse_gastrulation/scnmt_acc_cgi.rda
#> 2     SingleCellMultiModal/mouse_gastrulation/scnmt_acc_CTCF.rda
#> 3      SingleCellMultiModal/mouse_gastrulation/scnmt_acc_DHS.rda
#> 4 SingleCellMultiModal/mouse_gastrulation/scnmt_acc_genebody.rda
#> 5     SingleCellMultiModal/mouse_gastrulation/scnmt_acc_p300.rda
#> 6 SingleCellMultiModal/mouse_gastrulation/scnmt_acc_promoter.rda
#>             DataType
#> 1 mouse_gastrulation
#> 2 mouse_gastrulation
#> 3 mouse_gastrulation
#> 4 mouse_gastrulation
#> 5 mouse_gastrulation
#> 6 mouse_gastrulation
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
(
    docu <- system.file("extdata", "docuData", "singlecellmultimodal.csv",
        package = "SingleCellMultiModal", mustWork = TRUE)
)
#> [1] "/media/mr148/1D24A0EA4286043C1/bioc-devel/SingleCellMultiModal/extdata/docuData/singlecellmultimodal.csv"
```

Contributors should add an additional row that documents the contributed
dataset. The example below shows the currently present datasets
(`dataType = "mouse_gastrulation"`):

``` r
(
    scmeta <- read.csv(docu, header = TRUE)
)
#>                                                      DataProvider TaxonomyId
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#>        Species                                              SourceUrl
#> 1 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#>   SourceType           dataType
#> 1        RDS mouse_gastrulation
```

Contributors can create an entry to `singlecellmultimodal.csv` as a
`data.frame` and add the row. In this example, we create the data
already contained in the `.csv` file:

``` r
(
    scmeta <- data.frame(
        DataProvider =
            "Dept. of Bioinformatics, The Babraham Institute, United Kingdom",
        TaxonomyId = "10090",
        Species = "Mus musculus",
        SourceUrl = "https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ",
        SourceType = "RDS",
        dataType = "mouse_gastrulation",
        stringsAsFactors = FALSE)
)
#>                                                      DataProvider TaxonomyId
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom      10090
#>        Species                                              SourceUrl
#> 1 Mus musculus https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ
#>   SourceType           dataType
#> 1        RDS mouse_gastrulation
```

If the contributor can then append the metadata to the existing file.

### Saving the data

After creating the documentation `data.frame`, the contributor can save
the dataset as a `.csv` file using `write.csv` and append to the
existing documentation file.

``` r
write.csv(
    scmeta,
    file = "../inst/extdata/docuData/singlecellmultimodal.csv",
    append = TRUE,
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
(
    advMeta <- data.frame(
        DataProvider = c("Institute of Population Genetics",
            "Genetic Science Center"),
        TaxonomyId = c("9606", "9606"),
        Species = c("Homo sapiens", "Homo sapiens"),
        SourceUrl = c("https://science/org", "https://science/gov"),
        SourceType = c("RDS", "XML"),
        dataType = "human_genetics",
        stringsAsFactors = FALSE)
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
    doc_file = "../inst/extdata/docuData/singlecellmultimodal.csv",
    pkg_name = "SingleCellMultiModal",
    append = TRUE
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

    #> R version 4.0.0 Patched (2020-05-16 r78478)
    #> Platform: x86_64-pc-linux-gnu (64-bit)
    #> Running under: Ubuntu 20.04 LTS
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
    #> [1] stats4    parallel  stats     graphics  grDevices utils     datasets 
    #> [8] methods   base     
    #> 
    #> other attached packages:
    #>  [1] SingleCellMultiModal_1.1.2  MultiAssayExperiment_1.15.2
    #>  [3] SummarizedExperiment_1.19.4 DelayedArray_0.15.1        
    #>  [5] matrixStats_0.56.0          Biobase_2.49.0             
    #>  [7] GenomicRanges_1.41.1        GenomeInfoDb_1.25.0        
    #>  [9] IRanges_2.23.5              S4Vectors_0.27.8           
    #> [11] BiocGenerics_0.35.2         nvimcom_0.9-83             
    #> [13] colorout_1.2-2             
    #> 
    #> loaded via a namespace (and not attached):
    #>  [1] Rcpp_1.0.4.6                  lattice_0.20-41              
    #>  [3] assertthat_0.2.1              digest_0.6.25                
    #>  [5] mime_0.9                      BiocFileCache_1.13.0         
    #>  [7] R6_2.4.1                      RSQLite_2.2.0                
    #>  [9] evaluate_0.14                 httr_1.4.1                   
    #> [11] pillar_1.4.4                  zlibbioc_1.35.0              
    #> [13] rlang_0.4.6                   curl_4.3                     
    #> [15] blob_1.2.1                    Matrix_1.2-18                
    #> [17] rmarkdown_2.1                 AnnotationHub_2.21.0         
    #> [19] stringr_1.4.0                 RCurl_1.98-1.2               
    #> [21] bit_1.1-15.2                  shiny_1.4.0.2                
    #> [23] compiler_4.0.0                httpuv_1.5.3.1               
    #> [25] xfun_0.14                     pkgconfig_2.0.3              
    #> [27] htmltools_0.4.0               tidyselect_1.1.0             
    #> [29] tibble_3.0.1                  GenomeInfoDbData_1.2.3       
    #> [31] interactiveDisplayBase_1.27.4 codetools_0.2-16             
    #> [33] crayon_1.3.4                  dplyr_0.8.5                  
    #> [35] dbplyr_1.4.4                  later_1.0.0                  
    #> [37] bitops_1.0-6                  rappdirs_0.3.1               
    #> [39] grid_4.0.0                    xtable_1.8-4                 
    #> [41] lifecycle_0.2.0               DBI_1.1.0                    
    #> [43] magrittr_1.5                  stringi_1.4.6                
    #> [45] XVector_0.29.1                promises_1.1.0               
    #> [47] ellipsis_0.3.1                vctrs_0.3.0                  
    #> [49] tools_4.0.0                   bit64_0.9-7                  
    #> [51] glue_1.4.1                    purrr_0.3.4                  
    #> [53] BiocVersion_3.12.0            fastmap_1.0.1                
    #> [55] yaml_2.2.1                    AnnotationDbi_1.51.0         
    #> [57] ExperimentHub_1.15.0          BiocManager_1.30.10          
    #> [59] memoise_1.1.0                 knitr_1.28

</details>
