## Reads Quality Control
- Date: 04/04/19
- Program: FastQC
- Run on: UPPMAX
- Modules: bioinfo-tools, FastQC


fastqc -t 4 -o ~/results/FastQC/FastQC_DNA_trimmed SRR4342129_1.paired.trimmed.fastq.gz SRR4342129_2.paired.trimmed.fastq.gz SRR4342133_1.paired.trimmed.fastq.gz SRR4342133_2.paired.trimmed.fastq.gz 

fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_untrimmed/ SRR4342137.fastq.gz SRR4342139.fastq.gz 



**Basic analyses:**
* Metagenome assembly
* Binning
* Quality check of assembly and bins
* Functional annotation
* Basic phylogenetic placement of bins (Taxonomic ID)
* Reads preprocessing: trimming + quality check (before and after)
* Analyses of activity (expression level) of different bins

**Extra analyses:**
* Abundance of different organisms/ bins
* Refine taxonomic ID of assembled genomes
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc).
* Comparisons across bins (pathways, expression certain genes groups, etc)
* Comparative genomics of bins
* Ortholog gene clustering of bins
