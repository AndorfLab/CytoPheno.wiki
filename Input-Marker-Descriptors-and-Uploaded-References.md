# Overview

When uploading or typing marker descriptions and using an uploaded reference in the **Input Marker Descriptors** tab, the tool guides users through only one part and one substep to match their data to descriptive cell type names. The process is outlined below.

Note: This part is a replicated subset of Part 2 outlined in the [[Input expression data and Uploaded References|Input expression data and Uploaded References]] section. 

# Part 1: Get cell type names    
This part matches the inputted marker definitions with descriptive cell type names from the uploaded reference file.   

A score is calculated whenever at least one marker from the input matches to a marker used to define a cell type in the reference. The score is derived from a modified Jaccard similarity index, as shown in Equation 1.    
 
*Equation 1:*        
```math      
\text{Cell type matching score} = \frac{\text{Intersection of Set 1 and Set 2 (only positives)}} {\text{Union of Set 1 and Set 2 (only positives)}} - \text{Contradictions of Set 1 and Set 2 (positives and negatives) } × \text{ 0.25}                     
```       
    
*Where Set 1 = Markers in the input definition and Set 2 = Markers in the reference definition*     
       
This part includes only one substep that returns a data table showing all the matched cell type names.        

## Step 1: Match marker patterns to cell types
This step displays the results of the cell type matching process. The data frame shows:  

* Input clusters  
* Matched reference cell type names   
* The markers present in the input clusters     
* The markers present in the matched reference cell types      
* Contradictions, which encompass markers in the input that directly contradict those in the reference cell type   

Three additional columns provide statistical metrics for evaluating the match:   

* Percentages of matched markers over the total markers in the reference cell type  
* Percentages of matched markers over the total markers in the input   
* The matching scores derived from Equation 3  

The 'Download' button at the bottom allows users to export a CSV file containing all relevant data, including additional columns detailing the number of markers in the input, reference cell types, matches, and contradictions.   
