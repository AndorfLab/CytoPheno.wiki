# Overview
This section provides detailed descriptions of the side panel uploads and changeable parameters within the application. 

# General

## Type Pre-Gated Markers  
Any markers that were pre-gated should be inputted here. These markers will be excluded from the Median Difference Equation and treated as homogeneous across all clusters.    

For example, if the data was pre-gated for CD3 positive expression, enter ‘CD3+’ in the text input box. CD3 will be interpreted as positive for all clusters.  

## Select Cell Type Reference  
The user can choose between two options for the descriptive cell type reference:  
1. Default Reference: This option does not require the user to upload a reference file. It uses various built-in references, including the Cell Ontology, Protein Ontology, Wikidata, and curated datasets included with the application.  
2. File Upload: This option allows the user to upload a custom reference file containing descriptive cell type names and their associated marker definitions. The file should be a CSV with two columns:  
   * Name: The cell type identifier  
   * Markers: The protein marker names with associated qualifiers (‘positive’, ‘negative’, ‘low’, ‘high’, ‘+’, ‘++’, ‘-’). Markers and qualifiers should be separated by commas (`,`).    

An example marker-cell type reference file is available within the application (click ‘Download Example’ above the file upload box) and on this Github page (within the 'Example Data' folder). More information about this example data set can be found [[here|Example Data]].  

## Return Top Matches per Cluster  
Use this slider to specify the number of top matches (1-10) to return per cluster. Matches will be ordered by the modified Jaccard similarity score. 
 If multiple cell types have the same score, they will all be included. For example, if you request the top 3 matches but 5 cell types share the third highest score, the tool will output 7 matches for that cluster.    
   
It is recommended to output at least 5 matches per cluster, as some cell types may be closely related.   
## Save and Continue    
Click this button to proceed to the next substep.  
Note: Once clicked, this action cannot be undone. There is currently no "back" button to return to previous steps.  

## Reset to the Beginning  
Click this button to reset the application and return to the initial data upload screen.     
Note: This action cannot be undone. Any unsaved results will be lost unless downloaded.   

# Input Expression Data

## Upload Expression File   
The input file should include the cells (as rows) and markers (as columns) used in clustering. An additional column, labeled ‘Cluster’, should contain the cluster number to which each cell was assigned.    

For example, if 40 markers were used to define 50,000 cells, the CSV file should contain expression values for 50,000 rows and 41 columns (40 markers + the cluster column).     

An example expression input file is available within the application (click ‘Download Example’ above the file upload box) and on this Github page (within the 'Example Data' folder). More information about this example data set can be found [[here|Example Data]].  

## Select Hyperbolic Arcsine (Arcsinh) Transformation  
The Arcsinh transformation is widely used in cytometry to bring data closer to a normal distribution while handling zeros and negative values. It is recommended for use before downstream cytometry analysis.    

If you choose to apply this transformation, you must specify a numeric cofactor. Recommended values are:    
* 5 for mass cytometry  
* 15 for fluorescence/conventional flow cytometry  
* 6000 for spectral flow cytometry

## Select Random Subsample of Data  
Subsampling can be used to reduce the dataset size by selecting a subset of cells. This is particularly useful if your expression data contains hundreds of thousands of cells, as very large files can slow down the tool. 
 
If you choose to subsample the data, specify the number of cells (rows) to be included in the subset.    

## Set Seed  
A seed ensures that results are reproducible when the same dataset and parameters are inputted multiple times. This is especially relevant for subsampling, as the seed will ensure the same cells are selected each time, resulting in consistent outputs.    

If no seed is specified or if different seeds are used with each submission, slight variations in the results may occur due to the random nature of subsampling.    

## Specify Median Difference Equation Parameters  
A marker is classified as positive, negative, or null for each cluster based on the following criteria:  
* Positive: Value is above a specified threshold (default = 0.25)
* Negative: Value is below a specified threshold (default = -0.75)
* Null: Values between the positive and negative cutoffs

A marker is classified as positive across all clusters if:  
* All cluster medians exceed a certain threshold (default = 0.2)  
* The maximum median across all clusters exceeds another value (default = 1)  
* The overall standard deviation is below a set value (default = 0.7)

A marker is classified as null across all clusters if:  
* All cluster medians fall below a certain threshold (default = 0.7)  
* The minimum median across clusters is below another value (default = 0.2)  
* The overall standard deviation is below a third threshold (default = 0.5)

While default parameters are recommended, all cutoff values can be adjusted within the application. Changing parameters in Step 2 will result in live updates to the results, allowing users to explore different thresholds.   

# Input Marker Descriptors 

## Upload Marker Definitions    
The input file should contain two columns: ‘Cluster’ and ‘Markers’.    

* The ‘Cluster’ column should contain the cluster number.

* The ‘Markers’ column should list protein marker names, with qualifiers such as ‘positive’, ‘negative’, ‘low’, ‘high’, ‘+’, ‘++’, and ‘-’. 

Each marker and qualifier should be separated by a comma (`,`).  

An example marker definition file is available within the application (click ‘Download Example’ above the file upload box). This file can also be downloaded from GitHub [here](#).

## Type Marker Definitions    
Instead of uploading a file containing the marker descriptions, markers and their qualifiers can be directly typed into a box within the application. This can only be used when querying a single marker definition/cluster.    

The input should contain protein marker names, with qualifiers such as ‘positive’, ‘negative’, ‘low’, ‘high’, ‘+’, ‘++’, and ‘-’. Each marker and qualifier should be separated by a comma (`,`).  

## Select the Interpretation of ‘Low’  
Specify how you would like the ‘low’ modifier to be interpreted. This is used to determine how inputted markers will be matched to markers within the reference cell types. Low can be interpreted as either:     
* 'low'    
* 'low' and 'positive'     
* 'low' and 'negative'    

## Select the Interpretation of ‘High’  
Specify how you would like the ‘high’ modifier to be interpreted. This is used to determine how inputted markers will be matched to markers within the reference cell types. High can be interpreted as either:     
* 'high'    
* 'high' and 'positive'     

# Use Default References

## Specify Species  
Some proteins and cell type names are species-specific within ontologies. Therefore, when using 'Default References', specify the species of your sample(s).   

## Select Cell Type Ontology(s)  
When using Default References, specify the cell type ontology. The primary source should be the 'Cell Ontology', which contains hundreds of cell types with marker definitions. The 'Provisional Cell Ontology' can also be optionally included, containing cell types that are currently only provisionally defined but may still be useful.   
