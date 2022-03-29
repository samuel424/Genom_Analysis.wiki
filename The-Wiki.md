Welcome to the wiki for the project in Genome Analysis at Uppsala university by Samuel Zargani.
In this wiki the project plan for the workflow of the project will be presented. For more information about the code used in this project head to the readme.md file.

# Project Plan
The purpose of the project plan is to guide planning and keep the data organized. The aim of the project is to re-analyze the data from "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" in a similar way as the authors did and re-evaluate their biological conclusions. Questions that is indented to be answered is whether the nucleotide biosynthesis and carbohydrate metabolism are critical metabolic pathways for the proliferation and survival of E. faecium in the (human) bloodstream. Most, if not all , of the analysis will be preformed on the high-performance computer UPPMAX. Thus no need for local storage is required. 


## Genomic Analysis and pipeline
The pipeline for the basic analysis is explained with Figure 1 seen below. The basic analysis entails the workflow for analysis with the data from Pac-bio. The steps that take longer time to preform is Canu, ~5h for the assembly and the HT-seq ~6h for the differential expression analysis between rich medium and heat-inactivated serum condition. After successful analysis there will be a second genomic analysis from the data provided from the illumina sequencing see Figure 2.

### Figure 1
![Kopia av Genom_Analys_Proj_Image_Pipeline drawio (1)](https://user-images.githubusercontent.com/370074/160567402-36f40e64-bd0e-49b6-b260-30cbc9539656.png)


### Figure 2
![Kopia av Genom_Analys_Proj_Image_Pipeline drawio](https://user-images.githubusercontent.com/370074/160567392-70e1e351-0a19-4f8e-84ff-0abb62184b04.png)


## Time frame

The deadline for the project is 18 of May. My personal goal would to have a functional and complete pipeline for Pac-bio by the 10th of May.  Table 1 down below shows a schedule for how the plan will take place though out the course.

### Table 1
![Screenshot 2022-03-29 at 10 40 18](https://user-images.githubusercontent.com/370074/160570592-4ce2b246-2849-4938-a552-465da4ba2a71.png)

## Checkpoints

In order to achieve better organised data, metadata will be sorted in a separate folder. Each file created in UPPMAX will start with an  descriptive title + time and date. And each file name will follow the following bulle point:

* Write one sample per row and one variable per column. For example, all information about the SRR00001 should be on the same row where columns are variables such as: SRA_identifier, tissue, stage, type_of_sequencing, etc.

* Do not merge cells!

* Avoid spaces! Use ‘-’ or ‘_’ instead.

* Be consistent

* Use informative names

* Save the data in plain text files as .tsv (tab-separated values) or .csv (comma-separated values)

### Biological resources


