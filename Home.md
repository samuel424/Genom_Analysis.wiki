Welcome to the wiki for the project in Genome Analysis at Uppsala university by Samuel Zargani.
In this wiki the project plan for the workflow of the project will be presented. For more information about the code used in this project head to the readme.md file.

# Project Plan
The purpose of the project plan is to guide planning and keep the data organized. The aim of the project is to re-analyze the data from "RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum" in a similar way as the authors did and re-evaluate their biological conclusions. Questions that is indented to be answered is whether the nucleotide biosynthesis and carbohydrate metabolism are critical metabolic pathways for the proliferation and survival of E. faecium in the (human) bloodstream. Most, if not all , of the analysis will be preformed on the high-performance computer UPPMAX. Thus no need for local storage is required. 


## Genomic Analysis And Pipeline
The pipeline for the basic analysis is explained with Figure 1 seen below. The basic analysis entails the workflow for analysis with the data from Pac-bio. The steps that take longer time to preform is Canu, ~5h for the assembly and the HT-seq ~6h for the differential expression analysis between rich medium and heat-inactivated serum condition. After successful analysis there will be a second genomic analysis from the data provided from the illumina sequencing see Figure 2.

### Figure 1
![Genom_Analys_Proj_Image_Pipeline drawio (3)](https://user-images.githubusercontent.com/370074/162426575-9a44a813-04b9-4256-b0f0-5dd108b6f530.png)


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


# Genom_Analysis

### Clone Github
Inorder to clone github use  git clone https://github.com/samuel424/Genom_Analysis.git

This is example for git add,commit and push for test1_30_03_2022 in the map Script
```
git add test1_30-03-2022

git commit -m "added testfile"

git push
```
If the user wants to pull data from Github use the code ```git pull```

## Assemmbly Pac-BIO
```
#!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core
#SBTACH -n 2
#SBATCH -t 07:00:00
#SBATCH -J Genome_Assembly_PacBIO_2022-03-30-16:38
#SBATCH -o Genome_Assembly_PacBIO-2022-03-30.log 
#SBATCH -e Genome_Assembly_PacBIO-2022-03-30.err 

#load modules
module load bioinfo-tools samtools/0.1.19 bwa
module load canu/2.0

#Command

canu \
 -p Genome_assembly_Pacbio-30-03-16.38 -d /home/samuel50/Genom_Analysis/Genomic_Data  \
 genomeSize=2.4m \
 -pacbio /home/samuel50/Genom_Analysis/Genomic_Data/PACBIO_data/data/*
```

Output for mummer is <prefix>.contigs.fasta (The genome)
  
## FASTA QC
```
module load bioinfo-tools samtools/0.1.19 bwa
module load FastQC

# Quality Before
fastqc /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/* -o /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/FASTAQC/Quality_before

# Quality After
fastqc /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/Trimmomatic/* -o /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/FASTAQC/Quality_after

```
## Trimmomatic
```
#!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core
#SBTACH -n 2
#SBATCH -t 02:00:00
#SBATCH -J Genome_Trimmo-2022-03-30-15:15
#SBATCH -o Genome_Trimmo-2022-03-30.log
#SBATCH -e Genome_Trimmo-2022-03-30.err

#load modules
module load bioinfo-tools samtools/0.1.19 bwa
module load trimmomatic

#Command
 
trimmomatic PE -phred33 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
/proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz paired.fq.gz_p1 fq.gz_s1 fq.gz_p2 
fq.gz_s2 ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 MINLEN:36

```
## BLAST

### Command for blasting sequence with latest (2.9.0+) nucleotide database.
 ```
 #!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core -n 2
#SBATCH -t 08:00:00
#SBATCH -J BLAST-04-09


#load modules
module load bioinfo-tools samtools/0.1.19 bwa
module load blast/2.9.0+

#Command
blastn -db nt -query Genome_assembly_Pacbio-30-03-16.38.contigs.fasta -out out_BLAST.txt
 ```

From the output we can see that "Enterococcus faecium strain E745, complete genome" has the best alignment to our sequence from the PAC-BIO output. Thus this is Enterococcus faecium strain E745, GenBank: CP014529.1 is your reference moving forward with analysis.
 
 
 
## Mummer and Mummerplot
Before running mummerplot the user needs to align a reference with the contigs from the Genome assembly (canu) with mummer.


```
module load bioinfo-tools samtools/0.1.19 bwa
module load MUMmer
mummer -mum -b -c /domus/h1/samuel50/Genom_Analysis/Genomic_Data/Reference/sequence.fasta /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta -save mum.txt > ref_qry.mums
 
 mummerplot --postscript --prefix=ref_qry ref_qry.mums

gnuplot ref_qry.gp

```
Then view or print the postscript plot ref_qry.ps in whatever manner you wish.

 ![ref_qry](https://user-images.githubusercontent.com/370074/163407531-283b7eec-4d74-467f-884a-f4eeba89a62d.png)

 
## ACT

![act](https://user-images.githubusercontent.com/370074/167854697-50ec159c-91fa-4611-9cc9-b9fd604b9423.png)

 
 
## Prokka
 
 ```
 #!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core -n 2
#SBATCH -t 08:00:00
#SBATCH -J Prokka-2
#SBACTH --reservation=uppmax2022-2-5_8

#load modules
module load bioinfo-tools samtools/0.1.19 bwa prokka

prokka \
--outdir /home/samuel50/Genom_Analysis/Prokka/result \
--addgenes --cpus 2 --kingdom Bacteria --species Enterococcus_faecium --strain E745 --prefix mygenome \
/domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta

```
 
## BAM
 ```
 
#!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core -n 2
#SBATCH -t 08:00:00
#SBATCH -J BWA


#load modules
module load bioinfo-tools samtools/0.1.19 bwa


#Command BH and Serum

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797972-file.$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797973-file.$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797974-file.$



bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797969$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797970$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797971$



   
hexdump -C BH-ERR1797972-file.bam 
 
 ```
 
 
 ## HTseq
 
 ```
#!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core -n 2
#SBATCH -t 06:00:00
#SBATCH -J HT-seq_Serum


#load modules
module load bioinfo-tools samtools/0.1.19 bwa htseq

#location to BAM files 
cd /home/samuel50/Genom_Analysis/BWA

htseq-count -f bam -r pos -i ID -s no -t CDS Serum-ERR1797969-file.bam Serum-ERR1797970-file.bam Serum-ERR1797971-file.bam /home/samuel50/Genom_Analysis/Prokka/result/mygenome.gff> counts-Serum.txt
 
 
 htseq-count -f bam -r pos -i ID -s no -t CDS BH-ERR1797972-file.bam BH-ERR1797973-file.bam BH-ERR1797974-file.bam /home/samuel50/Genom_Analysis/Prokka/result/mygenome.gff> counts-BH.txt
 
 ```
 
## Cut my files
 
 ```
 #filed 1 and 4 for example
 cut -d$'\t' -f 1,4 counts-Serum.txt >counts-Serum-3.txt
 
 ```
 
## DEseq
```
library("DESeq2")
directory <- "/home/samuel50/Genom_Analysis/htseq"

sampleFiles <- c('counts-BH-1.txt','counts-BH-2.txt','counts-BH-3.txt','counts-Serum-1.txt','counts-Serum-2.txt','counts-Serum-3.txt')
sampleCondition <- c('BH','BH','BH','Serum','Serum','Serum')
sampleTable <- data.frame(sampleName = sampleFiles,
                          fileName = sampleFiles,
                          condition = sampleCondition)

sampleTable$condition <- factor(sampleTable$condition)

ddsHTSeq <- DESeqDataSetFromHTSeqCount(sampleTable = sampleTable,
                                       directory = directory,
                                       design= ~ condition)
ddsHTSeq

dds <- DESeq(ddsHTSeq)

res <- results(dds)

summary(res)

plotMA(res)

library(ReportingTools)
report <- HTMLReport(shortName = 'Differential expression analysis BH vs Serum', title = 'Differential expression analysis BH vs Serum', reportDirectory = '.')
publish(dds, report, pvalueCutoff=0.05, make.plots = TRUE, factor = sampleTable$condition, reportDir = ".")
finish(report) 
```
![Untitled](https://user-images.githubusercontent.com/370074/167854184-90cb323f-bbe9-44b7-91e3-0f70a69a37af.png)

# Overview of tools Bioinformation Technology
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


