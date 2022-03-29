Welcome to the wiki for the project in Genome Analysis at Uppsala university by Samuel Zargani.
In this wiki the project plan for the workflow of the project will be presented. For more information about the code used in this project head to the readme.md file.

# Project Plan
The purpose of the project plan is to guide planning and keep the data organized. The aim of the project is to re-analyze the data from "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" in a similar way as the authors did and re-evaluate their biological conclusions. Questions that is indented to be answered is whether the nucleotide biosynthesis and carbohydrate metabolism are critical metabolic pathways for the proliferation and survival of E. faecium in the (human) bloodstream. Most, if not all , of the analysis will be preformed on the high-performance computer UPPMAX. Thus no need for local storage is required. 


## Genomic Analysis and pipeline
The pipeline for the basic analysis is explained with Figure 1 seen below. The basic analysis entails the workflow for analysis with the data from Pac-bio. The steps that take longer time to preform is Canu, ~5h for the assembly and the HT-seq ~6h for the differential expression analysis between rich medium and heat-inactivated serum condition. After successful analysis there will be a second genomic analysis from the data provided from the illumina sequencing see Figure 2.

### Figure 1
![Genom_Analys_Proj_Image_Pipeline drawio (2)](https://user-images.githubusercontent.com/370074/160572359-c4577893-5e80-4cc4-bf7b-910011e64b6c.png)

Figure 1 shows the pipline for Pac-Bio, this is the basic pipline for grade 3. There is a blanc for "Reads preprocessing", the reason for this is that there is no Reads preprocessing for this data. 


### Figure 2
![Kopia av Genom_Analys_Proj_Image_Pipeline drawio (3)](https://user-images.githubusercontent.com/370074/160583053-11a9dc51-07fa-424c-9e3b-d7a2f183b8d6.png)

Figure 2 shows the pipline for Illumina

## Time frame

The deadline for the project is 18 of May. My personal goal would to have a functional and complete pipeline for Pac-bio by the 10th of May.  Table 1 down below shows a schedule for how the plan will take place though out the course.

### Table 1
![Screenshot 2022-03-29 at 10 40 18](https://user-images.githubusercontent.com/370074/160570592-4ce2b246-2849-4938-a552-465da4ba2a71.png)

Table 1 shows the checkpoint throughput the project.

## Checkpoints

In order to achieve better organised data, metadata will be sorted in a separate folder. Each file created in UPPMAX will start with an  descriptive title + time and date. And each file name will follow the following bulle point:

* Write one sample per row and one variable per column. For example, all information about the SRR00001 should be on the same row where columns are variables such as: SRA_identifier, tissue, stage, type_of_sequencing, etc.

* Do not merge cells!

* Avoid spaces! Use ‘-’ or ‘_’ instead.

* Be consistent

* Use informative names

* Save the data in plain text files as .tsv (tab-separated values) or .csv (comma-separated values)

### Overview of tools Bioinformation Technology
SMS: Manipulating sequences
https://www.bioinformatics.org/sms2/index.html

SPAdes: Assembly tools
https://galaxy.anunna.wur.nl/

Bowtie 2: Map reads
https://galaxy.anunna.wur.nl/

JBrowse: Genome browser - visualize read mapping information:
https://www.systemsbiology.nl/BIT/bit_ex2/

Ensembl: Annotation
http://www.ensembl.org/index.html

IGV: Genome browser
https://igv.org/app/(or download)

TopHat: Mapping reads
https://galaxy.anunna.wur.nl/

SMART: Find protein domains
http://smart.embl-heidelberg.de/

Uniprot: Protein information
http://www.uniprot.org/

GOrilla: Identifying and visualizing enriched GO terms
http://cbl-gorilla.cs.technion.ac.il/

Genbank: Annotated collection of all publicly available DNA sequences
https://www.ncbi.nlm.nih.gov/genbank/

Gene ontology: Information on the functions of genes
http://geneontology.org/

PDB: 3D shapes of protein
http://www.rcsb.org/

Interpro: Protein families, protein domains
https://www.ebi.ac.uk/interpro/

SignalP 5.0: Predicts presence of signal peptides and cleavage sites
http://www.cbs.dtu.dk/services/SignalP/

CLUSTALX/ClustalW: Phyologeny trees, MSA program
http://www.clustal.org/download/current/

FigTree: Graphical viewer of phylogeny trees

PyMOL: Aalyze, visualize and edit 3D structures

ModBase: Comparative protein structure models
https://modbase.compbio.ucsf.edu/modbase-cgi/index.cgi

ProSa: Ramachandran plots & energy plots
https://prosa.services.came.sbg.ac.at/prosa.php