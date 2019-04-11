## Overview
**Basic analyses:**
* Reads preprocessing: trimming + quality check (before and after) ✓
* Metagenome assembly ✓
* Binning ✓
* Quality check of assembly and bins
* Functional annotation
* Basic phylogenetic placement of bins (Taxonomic ID)
* Analyses of activity (expression level) of different bins

**Extra analyses:**
* Abundance of different organisms/ bins
* Refine taxonomic ID of assembled genomes
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc).
* Comparisons across bins (pathways, expression certain genes groups, etc)
* Comparative genomics of bins
* Ortholog gene clustering of bins

## Reads Quality Control
- Date: 04/04/19 
- Program: FastQC
- Run on: UPPMAX
- Modules: bioinfo-tools, FastQC


fastqc -t 4 -o ~/results/FastQC/FastQC_DNA_trimmed SRR4342129_1.paired.trimmed.fastq.gz SRR4342129_2.paired.trimmed.fastq.gz SRR4342133_1.paired.trimmed.fastq.gz SRR4342133_2.paired.trimmed.fastq.gz 

[fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_untrimmed/ SRR4342137.fastq.gz SRR4342139.fastq.gz] 

- Date: 05/04/19 
- Program: FastQC
- Run on: UPPMAX
- Modules: bioinfo-tools, FastQC

fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_untrimmed/ SRR4342137.1.fastq.gz SRR4342137.2.fastq.gz SRR4342139.1.fastq.gz SRR4342139.2.fastq.gz 

fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_trimmed/ SRR4342137_trimmed_1P.fq.gz SRR4342137_trimmed_2P.fq.gz SRR4342137_trimmed_1U.fq.gz SRR4342137_trimmed_2U.fq.gz

fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_trimmed/ SRR4342139_trimmed_1P.fq.gz SRR4342139_trimmed_2P.fq.gz SRR4342139_trimmed_1U.fq.gz SRR4342139_trimmed_2U.fq.gz


## Trimming of RNA
- Date: 05/04/2019
- Program: Trimmomatic
- Run on: UPPMAX
- Modules: bioinfo-tools, trimmomatic

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -trimlog ~/results/trimmomatic/RNA_trim_log_SRR4342137.txt -basein SRR4342137.1.fastq.gz -baseout ~/results/trimmomatic/SRR4342137_trimmed.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 

java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -trimlog ~/results/trimmomatic/RNA_trim_log_SRR4342139.txt -basein SRR4342139.1.fastq.gz -baseout ~/results/trimmomatic/SRR4342139_trimmed.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15

## Metagenome assembly
- Date: 05/04/2019
- Program: Megahit
- Run on: UPPMAX
- Modules: bioinfo-tools, megahit

script: megahit_script.sh

- Date: 06/04/2019, 07/04/2019
- Program: Megahit
- Run on: UPPMAX
- Modules: bioinfo-tools, megahit

script: megahit_script_SRR4342129.sh, megahit_script_SRR4342133.sh

## Metagenome assembly evaluation (UNSUCCESSFUL)
- Date: 11/04/2019
- Program: Metaquast
- Run on: UPPMAX
- Modules: bioinfo-tools, quast

metaquast.py ~/results/megahit_SRR4342129/final.contigs.fa -o ~/results/metaquast_SRR4342129 -t 2 -1 ~/data/raw/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz -2 ~/data/raw/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz

## Binning
- Date: 11/04/2019
- Program: MetaBat
- Run on: UPPMAX
- Modules: bioinfo-tools, metabat

metabat -i ~/results/megahit_SRR4342129/final.contigs.fa -o ~/results/metabat_SRR4342129/bin_SRR4342129 -t 2
11 bins

metabat -i ~/results/megahit_SRR4342133/final.contigs.fa -o ~/results/metabat_SRR4342133/bin_SRR4342133 -t 2
--> MetaBAT 2 (v2.12.1) using minContig 2500, minCV 1.0, minCVSum 1.0, maxP 95%, minS 60, and maxEdges 200. 
21 bins (42106649 bases in total) formed.


