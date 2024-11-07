# Input Expression Data   
An example dataset, Kimmey_5hr_stim.csv, is included on this github page and can be downloaded to demonstrate the tool. This data was originally published by [Kimmey et al. in 2019](https://doi.org/10.1038/s41467-019-09128-7)<sup>1</sup>. It is human PBMC mass cytometry data from a single donor. The sample underwent a 5-hour phorbol 12-myristate 13-acetate (PMA) ionomycin stimulation prior to being inputted into the cytometer.   

This data set was taken from FlowRepository [(FlowRepository ID: FR-FCM-ZYR5)](http://flowrepository.org/id/FR-FCM-ZYR5) and modified to include all cell types and cells in a single CSV file<sup>2</sup>. The expression values also underwent an arcsinh transformation with a cofactor of 5. Markers that were not used in any marker definitions (as originally published by the authors) were removed.   

# Input Marker Descriptors  
An example dataset, Dusoswa_OMIP_54_markers.csv, is included on this github page and can be downloaded to demonstrate the tool. This data was originally published by [Dusoswa et al. in 2019](https://doi.org/10.1002/cyto.a.23725)<sup>3</sup>. Marker definitions are extracted from the published Optimized Multicolor Immunofluorescence Panel (OMIP), which was designed for studies using mice brain, spleen, and bone marrow samples on the mass cytometer. 

The marker definitions for this OMIP are extracted from the manual gating scheme (Figure 1 in the manuscript) and the corresponding textual definitions. Activation states are not included in this example dataset.  

# Upload Reference  
An example dataset, Lee_AML_cell_types_markers.csv, is included on this github page and can be downloaded to demonstrate the tool. This cell type-marker table was originally published by [Lee et al. in 2017](https://doi.org/10.1093/bioinformatics/btx054) to test the Automated Cell-type Discovery and Classification (ACDC) algorithm<sup>4</sup>. That table was generated based on a gating hierarchy on Cytobank<sup>5</sup>. The original data was published by [Levine et al. in 2015](https://doi.org/10.1016/j.cell.2015.05.047) and was collected from healthy human bone marrow<sup>6</sup>. 

The format of the original cell type-marker table (Supplementary Table 2 in the manuscript) was modified to the required format for the cell type naming tool.   

More information about the required file formats can be found in the Side-Panel Uploads and Parameters section.   

# Works Cited
(1)	Kimmey, S. C.; Borges, L.; Baskar, R.; Bendall, S. C. Parallel Analysis of Tri-Molecular Biosynthesis with Cell Identity and Function in Single Cells. Nat. Commun. 2019, 10 (1), 1185.    
(2)	Spidlen, J.; Breuer, K.; Rosenberg, C.; Kotecha, N.; Brinkman, R. R. FlowRepository: A Resource of Annotated Flow Cytometry Datasets Associated with Peer-Reviewed Publications. Cytometry A 2012, 81A (9).  
(3)	Dusoswa, S. A.; Verhoeff, J.; Garcia‐Vallejo, J. J. OMIP‐054: Broad Immune Phenotyping of Innate and Adaptive Leukocytes in the Brain, Spleen, and Bone Marrow of an Orthotopic Murine Glioblastoma Model by Mass Cytometry. Cytometry A 2019, 95 (4), 422–426.   
(4)	Lee, H.-C.; Kosoy, R.; Becker, C. E.; Dudley, J. T.; Kidd, B. A. Automated Cell Type Discovery and Classification through Knowledge Transfer. Bioinformatics 2017, 33 (11), 1689–1695. 
(5)	Kotecha, N.; Krutzik, P. O.; Irish, J. M. Web‐Based Analysis and Publication of Flow Cytometry Experiments. Curr. Protoc. Cytom. 2010, 53 (1).   
(6)	Levine, J. H.; Simonds, E. F.; Bendall, S. C.; Davis, K. L.; Amir, E. D.; Tadmor, M. D.; Litvin, O.; Fienberg, H. G.; Jager, A.; Zunder, E. R.; Finck, R.; Gedman, A. L.; Radtke, I.; Downing, J. R.; Pe’er, D.; Nolan, G. P. Data-Driven Phenotypic Dissection of AML Reveals Progenitor-like Cells That Correlate with Prognosis. Cell 2015, 162 (1), 184–197. 

