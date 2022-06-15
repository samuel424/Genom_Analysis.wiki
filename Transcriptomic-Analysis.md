All sbatch jobs can also be found in the map called Scripts

# Pre-processing

Because the raw RNA data was obtained from paired-end Illumina sequencing they have to be trimmed so the adapters that were used (that are not actually a part of the genome) can be removed. This was done with Trimmomatic. This is preformed mostlt inorder to gt a underastind o Trimmomatic, not to actyally use the files for the analysis. 

## Method
The code below shows the options that were used to preprocess the RNA data.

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

## Results and Discussion

The output was 4 different files per sample:

1 trimmed paired forward read

1 trimmed unpaired forward read

1 trimmed paired reverse read

1 trimmed unpaired reverse read

The quality for the trimming was determined in the quality check - with FASTA QC

# Quality control

The qualities of the RNA reads were assessed before and after trimming. This was done with FASTA QC both of the times. 

## Method
The script  below assets the quality before and after the trimming 

```
module load bioinfo-tools samtools/0.1.19 bwa
module load FastQC

# Quality Before
fastqc /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/* -o /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/FASTAQC/Quality_before

# Quality After
fastqc /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/Trimmomatic/* -o /home/samuel50/Genom_Analysis/Genomic_Data/Illumina/FASTAQC/Quality_after

```

## Results and discussion
The result for the quality before was one html file that shows the quality of the RNA before trimming. it shows overall a good quality. The results after trimming is four different html files, each for the different input files. In the example below we show the quality for the 1 trimmed paired forward read- it looks a bit better. However some out outs, such as 1 trimmed paired reverse read showed a decrease in the quality

Before trimming:
![Skärmbild 2022-05-16 102806](https://user-images.githubusercontent.com/370074/168551450-12c2d43d-5676-41e8-abdd-388833c91df3.png)

After trimming:
![Skärmbild 2022-05-16 102955](https://user-images.githubusercontent.com/370074/168551565-4525b809-e826-4c42-a81d-5b8ab2127092.png)

# Mapping
The mapping was done with BWA (Burrows-Wheeler Alignment Tool). BWA maps low-divergent sequences against a reference.

## Method
The method and options for the command is shown below. The mapping was done for both conditions (BH and Serum), and the fasta reference from the genome assembly. The trimmed reads were provided by the teacher in the project map- thus we did not use the trimmed reads from our trimmomatic output. 

 ```
#!/bin/bash
#SBATCH -A uppmax2022-2-5
#SBATCH -M snowy
#SBATCH -p core -n 2
#SBATCH -t 08:00:00
#SBATCH -J BWA


#load modules
module load bioinfo-tools samtools/0.1.19 bwa


#Command BH

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797972_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797972-file.$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797973_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797973-file.$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/trim_paired_ERR1797974_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/BH-ERR1797974-file.$

#Command Serum

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797969_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797969$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797970_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797970$

bwa mem /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_1.fastq.gz\
 /proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/trim_paired_ERR1797971_pass_2.fastq.gz | samtools view -bS - > /domus/h1/samuel50/Genom_Analysis/BWA/Serum-ERR1797971$ 
 
 ```

## Results and discussions

The results were bam files that were then going to be used for  read counting and differential expression analysis. The bam files were previewed with the following command 

```
hexdump -C BH-ERR1797972-file.bam 

``` 

# Differential expression analysis

The differential expression analysis was done with two softwares: Htseq and Deseq2. Htseq is a python package that was used for counting reads and Deseq2 is a package that is included in the R library and was used to analyze the results from Htseq and visualize the output in an MA-plot.

# Method

Htseq was run on the command line using this script. The input files were the sorted bam files obtained from the previous step (Mapping) as well as the gff file obtained from the annotation of the genomic analysis. Below , in the code, several options for the counting were used.

The options used specified:
f - the format of the input data, in this case, bam.
r - how the paired-end data is sorted, in this case by position.
t - the feature time, which was CDS in this case.
i - the feature ID that will be used to identify the counts in the output table.
s - if the data is strand-specific or not, in this case, it was reversed.

 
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
 
The fil created for Bh and Serum needed to then be cut. Because HTseq provided us with a file for each condition, with each file containing the gene and the count for all the three bam files (each in a separate field). The code below is a example of cutting filed 1 and 4 together into a separate file. This was done three times for each conditions, totalt of six files for the DEeseq analysis.  

 ``` 
 cut -d$'\t' -f 1,4 counts-Serum.txt >counts-Serum-3.txt 
 ```
 
DEseq2 was then run via Uppmax using Rstudio with this R script below. The files to read were specified in a vector, and the conditions were stored in another vector. The conditions, in this case, were either BH or Serum cultures. The Deseq data was then generated using the command DESeqDataSetFromHTSeqCount. The data was then used to generate a MA-plot. The MA plot shows the mean of normalized counts on the x-axis and the logFC value on the y-axis. Each point is a gene that is color-coded to show the statistically significant values in blue, and the non-significant values in grey.

A report was also generated which showed the specific genes and their logFC (log fold change) value. The positive logFC values are the genes that have a higher expression in the BH cultures and the negative values are the genes that have a higher expression in the Serum cultures.

With the help of Excel the genes with highest and lowest logFC were chosen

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

## Results
The resulting MA-plot, as well as the table of the genes and their logFC values, is shown below.

![Untitled](https://user-images.githubusercontent.com/370074/167854184-90cb323f-bbe9-44b7-91e3-0f70a69a37af.png)

![image](https://user-images.githubusercontent.com/370074/168589127-cd3e5256-0b12-4ee1-9940-a63e82d0dae0.png)

## Discussion
Phosphoribosylformylglycinamidine synthase subunit S,Q,CL,etc are complex involved in the purines biosynthetic pathway. They are important for ATP-dependent conversion of formylglycinamide ribonucleotide (FGAR) and glutamine to yield formylglycinamidine ribonucleotide (FGAM) and glutamate. These subunit appear for logFC 8.0 - 9.4 and relate to nucleotide biosynthesis systems. Therfore I decided to look at logFC near 6. Most of these genes were hypothetical proteins, so I could not find that much info about them. But from those that I did found, I found genes correlated with general stress. I was also able to find genes for transport systems. These are the genes are more important for the bacteria living in BH condtion.

For the genes in Serum I was also able to find genes that help with ATP. Genes involved with fatty acids,  transcriptional repression of the levanase operon by glucose but not by other sugars, and more interestingly Tagatose-6-phosphate kinase and ACP. So the genes in serum seem to work with a lot  more energy related genes. And show no signs of genes related to stress. 

So from this we can conlcude that the nucleotide biosynthesis  are critical metabolic pathways for the proliferation and survival of E. faecium in the (human) bloodstream. 

All the gene up- or downregulations is shown in the grah above. They all appear to be similar to the ones from the paper - most of the shown upregulated genes are involved in purine biosynthesis. PurS, PurL and PurQ are interacting with each other. The downregulated gene Tagatose-6-phosphate kinase is involved in carbohydrate metabolism. The Acyl carrier protein is for the fatty acid synthesis. The reason we look for this is that they are up regulate or downregulated, and we can thus differentiate the conditions (BH and SERUM)


