# Installation 

Currently, this tool can be downloaded directly from github with the install_github function from devtools.

```
# Install devtools from CRAN
install.packages("devtools")

# Load it into R
library("devtools")

# Install the cell type naming application from github
install_github("something/here")
```

# Prerequisites

This tool requires several R packages to run. The code below can be used to download any R packages that are not already installed. 

```
# List of packages required
required_packages <- c("reshape2", "dplyr", "tidyr", "stringr", "readxl", "zip", 
                       "heatmaply", "RColorBrewer", "ggridges", "scales", 
                       "shiny", "shinybusy", "DT", "shinyjs", "shinyvalidate",
                       "httr", "jsonlite")

# Check if the packages have already been installed
download_packages <- required_packages[!(required_packages %in% installed.packages()[,"Package"])]

# Install packages that were not previously installed
if(length(download_packages)) {
  install.packages(download_packages)
} 

# Check that all packages were installed and can be loaded into R
lapply(required_packages, require, character.only = TRUE)
 ```

Additionally, if the user is using default references, they must have an internet connection so all ontologies and Wikidata can be used.
