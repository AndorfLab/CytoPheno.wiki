# Overview
When uploading expression data and using uploaded references in the **Input Expression Data** tab, the tool guides users through two main parts and four substeps to match their data to descriptive cell type names. The process is outlined below.

**Note**: Using uploaded references only impacts certain aspects of Part 2. Part 1 and its associated substeps (Step 1, Step 2, and Step 3) remain unchanged regardless of the reference type used.

# Part 1: Get marker definitions   
Part 1 uses a median difference equation to generate categorical marker definitions (e.g., CD4+, CCR7+, CD45RA+, CD19-) for the user. The median difference is calculated using Equation 1. The resulting values are rescaled according to Equation 2.

*Equation 1:*    
```math
\text{Median Difference (per marker per cluster)} = \text{Median Expression Cluster of Interest} − \text{Median Expression Reference Clusters} 
```

*Equation 2:*  
```math  
\text{Scale (per marker)} = \frac{−1 + (\text{Median Difference} − min(\text{Median Difference })) × \text{ 2}} {max(\text{Median Difference}) − min(\text{Median Difference})}    
```

This part includes three substeps that provide flexibility in selecting markers, adjusting equation parameters, and visualizing underlying expression data and results.

## Step 1: Select markers used in analysis   
Before running any analysis, all markers present in the input data are displayed. The user has the option to edit marker names or remove markers from further analysis. It’s recommended that only the markers used in clustering be included for cell type matching.   

* Edit Marker Names: Click on the marker in the 'New Marker Names' column to change the name.   

* Delete Markers: Select the row containing the marker(s) to delete. Multiple rows can be selected at once. Once the desired markers are highlighted, click 'Delete Marker(s)' at the bottom. Note: Deleting markers is irreversible unless you reset the tool via the sidebar.

## Step 2: Adjust Median Difference Equation Parameters
This step shows the results of the Median Difference Equation. Users can modify equation parameters via the sidebar, with changes reflected immediately in the results. After this step, parameters cannot be further adjusted, but individual overrides can still be made in Step 3.

The median difference results are displayed as a data frame, where the rows correspond to the input clusters and the columns represent the markers. The values are color-coded: positives (green), negatives (purple), and nulls (white). A heatmap displays the continuous results, showing scaled median differences before categorical cutoffs are applied.

Additional plots depict the underlying expression data. A heatmap shows the median expression values and a density plot shows the distribution of values for each cluster, as well as for all clusters combined. Other figures show the maximum and minimum median expression across clusters for each marker. This is included because these values are used when designating markers as entirely positive or null across all clusters. Likewise, the final figure shows standard deviation values for each marker, which is similarly used when designated markers as completely positive or null.    

The dimensions and label sizes of the plots can be adjusted via slider bars at the bottom. Heatmaps are interactive — hovering over any section reveals the row, column, and value, and users can zoom in on specific areas. These plots can also be downloaded as PNG files using the camera icon. Density plots are not interactive, but users can right-click to copy or save them.

## Step 3: Override median difference equation results  
In this step, users can override the results from the median difference equation. The categorical results from Step 2 are shown in an editable data frame. Users can modify the designations for each marker-cluster combination by clicking the box and choosing either positive ('+'), negative ('-'), or null (' ').   

A 'Download' button at the bottom of the page allows users to export the results as a ZIP file containing multiple CSVs. These files reflect the current editable data frame, so any changes will be immediately reflected in the CSV exports.    

# Part 2: Get cell type names    
This part matches the marker definitions returned in Part 1 with descriptive cell type names from the uploaded reference file.   

A score is calculated whenever at least one marker from the input matches to a marker used to define a cell type in the reference. The score is derived from a modified Jaccard similarity index, as shown in Equation 3.    
 
*Equation 3:*        
```math      
\text{Cell type matching score} = \frac{\text{Intersection of Set 1 and Set 2 (only positives)}} {\text{Union of Set 1 and Set 2 (only positives)}} - \text{Contradictions of Set 1 and Set 2 (positives and negatives) } × \text{ 0.25}                     
```       
    
*Where Set 1 = Markers in the input definition and Set 2 = Markers in the reference definition*     
       
This part includes only one substep that returns a data table showing all the matched cell type names.        

## Step 4: Match marker patterns to cell types

This step displays the results of the cell type matching process. The output data frame includes:

 the input cluster and the corresponding matched cell type name. Additionally, the data frame provides the following columns:

Markers in the input cluster
Markers in the reference cell type
Matched markers that appear in both the input cluster and the reference cell type
The Contradictions column highlights any markers that are directly contradicted between the input and reference cell type (e.g., if the input is CD4+ and the reference cell type is CD4-, CD4 would be marked as a contradiction).

The final three columns provide statistical values to quantify the strength of the match:

Percentage of matched markers relative to the markers in the reference cell type
Percentage of matched markers relative to the markers in the input cluster
The Similarity Score, calculated as described in Equation 3
At the bottom of the page, the Download button allows you to export a CSV file containing all of the above data. The downloaded CSV also includes additional columns that show the total number of markers in the input, the reference cell type, the matches, and any contradictions.



## Step 6: Match marker patterns to cell types     
This step displays the results of the cell type matching process. The data frame shows:

* Input clusters
* Matched CL cell type names
* CL identification terms
* Descriptions of the matched cell types
* The markers present in the input clusters   
* The markers present in the matched CL cell types   
* Contradictions, where markers in the input differ from those in the CL cell type
* Wikidata identification terms

Both CL and Wikidata terms are clickable and lead to their respective web pages.   

Three additional columns provide statistical metrics for evaluating the match:

* Percentage of matched markers over the total markers in the CL cell type  
* Percentage of matched markers over the total markers in the input   
* The matching score derived from Equation 3   

The 'Download' button at the bottom allows users to export a CSV file containing all relevant data, including additional columns detailing the number of markers in the input, CL cell types, matches, and contradictions.
