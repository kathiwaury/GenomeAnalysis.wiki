## Overview
**Basic analyses:**
* Reads Quality Control ✓
* Metagenome assembly + evaluation
* Binning + evaluation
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
- _What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files? How are paired reads identified?_

![FASTQ file structure 1](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/DNA_trimmed_fastq_content_29_1.JPG)
![FASTQ file structure 2](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/DNA_trimmed_fastq_content_29_2.JPG)

General structure:
1. '@' + Identifier (contains "/1" or "/2" to signal that the FASTQ file is a member of a paired-end read (see above))
2. raw sequence letters
3. '+' + Identifier
4. quality values for sequence in line 2<sup>1</sup>

- _How is the quality of your data?_

Only one example for the trimmed DNA and RNA before and after trimming is shown. All other DNA/RNA samples were checked and look similar.

### Trimmed DNA
Per base quality of trimmed DNA sample (SRR4342129_1):
![Per base quality of trimmed DNA sample (SRR4342129_1) ](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_DNA_trimmed/SRR4342129_1.paired.trimmed_fastqc/Images/per_base_quality.png)

### Untrimmed RNA
Per base quality of untrimmed RNA sample (SRR4342137_1):
![Per base quality of trimmed DNA sample (SRR4342137_1) ](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_RNA_untrimmed/SRR4342137.1_fastqc/Images/per_base_quality.png)

### Trimmed RNA (with trimmomatic)
Per base quality of trimmed **paired** RNA sample (SRR4342137_1P):
![Per base quality of trimmed DNA sample (SRR4342137_1P) ](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_RNA_trimmed/SRR4342137_trimmed_1P_fastqc/Images/per_base_quality.png)
Per base quality of trimmed **unpaired** RNA sample (SRR4342137_1U):
![Per base quality of trimmed DNA sample (SRR4342137_1U) ](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_RNA_trimmed/SRR4342137_trimmed_1U_fastqc/Images/per_base_quality.png)


- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?


## Metagenome Assembly
To think about:
- What information can you get from the plots and reports given by the assembler (if
you get any)?
- What intermediate steps generate informative output about the assembly?
- How many contigs do you expect? How many do you obtain?
- What is the difference between a ‘contig’ and a ‘unitig’?
- What is the difference between a ‘contig’ and a ‘scaffold’?
- What are the kmers? What kmer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big kmer?
- Some assemblers can include a read-correction step before doing the assembly.
What is this step doing?
- How different do different assemblers perform for the same data?
- Can you see any other letter appart from AGTC in your assembly? If so, what are
those?

Statistics of Megahit:
-SRR4342129: 159944 contigs, total 118996402 bp, min 200 bp, max 128464 bp, avg 744 bp, N50 800 bp
-SRR4342133: 160000 contigs, total 143197521 bp, min 200 bp, max 173476 bp, avg 895 bp, N50 1142 bp

Statistics from paper Thrash et al. (2017):
- primary assembly utilized all reads and produced 28,080 contigs >=3 kbp totaling 217,715,956 bp
- 303 contigs were over 50 kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp

## Metagenome Assembly Evaluation
To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

Statistics of Metaquast:
-SRR4342129: length: 90052867, contigs: 85351, N50: 1078


## Binning
To think about:
- Metabat uses information about the contig coverage and tetranucleotide frequency
to classify contigs into bins. What are they? Why are they suitable features to use?
- Check how many contigs you have in your metagenome assembly. And look at
how many contigs are in your bins.
- Do the numbers add up? Is this expected? What does it mean?

## Bining Evaluation
To think about:
- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
- What is the difference between the estimates of “contamination” and
“heterogeneity”?
- How precise are the taxonomic ID’s you initially got?
- Is it useful to have a rough ID of your assembled genome? Why?

## Metagenome annotation
To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?
- How many features of each kind are detected in your contigs? Do you detect the
same number of features than the authors? How do they differ?
- Why is more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?

## RNA Mapping
To think about:
- What percentage of your reads map back to your contigs? Why do you think that
is?
- What potential issues can cause mRNA reads not to map properly to gene in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
- What percentage of reads map to genes?
- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?
- What do you interpret from your reads coverage differences across the genome?
- Do you see big differences between replicates?

## Phylogenetic placement
To think about:
- How precise are the taxonomic ID’s you got?
- How could you improve them?
- What are the implications of erroneous IDs to the analyses?


## References
- http://emea.support.illumina.com/bulletins/2016/04/fastq-files-explained.html



