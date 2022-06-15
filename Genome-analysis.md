All sbatch jobs can also be found in the map called Scripts

# Genome assembly & Quality control

Canu was used to perform Genome assembly with the Pac-BIO data. According to the documentation that is provided by Canu, Canu is a whole-genome shotgun de novo assembler that specializes in long-read technologies such as Pac-bio or Oxford Nanopore sequencing. Canu also includes pre-processing as it performs 3 different steps: correction, trimming, and assembly. The correction phase improves the accuracy of the bases in the reads, the trimming phase trims the reads and removes adapters, and then the assembly is made.

## Method

The analysis was started with performing a assembly on the DNA retrieved from project map: 
```
/proj/uppmax2022-2-5/Genome_Analysis/1_Zhang_2017/genomics_data/
```
This data was at first copied to my local directory with a soft-link, but later removed further down in the project because of storage issues. The soft-link directory was also the input for the code below. 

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

## Results
![Screenshot 2022-05-13 at 14 53 48](https://user-images.githubusercontent.com/370074/168287431-93621ec3-1df1-4fe0-97f8-12bd42f4cc31.png)

## Discustion

The more important output from the assembly is .contigs.fasta. This is the entire genome in FASTA format. We do not need to check quality separately for this assembly, because this is done inside Canu. The file .report is located in the GIT. More information regarding the assembly can be found there. The papers had a closed chromosomal sequence of 2,765,010 nt and 6 complete plasmids sequences. However I was not able to find anything in the paper regarding the number of base-pairs (bp)in the paper.  

The program created 8 contigs. According to the extracted table from the report, there were 9 contigs in the assembly, compared to the genome assembly output, which claimed 8 contigs. The longest contig is approximately  3 mb if i rember correctly . That is close to the total genome length of ca. 3.1 mb length or the reference genome length of 2.9 mb. 


# Assembly evaluation

Two different software's were used for the assembly evaluation: Mummerplot and Artemis Comparison Tool (ACT). Mummerplot is a plotting tool for the MUMmer package. This is an aligner which, according to its manual, uses a suffix tree algorithm. For mummer a reference is needed. It identifies the Maximum Unique Matches between the two input sequences. ACT is a Java application, and is used for displaying pairwise comparisons between two or more DNA sequences. It is used to identify and analyze regions of similarity. 

## Method

Before running mummerplot the user needs to align a reference with the contigs from the Genome assembly (canu) with mummer.

```
module load bioinfo-tools samtools/0.1.19 bwa
module load MUMmer
mummer -mum -b -c /domus/h1/samuel50/Genom_Analysis/Genomic_Data/Reference/sequence.fasta /domus/h1/samuel50/Genom_Analysis/Genomic_Data/PACBIO/Complete_Assembly/Complete_Assembly_PACKBIO_30-03-16.38/Genome_assembly_Pacbio-30-03-16.38.contigs.fasta -save mum.txt > ref_qry.mums
 
 mummerplot --postscript --prefix=ref_qry ref_qry.mums

gnuplot ref_qry.gp

```
Then view or print the postscript plot ref_qry.ps in whatever manner you wish.

 If you want to run Artemis/ACT from Uppmax, you need to keep this into mind:
  -Use ssh -AX to log into Uppmax
  -Use “interactive” instead of “salloc” to allocate cores
  -Don’t use the Windows command line, try instead an interface like MobaXTerm or PuTTy

## Result 

### Mummer:

 ![ref_qry](https://user-images.githubusercontent.com/370074/163407531-283b7eec-4d74-467f-884a-f4eeba89a62d.png)
 
### ACT:

![act](https://user-images.githubusercontent.com/370074/167854697-50ec159c-91fa-4611-9cc9-b9fd604b9423.png)

### Discussion

The Mummer plot showed that the assembly and the reference are both similar. However the starting position is not chosen correctly in the file, thus it appears choppy in the image below. But if the starting position were to be corrected for, there would most probably be is a straight line going right through the plot. The same goes for ACT, is shows similaritiesbetween the files, but the staring position is off. 

To conclude the mummer shows that there are three lines where my assembly and reference match. It could be that both genomes do not start on the same base, and thus leas to a displacement. To better see the results, one can look at the results from BLASTn (further down on the page) .

I used ACT for the synteny comparison, this was done using the self-assembled genome and the reference genome. Certain regions of shorter length are overlapping. Red areas mean the matching regions are in the same order, blue means the order is reversed. We can see in the image from Act that the genomes are ordered quite differently in many parts. Overall the sequences is more or less present in the reference genome. The change of order can be explained by the fact that the reference genome is likely from a different strain. Maybe some missassembly also could have occurred.
 
# Annotation
The annotation was done with Prokka, this is an annotation tool for prokaryotic genomes.
 
## Method

The script below was used to run Prokka. The output included a gff file that was viewed in IGV (interactive genomics viewer). This is the more important output for our analysis. 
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
 
## Results

organism: Genus enterococcus_faecium E745

contigs: 12

bases: 3112718

CDS: 3107

gene: 3195

rRNA: 18

tRNA: 69

tmRNA: 1


## Discussion
In order to decide if the annotation was acceptable it was compared to the annotation results from the paper. 

# Synteny comparison
A synteny comparison was made where the assembled genome was compared to a closely related genome of the strain strain E745.

## Method 

The synteny comparison was done in Uppmax with Blastn. Below is the command for blasting sequence with latest (2.9.0+) nucleotide database.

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
## Result and Discussion
From the output we can see that "Enterococcus faecium strain E745, complete genome" has the best alignment to our sequence from the PAC-BIO output. Thus this is Enterococcus faecium strain E745, GenBank: CP014529.1 is the reference moving forward with the analysis.
 
In total the software found 3195 genes, including genes encoding for "hypothetical proteins".
The output shows that prokka was able to find and name genes on both strand directions. There is three lines for the forward strand, for each coding frame, and three for the reverse strand. We can see that there are 12 contigs foundd. So there might have been some sort of error form this step. Because I believe we want 9 contigs as most. But generally, the annotation process seems reasonable enough to continue. But once could also redo this step to see if the number of contigs change. 
 
 
 