When uploading expression data and using default references in the Input Expression Data tab, the tool takes the user through three parts and six substeps to ultimately match to descriptive cell type names. Those parts and substeps are outlined below.

# Part 1: Get marker definitions   
Part 1 uses a simple median difference equation to return categorical marker definitions (e.g. CD4+, CCR7+, CD45RA+, CD19-) to the user. 
Below, Equation 1 shows how the median differences are calculated. Equation 2 show how the resulting values are rescaled.   



$$Median difference (per marker per cluster)= median expression cluster of interest-median expression reference clusters$$
(Equation 1)    

\[Scale(per marker)=-1+((median difference-min(median difference))*(2)) \over max⁡((median difference)-min(median difference))\]
(Equation 2)
  
This part includes three substeps that give the user flexibility in specifying their markers and equation parameters, as well as showing the user various plots depicting the underlying expression data and results.    


## Step 1: Select markers used in analysis   
Prior to running any analysis, the markers encompassed in the input are displayed to the user. Here the user has the option to edit any marker names or delete markers from subsequent analysis. It is recommended that only markers used in clustering are used in the subsequent cell type matching process.    

To edit marker names, click on the marker in the ‘New marker names’ column. The marker name can now be changed. 

To delete marker names, click on the row with the marker you want to delete. Multiple rows can be clicked. Once the marker(s) that you wish to be deleted are highlighted, click on the ‘Delete marker(s)’ button at the bottom of the screen. Note that there is no ‘undo’ button. If you delete a marker by mistake, you must ‘reset’ the tool on the sidebar and start over.    

## Step 2: Change Median Difference Equation parameters    
This step shows the results of the Median Difference Equation. Each parameter can be easily changed through the sidebar, which will immediately update the results. After this step, the parameters cannot be changed, although individual overrides can still occur in Step 3.  

The median difference equation results in a data frame of X rows and Y columns, where X is equal to the inputted clusters and Y is equal to the used markers. The application shows these results graphically, by color coding positives (green), negatives (purple), and nulls (white). A heatmap of the continuous median difference equation results is also displayed, which shows the scaled median differences prior to categorical cutoffs being used.    
   
Additional plots depict the underlying expression data. A heatmap shows the median expression values and a density plot shows the distribution of values for each cluster, as well as for all clusters combined. Other figures show the maximum and minimum median expression across clusters for each marker. This is included because these values are used when designating markers as entirely positive or null across all clusters (see Median Difference Equation Parameters below). Likewise, the final figure shows standard deviation values for each marker, which is similarly used when designated markers as completely positive or null.    

The dimensions of the plots, as well as label text size, can be edited with slider bars at the bottom of the application. The heatmaps are also interactive. Hoovering the cursor over any section will reveal the row, column, and value of that rectangle. Additionally, the user can click and drag the cursor across regions to zoom in on that section. Buttons that allow the user to more generally zoom in and out, pan, and reset the plot can be found on the top right of the plot. Notably, the ‘camera’ button can be clicked to download the plot as a png file.     
It was not possible to make the density plot interactive, but the user can still right click on the figure to copy or save the plot for off-application usage.     

## Step 3: Override median difference equation results           
This step allows the user to override any specific outputs from the median different equation.         
Specifically, Step 3 shows most of the same plots that were outputted in the Step 2. However, while the first figure still shows the categorical results of the median difference equation, it is now depicted through an editable data frame. This data frame still color codes positives (green), negatives (purple), and nulls (white). For each marker and cluster combination, the designation can be changed by clicking the box and deleting the value, followed by adding either a positive (‘+’), negative (‘-‘), or null (‘ ’) designation.   
      
At the bottom of the page, a ‘download’ button can be pressed to download a ZIP folder containing multiple CSV files. These files show the marker difference equation results in different formats. The files also reflect what the current editable data frame depicts as the results, so any edits to that data frame will immediately change the CSV files.             

# Part 2: Get standardized marker names               
This part attempts to standardize the user’s inputted marker syntax and find the synonymous ontology terms. Specifically, the goal is to match the inputted marker to a Protein Ontology term, although in some cases Gene Ontology terms are used for specific protein complexes.              
 
Besides the ontologies themselves, several additional resources are used to help resolve protein marker names that cannot be directly matched within ontologies. The two substeps also give the user an additional chance to edit marker names, as well as pick the final matched ontology terms that will be used for cell type matching.           

## Step 4: Match markers to PRO/GO terms              
During this step, all inputted markers go through a multistep workflow to find a matching ontology term. However, sometimes an inputted marker name will not match to an ontology term automatically. Step 4 returns those unmatched markers to the user, giving the user a chance to edit the marker names.               

The resulting data frame shows the user their original inputted marker name and any naming suggestions that the tool found. The last column of the data frame ‘Type new marker name’ is editable, giving the user the opportunity to type in a new name. These new marker names will then be inputted through the multistep reference workflow a second time to see if the edits were suitable enough to allow that marker to be matched to an ontology term.             

## Step 5: Confirm matched marker terms               
This step shows the results of the marker standardization process. The outputted data frame shows the original inputted marker name, the revised name (if applicable), and the matched Protein Ontology or Gene Ontology term. The PRO and GO terms are clickable and will take the user directly to the ontology page for that specific term. The final column, ‘Reference’, indicates to the user if that term in included within the Cell Ontology. Any markers that are not within the reference are automatically excluded from any subsequent steps.   
           
Note that some inputted markers may match to multiple ontology terms. This can occur if the inputted name is listed as a synonym for multiple different proteins. This may occur when unspecific naming conventions are used. Additionally, an inputted marker may match to both a species specific and species non-specific identifier. Any ontology term begins with a ‘P’ (PR_P…) is species specific. Oftentimes specific-specific terms are not included within the Cell Ontology, but when they are it is suggested that they remain included.      
         
At this point any markers can be excluded from subsequent steps. Simply click on the marker, which will highlight the entire row in blue. Multiple markers can be clicked at once prior to clicking the ‘delete marker entry’ button at the bottom of the screen. Deleting markers cannot be undone.    
The ‘download’ button at the bottom of the screen can be used to download a CSV file containing the inputted markers and matched standardized terms.     

# Part 3: Get cell type names          
This part matches the marker definitions returned in Part 1 and the standardized marker terms returned in Part 2 with descriptive cell type names from the Cell Ontology.            

Any time at least one marker from the inputted marker definition matches to a marker used to define a cell type in the Cell Ontology, a score is calculated. That score is a modification of the Jaccard similarity score and is shown in Equation 3.             

$$Cell type matching score=(Intersection of Set 1 and Set 2 (only positives)) \over (Union of Set 1 and Set 2 (only positives) )-contradictions of Set 1 and Set 2 (positives and negatives)  ×0.25$$            

Where Set 1 = Markers in the input definition and Set 2 = Markers in the reference definition         
(Equation 3)              

This part includes only one substep that returns a data table showing all the matched cell type names.           

## Step 6: Match marker patterns to cell types        
This step shows the results of the cell type matching process. The outputted data frame shows the inputted cluster, the matched CL cell type name, the CL identification term, and the CL cell type description. Additionally, the data frame also includes columns that show the protein markers that were in the inputted cluster, the markers in the CL cell type, and the markers that were matched between the inputted cluster and CL cell type. The ‘Contradictions’ column shows any markers that were directly contradicted between the input and CL cell type (i.e. if the input was CD4+ and the CL cell type was CD4-, CD4 contradicted). The ‘Wikidata’ column shows the Wikidata identification term that corresponds to the matched cell type. Both the Wikidata and CL identification terms are also links that bring the user to the web page when clicked.         
  
The final three columns show statistical values that can be used to better quantify the strength of the match. One column shows the percentage of matched markers over the markers in the CL cell type, while another column shows the percentage of matched markers over the markers in the input. The final ‘Score’ column shows the similarity score explained above in Equation 3.         
   
The ‘download’ button at the bottom of the screen can be used to download a CSV file containing all of the above columns. The downloadable CSV contains additional columns that indicate the number of markers in the input, CL cell term, matches, and contradictions.         

When uploading expression data and using default references in the Input Expression Data tab, the tool takes the user through three parts and six substeps to ultimately match to descriptive cell type names. Those parts and substeps are outlined below.           
