April 28, 2020

# Contributing Guidelines

## Overview

Thank you for your interest\!

The `SingleCellMultiModal` package aims to provide datasets that have
similar pre-processing techniques from several different technologies.
In particular, our initial focus is on providing data from `scNMT` and
`scM&T` technologies but all multi-modal technologies are welcome.

## List of Multi-modal Datasets

Please see this spreadsheet for a list of available datasets: [Google
Drive Sheet](https://drive.google.com/drive)

## Contributing

In order to contribute, we require data in a specific format. Aside from
the usual required `metadata.csv` documentation in the package,
contributors are required to add a name to the `DataType` column in the
metadata table that indicates the name of the contributed dataset.

``` r
library(SingleCellMultiModal)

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

## vignettes

Contributors are required to demonstrate user-level functionality via
examples in a vignette for each contributed dataset.

## R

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

## inst/\*

### extdata/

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
(docu <- system.file("extdata", "docuData", "singlecellmultimodal.csv",
    package = "SingleCellMultiModal", mustWork = TRUE))
#> [1] "/media/mr148/1D24A0EA4286043C1/bioc-devel/SingleCellMultiModal/extdata/docuData/singlecellmultimodal.csv"
```

Contributors should add an additional row that documents the contributed
dataset. The example below shows the currently present datasets
(`dataType = "mouse_gastrulation"`):

``` r
(scmeta <- read.table(docu, header = TRUE))
#>                                                      DataProvider
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#>   TaxonomyId      Species
#> 1      10090 Mus musculus
#>                                                SourceUrl SourceType
#> 1 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS
```

Contributors can create an entry to `singlecellmultimodal.csv` as a
`data.frame` and add the row:

``` r
(mymeta <- data.frame(
    DataProvider = "Institute for Population Genetics",
    TaxonomyId = "9606",
    Species = "Homo sapiens",
    SourceUrl = "https://online/location/where/data/is/obtained",
    SourceType = "RDA",
    stringsAsFactors = FALSE
))
#>                        DataProvider TaxonomyId      Species
#> 1 Institute for Population Genetics       9606 Homo sapiens
#>                                        SourceUrl SourceType
#> 1 https://online/location/where/data/is/obtained        RDA
```

If the contributor wishes to build the entire metadata, he/she should
bind the new metadata data.frame to the one obtained from the package:

``` r
(newtable <- rbind(scmeta, mymeta))
#>                                                      DataProvider
#> 1 Dept. of Bioinformatics, The Babraham Institute, United Kingdom
#> 2                               Institute for Population Genetics
#>   TaxonomyId      Species
#> 1      10090 Mus musculus
#> 2       9606 Homo sapiens
#>                                                SourceUrl SourceType
#> 1 https://cloudstor.aarnet.edu.au/plus/s/Xzf5vCgAEUVgbfQ        RDS
#> 2         https://online/location/where/data/is/obtained        RDA
```

#### Saving the data

After creating a metadata `data.frame`, the contributor can save the
dataset as a `.csv` file using `write.table`.

``` r
write.table(
    newtable,
    file = "../inst/extdata/docuData/singlecellmultimodal.csv",
    row.names = FALSE
)
```

If the contributor wishes to *append* only the contributed datasets to
the metadata, the contributor can set a unique file name to the saved
`data.frame`:

``` r
write.table(
    mymeta,
    file = "../inst/extdata/docuData/mymeta.csv",
    row.names = FALSE
)
```

### Documenting diverse data

In the case that the contributed data is not uniform, the `data.frame`
will account for all contributed data files. For example, if the
contributed data has a number of different source types, the contributor
is required to create a `data.frame` with the number of rows equal to
the number of files to be uploaded.

``` r
(advMeta <- data.frame(
    DataProvider = c("Institute of Population Genetics",
        "Genetic Science Center"),
    TaxonomyId = c("9606", "9606"),
    Species = c("Homo sapiens", "Homo sapiens"),
    SourceUrl = c("https://science/org", "https://science/gov"),
    SourceType = c("RDS", "XML"),
    stringsAsFactors = FALSE
))
#>                       DataProvider TaxonomyId      Species
#> 1 Institute of Population Genetics       9606 Homo sapiens
#> 2           Genetic Science Center       9606 Homo sapiens
#>             SourceUrl SourceType
#> 1 https://science/org        RDS
#> 2 https://science/gov        XML
```

Once the data is ready, the user can use the function in
`make-metadata.R`. A typicall call to `make_metadata` will either add to
the metadata or replace it entirely. The easiest for current
contributors is to `append` rows to the metadata file.

``` r
make_metadata(
    directory = "~/data/",
    dataDirs = "contributed_data", # also the name of the DataType
    ext_pattern = "\\.[Rr][Dd][Aa]$",
    doc_file = "../inst/extdata/docuData/mymeta.csv",
    pkg_name = "SingleCellMultiModal",
    append = TRUE
)
```

*Note*. The `make_metadata` function should be run from the base package
directory from a GitHub / git checkout (`git clone ...`).

The contributor should then create a Pull Request on
[GitHub](https://github.com/waldronlab/SingleCellMultiModal/pulls).

\[Work In Progress\]
