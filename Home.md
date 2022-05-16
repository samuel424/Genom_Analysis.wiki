Welcome to the Genom_Analysis wiki!

# Introduction
This repository is for a project in the course Genome Analysis. This project aims to reproduce the study [RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum]( https://pubmed.ncbi.nlm.nih.gov/29162049/). The goals for this project is to better understand the bioinformatic tools that have been used for the study and how to use them to reproduce similar results. 

# Theoretical background
According to the article the Gram-positive bacterium _Enterococcus faecium_ a frequent cause of bloodstream infections in hospitalised patients. The mechanisms by which _E. faecium can survive and grow in blood during an infection have not yet been characterised. In the article they identify genes that contribute to growth of _E. faecium: in human serum through transcriptome profiling (RNA-seq) and a high-throughput transposon mutant library sequencing approach (Tn-seq).

# General method
The analyses were run by using batch jobs on the high-performance computer at Uppsala university, UPPMAX. And some analysis were performed directly in the command line. The project was executed in two different parts: a genomic analysis where the DNA reads were assembled, evaluated, and annotated, and a transcriptomic-analysis where RNA reads were pre-processed and evaluated, and a differential expression analysis was performed. For an overview of the general workflow and softwares used, view the Project plan.
