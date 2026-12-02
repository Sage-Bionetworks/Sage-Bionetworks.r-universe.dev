# Sage-Bionetworks.r-universe.dev

This repository configures the [Sage Bionetworks R-universe](https://sage-bionetworks.r-universe.dev), which builds and distributes R packages maintained by Sage Bionetworks. The current package in this universe is [`synapser`](https://github.com/Sage-Bionetworks/synapser), the R client for the Synapse platform.

## Install `synapser`

Install the package from this universe, with CRAN available for dependencies:

```r
install.packages(
  "synapser",
  repos = c(
    "https://sage-bionetworks.r-universe.dev",
    "https://cloud.r-project.org"
  )
)
```

To use the Sage Bionetworks universe as a repository in future R sessions, add it to your repository options:

```r
options(repos = c(
  SageBionetworks = "https://sage-bionetworks.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))
```

Then install packages with `install.packages()` as usual. See the [`synapser` package page](https://sage-bionetworks.r-universe.dev/synapser) and its [documentation](https://r-docs.synapse.org/) for package details and usage.

## Package sources

The [`packages.json`](packages.json) file lists the packages built by this universe and points to their upstream source repositories and branches. For example, `synapser` is built from the [`Sage-Bionetworks/synapser`](https://github.com/Sage-Bionetworks/synapser) repository.

To request or report an issue with `synapser`, use the [package issue tracker](https://github.com/Sage-Bionetworks/synapser/issues).