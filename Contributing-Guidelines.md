Thank you for your interest!

# Overview

The `SingleCellMultiModal` package aims to provide datasets that have similar
pre-processing techniques from several different technologies. In particular,
our initial focus is on providing data from `scNMT` and `scM&T` technologies
but all multi-modal technologies are welcome.

# List of Multi-modal Datasets

Please see this spreadsheet for a list of available datasets:
[Google Drive Sheet](https://drive.google.com/drive)

# Contributing

In order to contribute, we require data in a specific format.
Aside from the usual required metadata documentation in
`inst/extdata/metadata.csv`, contributors are required to add a name to the
`DataType` column in the metadata table that indicates the name of the
contributed dataset.

## vignettes

Contributors are required to demonstrate user-level functionality via
examples in a vignette for each contributed dataset.

## R

Ideally, the interface for the contributed dataset should be similar to that
of `scNMT` so that users have a sense of consistency in the usage of the
package. This means having one main function that returns a
`MultiAssayExperiment` object and having options that show the user what
datasets are available for a particular technology. Contributors should use
`roxygen2` for documenting datasets.

## inst/*

### extdata/

The data should be organized in a data directory (`dataDir` in `make_metadata`)
that reflects the name of the dataset and documented in the `metadata.csv`. A
small table will reflect the documentation of the `ExperimentHub` fields, these
include:

* ResourceName
* Title
* Description
* BiocVersion
* Genome
* SourceType
* SourceUrl
* SourceVersion
* Species
* TaxonomyId
* Coordinate_1_based
* DataProvider
* Maintainer
* RDataPath
* RDataClass
* DispatchClass
* DataType

[Work In Progress]
