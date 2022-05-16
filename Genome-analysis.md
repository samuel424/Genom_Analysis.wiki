All sbatch jobs can also be found in the map called Scripts

## Genome assembly & quality control

Canu was used to perform Genome assembly with the Pac-BIO data. According to the documentation that is provided by Canu, Canu is a whole-genome shotgun de novo assembler that specializes in long-read technologies such as Pac-bio or Oxford Nanopore sequencing. Canu also includes pre-processing as it performs 3 different steps: correction, trimming, and assembly. The correction phase improves the accuracy of the bases in the reads, the trimming phase trims the reads and removes adapters, and then the assembly is made.

### Method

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

### Results
![Screenshot 2022-05-13 at 14 53 48](https://user-images.githubusercontent.com/370074/168287431-93621ec3-1df1-4fe0-97f8-12bd42f4cc31.png)

### Discustion

The more important output from the assembly is <prefix>.contigs.fasta. This is the entire genome in FASTA format. We do not need to check quality separately for this assembly, because this is done inside Canu. The file <output>.report is located in the GIT. More information regarding the assembly can be found there. The assembly has about the same length as the papers had, a length of 2,569,357 bp.

 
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
 
 
 