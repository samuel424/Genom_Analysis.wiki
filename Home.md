Welcome to the wiki for the project in Genome Analysis at Uppsala university by Samuel Zargani.
In this wiki the project plan for the workflow of the project will be presented. For more information about the code used in this project head to the readme.md file.

# Project Plan
The purpose of the project plan is to guide planning and keep the data organized. The aim of the project is to re-analyze the data from "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" in a similar way as the authors did and re-evaluate their biological conclusions. Questions that is indented to be answered is whether the nucleotide biosynthesis and carbohydrate metabolism are critical metabolic pathways for the proliferation and survival of E. faecium in the (human) bloodstream. Most, if not all , of the analysis will be preformed on the high-performance computer UPPMAX. Thus no need for local storage is required. 


## Genomic Analysis and pipeline
The pipeline for the basic analysis is explained with Figure 1 seen below. The basic analysis entails the workflow for analysis with the data from Pac-bio. The steps that take longer time to preform is Canu, ~5h for the assembly and the HT-seq ~6h for the differential expression analysis between rich medium and heat-inactivated serum condition. After successful analysis there will be a second genomic analysis from the data provided from the illumina sequencing see Figure 2.

### Figure 1
![Genom_Analys_Proj_Image_Pipeline drawio](https://user-images.githubusercontent.com/370074/160416390-76ee7223-32ec-407e-9bbe-a09316655030.png)

### Figure 2
![Kopia av Genom_Analys_Proj_Image_Pipeline drawio](https://user-images.githubusercontent.com/370074/160461395-597b7962-44e2-4d61-9f4d-acba5cb864d1.png)

### Time frame

The deadline for the project is 18 of May. My personal goal would to be done with the basic pipeline by the end of this week-
All the softwares should be preformed and completed by the beginning of May at the latest. 

In order to better organize data, metadata will be sorted in separate folder- each file will start with descriptive title with a date. And each file name will follow the following bulle point:

* Write one sample per row and one variable per column. For example, all information about the SRR00001 should be on the same row where columns are variables such as: SRA_identifier, tissue, stage, type_of_sequencing, etc.

* Do not merge cells!

* Avoid spaces! Use ‘-’ or ‘_’ instead.

* Be consistent

* Use informative names

* Save the data in plain text files as .tsv (tab-separated values) or .csv (comma-separated values)


