# Overview

When uploading or typing marker descriptions and using default references in the **Input Marker Descriptors** tab, the tool guides users through two parts and three substeps to match their data to descriptive cell type names. The process is outlined below.

Note: These parts and substeps are a replicated subset of those outlined in the [[Input expression data and Default References|Input expression data and Default References]] section. Specifically, Parts 2 and 3, as well as substeps four through six, from that section are encompassed here.


# Part 1: Get standardized marker names      

Part 1 focuses on standardizing the user’s marker names and mapping them to Protein Ontology (PRO) terms or, in some cases, Gene Ontology (GO) terms for protein complexes.    

In addition to the ontologies themselves, the tool uses supplementary resources to resolve ambiguous or unrecognized markers. Two substeps allow users to edit marker names and confirm the matched ontology terms that will be used for cell type matching.   

## Step 1: Match markers to PRO/GO terms   
In this step, the inputted markers are processed through a multistep workflow to find matching ontology terms. If a marker cannot be automatically matched, the tool will return it to the user for manual name edits.    

A data frame is displayed, showing the original marker names and any suggested names. The last column, 'Type New Marker Name', is editable, allowing users to propose new names. These new names will be reprocessed to check for matches within the multistep workflow.    
           
## Step 2: Confirm matched marker terms          
This step displays the results of the marker standardization process. The data frame shows:   
* Original marker names   
* Revised marker names (if applicable)   
* Matched PRO or GO terms, which are clickable for direct access to the ontology page     
* Reference, which indicates whether the term is included in the Cell Ontology       

If markers match to multiple ontology terms, the tool will list all possible matches. This can occur if an inputted name is unspecific and listed as a synonym for multiple different proteins. Additionally, an inputted marker may match to both a species specific and species non-specific identifier. Any ontology term that begins with a ‘P’ (PR_P…) is species specific. Oftentimes specific-specific terms are not included within the Cell Ontology, but when they are it is suggested that they remain included.    

Markers not found in the Cell Ontology are excluded from subsequent steps. Additionally, any markers can be manually removed by selecting the row(s) and clicking 'Delete Marker Entry'. Deleting markers is irreversible.   

Users can download the matched terms in CSV format using the 'Download' button.   

# Part 2: Get cell type names     

Part 2 involves matching inputted marker definitions and the standardized marker terms from Part 1 with descriptive cell type names from the Cell Ontology.     

A score is calculated whenever at least one marker from the input matches to a marker used to define a cell type in the Cell Ontology. The score is derived from a modified Jaccard similarity index, as shown in Equation 1.     
 
*Equation 1:*        
```math      
\text{Cell type matching score} = \frac{\text{Intersection of Set 1 and Set 2 (only positives)}} {\text{Union of Set 1 and Set 2 (only positives)}} - \text{Contradictions of Set 1 and Set 2 (positives and negatives) } × \text{ 0.25}                     
```     

*Where Set 1 = Markers in the input definition and Set 2 = Markers in the reference definition*    
       

This part includes only one substep that returns a data table showing all the matched cell type names.           

## Step 3: Match marker patterns to cell types     
This step displays the results of the cell type matching process. The data frame shows:    

* Input clusters   
* Matched CL cell type names   
* CL identification terms   
* Descriptions of the matched cell types   
* The markers present in the input clusters     
* The markers present in the matched CL cell types    
* Contradictions, which encompass markers in the input that directly contradict those in the reference cell type      
* Wikidata identification terms     
   
Both CL and Wikidata terms are clickable and lead to their respective web pages.      
   
Three additional columns provide statistical metrics for evaluating the match:   

* Percentages of matched markers over the total markers in the CL cell type   
* Percentages of matched markers over the total markers in the input    
* The matching scores derived from Equation 1     

The 'Download' button at the bottom allows users to export a CSV file containing all relevant data, including additional columns detailing the number of markers in the input, CL cell types, matches, and contradictions.    

