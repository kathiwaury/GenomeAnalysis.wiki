## Overview
**Basic analyses:**
* Reads preprocessing: trimming + quality check (before and after)
* Metagenome assembly
* Binning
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
To think about:
- What is the structure of a FASTQ file?
- How is the quality of the data stored in the FASTQ files? How are paired reads
identified?
- How is the quality of your data?
- What can generate the issues you observe in your data? Can these cause any
problems during subsequent analyses?

For understanding the results see: https://dnacore.missouri.edu/PDF/FastQC_Manual.pdf

### Trimmed DNA
Per base quality of trimmed DNA sample (SRR4342129_1):
![Per base quality of trimmed DNA sample (SRR4342129_1) ](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_DNA_trimmed/SRR4342129_1.paired.trimmed_fastqc/Images/per_base_quality.png)

Per base quality of trimmed DNA sample (SRR4342129_2):
![Per base quality of trimmed DNA sample (SRR4342129_2)](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_DNA_trimmed/SRR4342129_2.paired.trimmed_fastqc/Images/per_base_quality.png)

Per base quality of trimmed DNA sample (SRR4342133_1):
![Per base quality of trimmed DNA sample (SRR4342133_1)](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_DNA_trimmed/SRR4342133_1.paired.trimmed_fastqc/Images/per_base_quality.png)

Per base quality of trimmed DNA sample (SRR4342133_2):
![Per base quality of trimmed DNA sample (SRR4342133_2)](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/FastQC/FastQC_DNA_trimmed/SRR4342133_2.paired.trimmed_fastqc/Images/per_base_quality.png)

For all samples:
* FAIL	Per sequence GC content	SRR4342129_1.paired.trimmed.fastq.gz
* WARN	Sequence Length Distribution	SRR4342129_1.paired.trimmed.fastq.gz

### Untrimmed RNA



### Trimmed RNA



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

## Metagenome Assembly
To think about:
- What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
- How does your assembly compare with the reference assembly? What can have
caused the differences?
- Why do you think your assembly is better/worse than the public one?
- When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.
- Is this expected?
- Does that mean your assembly is bad? Why?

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

## Binning annotation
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

## Phylogenetic placement
To think about:
- How precise are the taxonomic ID’s you got?
- How could you improve them?
- What are the implications of erroneous IDs to the analyses?

## Mapping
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






