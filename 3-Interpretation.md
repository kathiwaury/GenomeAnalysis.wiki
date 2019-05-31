## Overview
**Basic analyses:**
* Reads Quality Control ✓
* Metagenome assembly + evaluation ✓
* Binning + evaluation ✓
* Functional annotation ✓
* Basic phylogenetic placement of bins (Taxonomic ID) ✓
* Analyses of activity (expression level) of different bins ✓

**Extra analyses:**
* Abundance of different organisms/ bins ✓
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


- _What can generate the issues you observe in your data? Can these cause any_
_problems during subsequent analyses?_

In Illumina clusters of reads are created before sequencing. During sequencing using fluorescent labels all strands have to be in synchrony for a clear readable signal. The chances of the strands not being in synchrony increases with the read length and number of cycles performed as errors can accumulate. Therefore, you can see less quality in the end part of the read compared to the beginning<sup>2</sup>. 

If low quality reads are not trimmed, unreliable sequences will be part of the following analysis. During the assembly it could lead to false k-mers being generated which leads to a higher unnecessary assembly complexity. The data could be wrongly interpretated<sup>3</sup>.

### Conclusion

The trimmed DNA was of high enough quality already. The quality of the untrimmed RNA was insufficient for further steps according to the FastQC analysis. After trimming the read quality increased immensely. The quality of the paired reads is better than the quality of the unpaired reads.

## Metagenome Assembly

- _What intermediate steps generate informative output about the assembly?_

> For files in the folder intermediate_contigs:
> - kK.contigs.fa contains the contigs assembled from the de Bruijn graph of order-K, they can be converted to a SPAdes-like FASTG file for visualization
> - kK.addi.fa contains the contigs assembled after iteratively removing local low coverage unitigs in the de Bruijn graph of order-K
> - kK.local.fa contains the locally assembled contigs for k=K
> - kK.final.contigs.fa contains the stand-alone contigs for k=K; if local assembly is turned on, the file will be empty<sup>4</sup>

- _How many contigs do you expect? How many do you obtain?_

Statistics from paper Thrash et al. (2017):
> The primary assembly utilized all reads and produced **28,080 contigs** >=3 kbp totaling 217,715,956 bp. Of these, 303 contigs were over 50 kbp, 72 were over 100 kbp, and the largest contig was just under 495 kbp.

Statistics of Megahit:

SRR4342129: **159944 contigs**, total 118996402 bp, min 200 bp, max 128464 bp, avg 744 bp, N50 800 bp

SRR4342133: **160000 contigs**, total 143197521 bp, min 200 bp, max 173476 bp, avg 895 bp, N50 1142 bp

- _What is the difference between a ‘contig’ and a ‘unitig’? What is the difference between a ‘contig’ and a ‘scaffold’?_

Contig:
> A maximal set of reads in a layout which in aggregate cover a contiguous interval<sup>5</sup>.

Unitig:
> A uniquely assembleable subset of overlapping fragments. A unitig is an assembly of fragments for which there are no competing choices in terms of internal overlaps. This means that a unitig is either a correctly assembled portion of a contig or it is an overcompressed assembly of several high-fidelity copies of a repeat<sup>5</sup>.

Scaffold:
> A maximal set of contigs in a layout that are connected together by mate-links<sup>5</sup>.

- _What are the kmers? What kmer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big kmer?_

K-mers are the substrings into which a read is chopped up. If a k-mer is too short, especially if it is shorter than present repeat sequences in the read, it can break-up contigs and interfere with the assembly. A value too large for k can lead to problems as well. Longer k-mer will with increasing chance have an error in it, thereby decreasing the number of fully matching k-mers. Also the overlap of two reads is harder to achieve which will lead to coverage gaps and break up contigs as well. Therefore, when choosing k several effects have to be taken into account<sup>6</sup>. 

Settings from paper Thrash et al. (2017):

> Briefly, quality-filtered reads were assembled [...] using the following settings: -mink 65 -maxk 105 -step 10 -pre_correction -seed_kmer 55.

Settings from Megahit:

`--kmin-1pass --k-min 65 --k-max 105 --k-step 10`

- _Can you see any other letter appart from AGTC in your assembly? If so, what are those?_

Only AGTC in the metagenome assembly (confirmed with `grep`). Though none other letters are present, they would indicate several possible nucleotides at that position (e.g. 'B' means not A and could stand for C, G or T).

### Conclusion

The metagenome assemblies were succesful but produced more contigs of shorter length than the assembly of Thrash et al. This was expected as only one sample for each assembly was used instead of all six DNA sequence files as was done in the paper. An assembly using both provided DNA datasets together might have produced longer contigs as more information would have been available in the same assembly and the coverage could have been better. 
The quality of the assembly depends highly on the choosen values for k. The same values as Thrash et al. used were applied to our two DNA samples as to guarantee decent results. Lower k- or k-step-values would also have increased the computing time but may have increased the average contig lengths. Finetuning the settings of the assembly might have been a good idea to improve results given enough time. 

## Metagenome Assembly Evaluation
- _What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)_

The N50 (N90) value is an important evaluation of the assembly. It gives the lowest contig length needed to cover 50% (90%) of the metagenome<sup>7</sup>. For this assembly it means:
- SRR4342129:  All contigs of length **800 bp** or higher cover half the genome.
- SRR4342133:  All contigs of length **1142 bp** bp or higher cover half the genome.

N50 is a very robust measure and should be prefered over simply number of contigs or average contig size as these are often misleading because of many small contigs, whereas the N50 is more weighted towards long contigs<sup>8</sup>.

The number of ORFs, proxy for number of genes, cannot give too much information in a de novo assembly as the expected number is not known and doesn't tell too much about the quality on its own. A missing reference genome also means that completeness of the genome can't be evaluated.

For our de novo genome assembly the N50 is probably the best measure of quality. One has to keep in mind though that N50 is no measure of accurary. Although an evaluation of assembly contiguity is important, metagenomics also requires that the species diversity is captured in the assembly. There must be a balance between long contiguous sequences and the representation of the community composition<sup>9</sup>. Also, a N50 value might only be high because the assembler discarded parts of the genome (e.g. repetitive sequences) although they have an important functions<sup>10</sup>.

- _When running MetaQuast for a metagenome, it may happen that very few contigs map back to the reference genomes. Is this expected?_

### Number of contigs

<table>
<tr><th>SRR4342129 </th><th>SRR4342133</th></tr>
<tr><td>

| Organism                                          | Contigs |
|---------------------------------------------------|---------|
| Synechococcus_sp._WH_7803                         | 21      |
| Formosa_algae                                     | 18      |
| marine_gamma_proteobacterium_HTCC2080             | 15      |
| gamma_proteobacterium_SCGC_AB-629-P17             | 14      |
| Rhodobacteraceae_bacterium_HIMB11                 | 12      |
| Chromatocurvus_halotolerans                       | 5       |
| Flavobacterium_subsaxonicum_WB_4.1-42___DSM_21790 | 5       |
| Dasania_marina_DSM_21967                          | 4       |
| Vibrio_sinaloensis                                | 4       |
| endosymbiont_of_Ridgeia_piscesae                  | 3       |
| Gimesia_maris                                     | 2       |
| Ilumatobacter_fluminis                            | 2       |
| Ilumatobacter_nonamiensis_YM16-303                | 2       |
| Planctomyces_maris_DSM_8797                       | 2       |
| Syntrophus_aciditrophicus                         | 1       |
| Dehalogenimonas_lykanthroporepellens_BL-DC-9      | 0       |
| Ochrobactrum_grignonense                          | 0       |
| Shewanella_amazonensis_SB2B                       | 0       |
| Shewanella_woodyi_ATCC_51908                      | 0       |
| Blastopirellula_marina                            | 0       |

</td><td>

| Organism                                  | Contigs |
|-------------------------------------------|---------|
| Luminiphilus_syltensis_NOR5-1B            | 19      |
| Ilumatobacter_fluminis                    | 15      |
| Leisingera_caerulea_DSM_24564             | 13      |
| Ilumatobacter_coccineus_YM16-304          | 12      |
| marine_gamma_proteobacterium_HTCC2080     | 12      |
| Roseovarius_sp._A-2                       | 11      |
| Marivita_cryptomonadis                    | 9       |
| Aquimarina_sp._22II-S11-z7                | 8       |
| Ilumatobacter_nonamiensis_YM16-303        | 7       |
| Nitrospina_sp._SCGC_AAA288-L16            | 6       |
| Formosa_sp._LMG_28520                     | 5       |
| Spongiibacter_tropicus_DSM_19543          | 4       |
| gamma_proteobacterium_SCGC_AB-629-P17     | 4       |
| Geobacter_pickeringii                     | 3       |
| Polaribacter_sp._MED152                   | 2       |
| Desulfuromonas_acetoxidans_DSM_684        | 1       |
| Fluviicola_taffensis_DSM_16823            | 1       |
| Porticoccus_hydrocarbonoclasticus_MCTG13d | 1       |
| Shewanella_amazonensis_SB2B               | 1       |
| Bacillus_thuringiensis_BMB171             | 0       |
| Magnetococcus_marinus_MC-1                | 0       |
| Syntrophus_aciditrophicus                 | 0       |

</td></tr> </table>
                                                                                                                                               
### Largest contig

Largest contigs for SRR4342129:
![Largest contigs genome SRR4342129](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/metaquast/metaquast_SRR4342129/PDF/largest_contig_29.png)

Largest contigs for SRR4342133:
![Largest contigs genome SRR4342133](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/metaquast/metaquast_SRR4342133/PDF/largest_contig_33.png)

### Total alignment

Total alignment to SRR4342129:
![Total alignment to genome SRR4342129](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/metaquast/metaquast_SRR4342129/PDF/total_alignment_29.png)

Total alignment to SRR4342133:
![Total alignment to genome SRR4342133](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/metaquast/metaquast_SRR4342133/PDF/total_alignment_33.png)

- _Does that mean your assembly is bad? Why?_

Missing mapping of the contigs in the assembly to the downloaded reference genomes of CheckM doesn't mean that the quality of the assembly is bad. Since the samples were taken from a habitat containing many uncultivated bacteria, it is not suprising that matching genomes aren't available on the databases of already sequenced genomes. Also the genomes weren't selected but choosen by MetaQuast, so the genomes for mapping might not have been the best selection.

### Conclusion

The evaluation using MetaQuast was done using about 20 randomly choosen reference genomes. The number of aligned bases or contigs is very low but that is not suprising given the source of our reference genomes. Since the sample was probably containing mainly uncultivated bacteria, low alignment numbers to the reference genomes were expected. The MetaQuast results could be improved (i.e. have more alignments) by choosing the reference genomes by yourself instead. It is difficult to evaluate the quality of a de novo metagenome from an until now mainly unexamined ecosystem.

## Binning
- _Metabat uses information about the contig coverage and tetranucleotide frequency to classify contigs into bins. What are they? Why are they suitable features to use?_

Contig coverage (contig abundance) tells you how many reads on average were available for each base in a contig. If many reads were available to validate the nucleotide sequence in a contig, the coverage is high. It can give you a good estimation of how much you can trust your contigs and therefore your assembly. A high coverage will mean that must nuceotide positions are supported by many reads.

Tetranucleotide frequency shows how often a certain order of four bases appears in a genome (e.g. AATG, GCGC). The deviance from the expected frequency of those small DNA fragments is often similar in closely related species<sup>11</sup> and offers therefore a way to compare genomes without aligning them<sup>12</sup>.

Metabat uses the two results to calculate probabilistic distances for each pair of contigs from the assembly which yield one composite distance. An algorithm then uses a matrix composed of those distances to do the actual grouping of contigs into bins<sup>13</sup>.

- _Check how many contigs you have in your metagenome assembly. And look at how many contigs are in your bins._

<table>
<tr><th>SRR4342129 </th><th>SRR4342133</th></tr>
<tr><td>

| Bin           | Contigs |
|---------------|---------|
| SRR4342129_1  | 210     |
| SRR4342129_2  | 57      |
| SRR432129_3   | 156     |
| SRR4342129_4  | 203     |
| SRR4342129_5  | 1253    |
| SRR4342129_6  | 318     |
| SRR4342129_7  | 241     |
| SRR4342129_8  | 367     |
| SRR4342129_9  | 220     |
| SRR4342129_10 | 170     |
| SRR4342129_11 | 487     |
| total         | 3682    |

</td><td>

| Bin           | Contigs |
|---------------|---------|
| SRR4342133_1  | 217     |
| SRR4342133_2  | 307     |
| SRR4342133_3  | 57      |
| SRR4342133_4  | 69      |
| SRR4342133_5  | 553     |
| SRR4342133_6  | 333     |
| SRR4342133_7  | 221     |
| SRR4342133_8  | 55      |
| SRR4342133_9  | 624     |
| SRR4342133_10 | 249     |
| SRR4342133_11 | 281     |
| SRR4342133_12 | 343     |
| SRR4342133_13 | 70      |
| SRR4342133_14 | 54      |
| SRR4342133_15 | 609     |
| SRR4342133_16 | 205     |
| SRR4342133_17 | 314     |
| SRR4342133_18 | 236     |
| SRR4342133_19 | 1289    |
| SRR4342133_20 | 541     |
| SRR4342133_21 | 187     |
| total         | 6814    |

</td></tr> </table>

| Sample     | Contigs (Megahit) | Contigs (Metabat) | Bins (Metabat) |
|------------|-------------------|-------------------|----------------|
| SRR4342129 | 159944            |       3682        | 11             |
| SRR4342133 | 160000            |       6814        | 21             |

- _Do the numbers add up? Is this expected? What does it mean?_

The number of contigs in the bins is a lot lower than the total number in the assembly. This is due to the filters used while running MetaBat. Many contigs were excluded mainly because of a set minimum length of 2500 bp. Furthermore, the minimum mean coverage of a contig in each library was set to 1, the minimum total effective mean coverage of a contig for binning was set to 1 and the percentage of 'good' contigs considered for binning was set to 95. The higher the values for these parameters, the more contigs are excluded for the binning.

### Conclusion

MetaBat is an effective tool for metagenome binning that outperforms other software regarding the number of bins identified<sup>13</sup>. That not more bins could be produced by the software can maybe be explained by the low length of many contigs in our assembly. A better assembly that used all DNA sequence data would probably also have produced more bins, as the average contig lengths and contig coverage would have been higher.

## Binning Evaluation

| Bin           | Lineage prodiction           | Completeness | Contamination | Strain heterogeneity |
|---------------|------------------------------|--------------|---------------|----------------------|
| SRR4342129_1  | Proteobacteria               | 46.05        | 4.27          | 55.56                |
| SRR4342129_2  | Euryarchaeota                | 82.40        | 0.80          | 100.00               |
| SRR4342129_3  | Bacteria                     | 15.52        | 0.00          | 0.00                 |
| SRR4342129_4  | Actinomycetales              | 40.58        | 0.44          | 100.00               |
| SRR4342129_5  | root                         | 100.00       | 372.97        | 3.62                 |
| SRR4342129_6  | Archaea                      | 89.48        | 69.49         | 29.69                |
| SRR4342129_7  | Bacteria                     | 63.16        | 1.76          | 0.00                 |
| SRR4342129_8  | Archaea                      | 84.58        | 56.21         | 64.84                |
| SRR4342129_9  | Actinomycetales              | 50.40        | 0.26          | 100.00               |
| SRR4342129_10 | Bacteria                     | 24.15        | 0.85          | 0.00                 |
| SRR4342129_11 | Bacteria                     | 61.32        | 2.12          | 28.57                |

| Bin           | Lineage prodiction           | Completeness | Contamination | Strain heterogeneity |
|---------------|------------------------------|--------------|---------------|----------------------|
| SRR4342133_1  | root                         | 5.09         | 0.00          | 0.00                 |
| SRR4342133_2  | Bacteria                     | 96.48        | 0.00          | 0.00                 |
| SRR4342133_3  | Gammaproteobacteria          | 96.11        | 1.43          | 0.00                 |
| SRR4342133_4  | Actinobacteria               | 15.65        | 0.00          | 0.00                 |
| SRR4342133_5  | Bacteria                     | 94.83        | 78.90         | 76.53                |
| SRR4342133_6  | Bacteria                     | 72.86        | 0.00          | 0.00                 |
| SRR4342133_7  | Euryarchaeota                | 56.53        | 3.24          | 66.67                |
| SRR4342133_8  | Bacteria                     | 90.11        | 0.00          | 0.00                 |
| SRR4342133_9  | Archaea                      | 90.29        | 99.96         | 31.85                |
| SRR4342133_10 | Bacteria                     | 81.32        | 0.10          | 100.00               |
| SRR4342133_11 | Bacteria                     | 37.16        | 0.84          | 100.00               |
| SRR4342133_12 | Bacteria                     | 82.38        | 1.50          | 33.33                |
| SRR4342133_13 | root                         | 23.61        | 0.00          | 0.00                 |
| SRR4342133_14 | Euryarchaeota                | 67.60        | 1.60          | 50.00                |
| SRR4342133_15 | Bacteria                     | 75.91        | 1.53          | 50.00                |
| SRR4342133_16 | root                         | 12.50        | 0.00          | 0.00                 |
| SRR4342133_17 | root                         | 95.37        | 0.00          | 0.00                 |
| SRR4342133_18 | root                         | 33.14        | 4.17          | 0.00                 |
| SRR4342133_19 | root                         | 100.00       | 324.24        | 4.27                 |
| SRR4342133_20 | Actinomycetales              | 70.11        | 21.78         | 7.58                 |
| SRR4342133_21 | Gammaproteobacteria          | 57.09        | 8.94          | 61.90                |

- _How does CheckM estimate completeness of your genomes? And the contamination values? Do you think this reflects the actual completeness and contamination of your genomes?_

> Genome completeness is estimated as the number of marker sets present in a genome taking into account that only a portion of a marker set may be identified<sup>14</sup>.

> Genome contamination is estimated from the number of multicopy marker genes identified in each marker set<sup>14</sup>.

Only using a limited set of genomes and marker genes to evaluate the bins will probably not give the full picture. Especially keeping in mind that many of the microbes haven't been sequenced before, their comparison with the chosen genomes may not be judged correctly by only using the marker genes.

- _What is the difference between the estimates of “contamination” and “heterogeneity”?_

As mentioned, the contamination is estimated by counting the number of multicopy marker genes where a high number signals high contamination. Heterogeneity is calculated in a more conservative way. Only multicopy marker genes which exceed a set amino acid threshold will be counted towards the heterogeneity value. It is assumed that those marker pairs with very similar sequences come from very closely related organism, maybe even specimens of the same species, just a different population<sup>15</sup>. When judging contamination, one should keep the heterogeneity in mind as it can suggest how phylogenetically diverse the contamination samples are.

- _How precise are the taxonomic ID’s you initially got?_

The precision of the taxonomic ID's is very different between the bins. Both binning created root bins which don't have any further classification (i.e. root (UID1)). Some contain the phylum, class and order (e.g. Gammaproteobacteria (UID4274)).

- _Is it useful to have a rough ID of your assembled genome? Why?_

In metagenomics even a rough taxonomic ID can already be very informative about the species composition of our sample. It can be compared to expected species and big differences between the samples (high/low DOC) could be identified. Even if only e.g. the family and not the actual species is predicted, information is gained since properties that apply to the entire family can already be known, e.g. all family members are obligate aerobic. Also it is helpful to compare those findings to the actual phylogenetic placement using Phylophlan later on.

### Conclusion

For SRR4342129 four bins with a completeness of >80% were formed. Out of those Bin 2 seems to be the most promising for further analysis because of the low contamination value. The quality of the bins formed from the SRR4342133 assembly seems to be better overall. Nine bins have a >80% completeness with many having low contamination. A judgement of the lineage prediction is not really possible yet because of the generailty of the phylogenetic placements but also nothing suprising has come up. Given more time a comparison with results from a different metagenome binning tool would have been halpful to see if the bin quality could have been improved.

## Metagenome annotation

- _What types of features are detected by the software? Which ones are more reliable a priori? How many features of each kind are detected in your bins?_

| Bin                                       | Contigs | Bases    | CDS  | tmRNA | tRNA | rRNA | repeat_region |
|-------------------------------------------|---------|----------|------|-------|------|------|---------------|
| SRR4342129_1                              | 210     | 970298   | 920  | 1     | 15   |      |               |
| SRR4342129_2                              | 57      | 1490072  | 1268 |       | 43   | 1    | 1             |
| SRR4342129_3                              | 156     | 519134   | 503  |       | 1    |      |               |
| SRR4342129_4                              | 203     | 830122   | 864  | 1     | 6    |      |               |
| SRR4342129_5                              | 1253    | 5604008  | 6043 | 3     | 128  | 3    |               |
| SRR4342129_6                              | 318     | 1864087  | 2188 |       | 37   | 3    |               |
| SRR4342129_7                              | 241     | 1281674  | 1244 |       | 25   | 2    |               |
| SRR4342129_8                              | 367     | 2077637  | 1838 |       | 46   | 1    |               |
| SRR4342129_9                              | 220     | 993108   | 1065 | 1     | 11   |      |               |
| SRR4342129_10                             | 170     | 623602   | 621  |       | 9    |      |               |
| SRR4342129_11                             | 487     | 2259522  | 1995 | 1     | 31   | 2    |               |

| Bin           | Contigs | Bases    | CDS  | tmRNA | tRNA | rRNA | repeat_region | 
|---------------|---------|----------|------|-------|------|------|---------------|
| SRR4342133_1  | 217     | 825456   | 825  |       |      |      |               |
| SRR4342133_2  | 307     | 3540619  | 2780 | 1     | 46   | 2    |               |
| SRR4342133_3  | 57      | 2486698  | 2432 | 1     | 37   | 1    | 1             |
| SRR4342133_4  | 69      | 224679   | 252  |       | 5    |      |               |
| SRR4342133_5  | 553     | 3764003  | 3679 | 1     | 52   |      |               |
| SRR4342133_6  | 333     | 1975951  | 1807 |       | 25   |      |               |
| SRR4342133_7  | 221     | 1157216  | 995  |       | 26   | 1    |               |
| SRR4342133_8  | 55      | 1690097  | 1504 | 1     | 39   | 2    |               |
| SRR4342133_9  | 624     | 3036845  | 3531 |       | 46   | 2    |               |
| SRR4342133_10 | 249     | 1708421  | 1593 | 1     | 33   | 1    |               |
| SRR4342133_11 | 281     | 1011544  | 960  |       | 9    |      |               |
| SRR4342133_12 | 343     | 2568022  | 2344 | 1     | 31   |      | 1             |
| SRR4342133_13 | 70      | 234538   | 231  |       | 8    |      |               |
| SRR4342133_14 | 54      | 1322133  | 1105 |       | 38   | 2    | 1             |
| SRR4342133_15 | 609     | 3265615  | 2870 | 1     | 31   | 1    |               |
| SRR4342133_16 | 205     | 832233   | 825  |       | 9    |      |               |
| SRR4342133_17 | 314     | 2102365  | 2036 |       | 44   |      |               |
| SRR4342133_18 | 236     | 944092   | 873  |       | 7    |      |               |
| SRR4342133_19 | 1289    | 5949541  | 6291 | 2     | 142  | 3    |               |
| SRR4342133_20 | 541     | 2264176  | 2353 |       | 32   | 1    |               |
| SRR4342133_21 | 187     | 1202405  | 1113 | 1     | 20   |      |               |

- _Why is more difficult to do the functional annotation in eukaryotic genomes?_

Eukaryotic protein biosynthesis is a lot more complicated than the procaryotic process. The eukaryotic mRNA is spliced after transcription and for most proteins several alternative splice patterns are possible. That means that the protein can't be predicted from the genome as easily as it contains introns that may or may not be spliced out before translation.

A further problem is that eukaryotic genomes contain a huge amount of repetitive sequences. That makes repeat identification an important and complicated step necessary for a successful annotation<sup>16</sup>.

- _How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?_

<table>
<tr><th>SRR4342129 </th><th>SRR4342133</th></tr>
<tr><td>

| Bin           | Hypothetical proteins |
|---------------|-----------------------|
| SRR4342129_1  | 282                   |
| SRR4342129_2  | 644                   |
| SRR4342129_3  | 228                   |
| SRR4342129_4  | 378                   |
| SRR4342129_5  | 2321                  |
| SRR4342129_6  | 1143                  |
| SRR4342129_7  | 379                   |
| SRR4342129_8  | 1003                  |
| SRR4342129_9  | 429                   |
| SRR4342129_10 | 231                   |
| SRR4342129_11 | 1098                  |

</td><td>

| Bin           | Hypothetical proteins |
|---------------|-----------------------|
| SRR4342133_1  | 368                   |
| SRR4342133_2  | 1274                  |
| SRR4342133_3  | 824                   |
| SRR4342133_4  | 108                   |
| SRR4342133_5  | 1185                  |
| SRR4342133_6  | 848                   |
| SRR4342133_7  | 527                   |
| SRR4342133_8  | 573                   |
| SRR4342133_9  | 1988                  |
| SRR4342133_10 | 668                   |
| SRR4342133_11 | 406                   |
| SRR4342133_12 | 914                   |
| SRR4342133_13 | 130                   |
| SRR4342133_14 | 571                   |
| SRR4342133_15 | 1623                  |
| SRR4342133_16 | 320                   |
| SRR4342133_17 | 881                   |
| SRR4342133_18 | 325                   |
| SRR4342133_19 | 2463                  |
| SRR4342133_20 | 1051                  |
| SRR4342133_21 | 314                   |

</td></tr> </table>

Prokka compares the genes with large databases containing sequences of known function at the protein level. It uses several databases in a hierarchical manner. If no match is found in any of these steps, the gene (and it's corresponding amino acid sequence) are declared a "hypothetical protein"<sup>17</sup>.

To find the corresponding protein for these genes, one could run other annotation software that uses a different workflow and might be able to identify it. Also, Prokka allows the provision of a set of annotated genes by the user. If such a specific dataset exists, it could be used to optimize the annotation. Another idea would be to blast the hypothetical proteins in databases that Prokka hasn't used.

- _How can you evaluate the quality of the obtained functional annotation?_

Comparison with other annotation software might be a good way to evaluate how much one can trust the aquired annotation. If several results are available for the number of identified proteins or other features and the share of hypothetical proteins, you will have an estimate of how successful the software was at providing functional annotation.
When working with a database searching annotation tool, one should always be aware of the used e-value for significant results. The lower the e-value, the more one can trust the matched protein.

- _How comparable are the results obtained from two different structural annotation softwares?_

A comparison to different annotation software is possible if already fully annotated reference is available. Measures to compare include matching start and end of CDSs, the number of tRNA and rRNA<sup>17</sup>. Comparing the results for our metagenome bins without matching reference genomes is more difficult based on the number of detected CDSs, RNAs and hypothetical proteins. The problem here is that it is harder to evaluate the different results. 

### Conclusion

Prokka's analysis resulted in the identification of many coding sequence regions but also other functional annotation, incluing different RNAs and repeat regions. There is a clear correlation between the number of bases and the number of CDS in a bin. Many of the CDS couldn't be matched with a definite protein, therefore a high amount is hypothetical. This is problematic for further analysis of expression levels and should be addressed if time allows. 

## Phylogenetic placement

Tree of life used for Phylophlan phylogenetic placement (SRR4342129):
![Tree SRR4342129](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/phylophlan/A0nSAWaUvljnTYwd5pQpUA.png)

- _How precise are the taxonomic ID’s you got?_

Phylophlan could not be ran with the -t command (for taxonomic analysis) but instead the closest taxonomic IDs can be displayed after inserting the bins into the tree of life (see above). 

| Bin                                          | closest taxonomic ID | Organism                              | Lineage prodiction in CheckM | Match |
|----------------------------------------------|----------------------|---------------------------------------|------------------------------|-------|
| SRR4342129_1                                 | 640427112            | Dichelobacter nodosus VCS1703A        | Proteobacteria               | ✓     |
| SRR4342129_2                                 | 641522631            | Halobacterium salinarum R1            | Euryarchaeota                | ✓     |
| SRR4342129_3                                 | 637000030            | Bdellovibrio bacteriovorus            | Bacteria                     | ✓     |
| SRR4342129_4                                 | 639633001            | Acidothermus cellulolyticus 11B       | Actinomycetales              | ✓     |
| SRR4342129_5                                 | 641228499            | Nitrosopumilus maritimus SCM1         | root                         | ✓     |
| SRR4342129_6                                 | 641228499            | Nitrosopumilus maritimus SCM1         | Archaea                      | ✓     |
| SRR4342129_7                                 | 644736322            | Acidimicrobium ferrooxidans DSM 10331 | Bacteria                     | ✓     |
| SRR4342129_8                                 | 641522631            | Halobacterium salinarum R1            | Archaea                      | ✓     |
| SRR4342129_9                                 | 639633001            | Acidothermus cellulolyticus 11B       | Actinomycetales              | ✓     |
| SRR4342129_10                                | 644736322            | Acidimicrobium ferrooxidans DSM 10331 | Bacteria                     | ✓     |
| SRR4342129_11                                | 638341020            | Blastopirellula marina DSM 3645       | Bacteria                     | ✓     |

| Bin           | closest taxonomic ID | Organism                                         | Lineage prodiction in CheckM | Match |
|---------------|----------------------|--------------------------------------------------|------------------------------|-------|
| SRR4342133_1  | 647533188            | Nitrosococcus oceani AFC27                       | root                         | ✓     |
| SRR4342133_2  | 638341020            | Blastopirellula marina DSM 3645                  | Bacteria                     | ✓     |
| SRR4342133_3  | 641736192            | Candidatus Endoriftia persephone                 | Gammaproteobacteria          | ✓     |
| SRR4342133_4  | 646311917            | Conexibacter woesei                              | Actinobacteria               | ✓     |
| SRR4342133_5  | 647533188            | Nitrosococcus oceani AFC27                       | Bacteria                     | ✓     |
| SRR4342133_6  | 642555123            | Chloroherpeton thalassium ATCC 35110             | Bacteria                     | ✓     |
| SRR4342133_7  | 637000187            | Natronomonas pharaonis Gabara DSM 2160           | Euryarchaeota                | ✓     |
| SRR4342133_8  | 642555123            | Chloroherpeton thalassium ATCC 35110             | Bacteria                     | ✓     |
| SRR4342133_9  | 641228499            | Nitrosopumilus maritimus SCM1                    | Archaea                      | ✓     |
| SRR4342133_10 | 642555123            | Chloroherpeton thalassium ATCC 35110             | Bacteria                     | ✓     |
| SRR4342133_11 | 649633030            | Nitrospira defluvii                              | Bacteria                     | ✓     |
| SRR4342133_12 | 649633030            | Nitrospira defluvii                              | Bacteria                     | ✓     |
| SRR4342133_13 | 637000187            | Natronomonas pharaonis Gabara DSM 2160           | root                         | ✓     |
| SRR4342133_14 | 637000187            | Natronomonas pharaonis Gabara DSM 2160           | Euryarchaeota                | ✓     |
| SRR4342133_15 | 638341020            | Blastopirellula marina DSM 3645                  | Bacteria                     | ✓     |
| SRR4342133_16 | 639857036            | Marine gamma proteobacterium                     | root                         | ✓     |
| SRR4342133_17 | 646564557            | Nocardiopsis dassonvillei dassonvillei           | root                         | ✓     |
| SRR4342133_18 | 649633030            | Nitrospira defluvii                              | root                         | ✓     |
| SRR4342133_19 | 645951819            | Cardiobacterium hominis ATCC 15826               | root                         | ✓     |
| SRR4342133_20 | 646564557            | Nocardiopsis dassonvillei dassonvillei           | Actinomycetales              | ✓     |
| SRR4342133_21 | 645951819            | Cardiobacterium hominis ATCC 15826               | Gammaproteobacteria          | ✓     |

Because often bins would for their own clade, the actual closest taxonomic ID was sometimes another bin. Those results are logical, since you would expect closely related species to inhabitat the same ecosystem and therefore be found in the same sample. The table therefore displays the closest taxonomic ID, not necessarily the closest neighbor in the created phylogenetic tree. 

- _How could you improve them?_

Several databases exist that are especially used for the assignment of taxonomic IDs. A percentage of assigned IDs will be faulty and disagree with each other. Using several databases for the same dataset could be used to get a consensus on taxonomic IDs and therefore make the result more trustworthy<sup>18</sup>.

- _What are the implications of erroneous IDs to the analyses?_

The assignment to a wrong taxon during phylogenetic placement could increase or decrease the predicted abundance of a species in further analysis of the DNA samples making assumptions of the composition of microbes possibly wrong. This could then lead to wrong conclusion. As an example for this paper, it could mean that microbes are "found" in the dead zone which would not actually be able to survive there.

### Conclusion

Many of the bin genomes are very closely realted to each other and were integrated in the same clade of the tree of life. Since all predicted lineages from Phylophlan match the prediction of CheckM, the phylogenetic placement seems to be succesful.

## RNA Mapping
- _What percentage of your reads map back to your bins? Why do you think that is?_

<table>
<tr><th>SRR4342129 </th><th>SRR4342133</th></tr>
<tr><td>

| Bin           | Mapped reads        | Percentage |
|---------------|---------------------|------------|
| SRR4342129_1  | 6910                | 0.27       |
| SRR4342129_2  | 5108                | 0.20       |
| SRR4342129_3  | 3933                | 0.16       |
| SRR4342129_4  | 4098                | 0.16       |
| SRR4342129_5  | 127186              | 5.05       |
| SRR4342129_6  | 118314              | 4.70       |
| SRR4342129_7  | 41638               | 1.65       |
| SRR4342129_8  | 10255               | 0.41       |
| SRR4342129_9  | 1120                | 0.04       |
| SRR4342129_10 | 0                   | 0          |
| SRR4342129_11 | 9184                | 0.36       |

</td><td>

| Bin           | Mapped reads | Percentage |
|---------------|--------------|------------|
| SRR4342133_1  | 447          | 0.02       |
| SRR4342133_2  | 1059         | 0.05       |
| SRR4342133_3  | 6104         | 0.26       |
| SRR4342133_4  | 572          | 0.02       |
| SRR4342133_5  | 11344        | 0.48       |
| SRR4342133_6  | 1736         | 0.07       |
| SRR4342133_7  | 4611         | 0.02       |
| SRR4342133_8  | 7040         | 0.30       |
| SRR4342133_9  | 184942       | 7.89       |
| SRR4342133_10 | 9013         | 0.38       |
| SRR4342133_11 | 5038         | 0.21       |
| SRR4342133_12 | 13740        | 0.59       |
| SRR4342133_13 | 55           | 0          |
| SRR4342133_14 | 6115         | 0.26       |
| SRR4342133_15 | 2422         | 0.10       |
| SRR4342133_16 | 751          | 0.03       |
| SRR4342133_17 | 4766         | 0.20       |
| SRR4342133_18 | 2947         | 0.13       |
| SRR4342133_19 | 96945        | 4.13       |
| SRR4342133_20 | 3112         | 0.13       |
| SRR4342133_21 | 30196        | 1.29       |

</td></tr> </table>

The percentages seem all very low but there are several explanations for that.
The taken RNA samples contain the metatranscriptome which includes only the mRNA that was present at the particular moment when the sample was taken. Not every gene that is part of the metagenome would have been expressed since a part of proteins will not have been required by the microbes at that time (e.g. proteins for a metabolism that is not needed, stress-related proteins). Also all the bins are mapped to one metatranscriptome, so there won't be a huge part of RNA to be mapped to each bin itself. 

SRR4342129_10 showed no mapped reads at all although several proteins were identified during genome annotation. Problematic could be the low completness estimated by CheckM (24.15%) which could be the reason that the mapping was unsuccesful.

- _What potential issues can cause mRNA reads not to map properly to gene in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?_

As the protein biosynthesis processes in eukaryotes are more complex, more issues in RNA mapping are expected for eukaryotic genomes/transcriptomes. In eukaryotes the problem of introns in the genome that are missing in the mature mRNA can prevent correct mapping of the RNA. For both projects sequencing errors in either the DNA or RNA could be an issue.

- _What do you interpret from your reads coverage differences across the genome (bins)?_

The variation in the percentages of the bins can either be explained by a difference in transcription activity or the abundance of the bins. Without DNA Mapping in comparison it is not possible to say if the reads coverage difference comes from different DNA or relatively different RNA levels.

### Conclusion

The RNA Mapping showed generally low percentages of mapped reads but also a very high variation across the bins. Low values are again expected when working with metagenomic and metatranscriptomic data for reasons explained above. Not many conclusions can be drawn here, since DNA Mapping results are necessary to interpret the RNA mapped reads correctly. 

## DNA Mapping

<table>
<tr><th>SRR4342129 </th><th>SRR4342133</th></tr>
<tr><td>

| Bin           | Percentage |
|---------------|------------|
| SRR4342129_1  | 0.53       |
| SRR4342129_2  | 0.93       |
| SRR4342129_3  | 0.32       |
| SRR4342129_4  | 0.25       |
| SRR4342129_5  | 5.54       |
| SRR4342129_6  | 1.88       |
| SRR4342129_7  | 0.57       |
| SRR4342129_8  | 1.40       |
| SRR4342129_9  | 0.48       |
| SRR4342129_10 | 0.17       |
| SRR4342129_11 | 1.03       |

</td><td>

| Bin           | Percentage |
|---------------|------------|
| SRR4342133_1  | 0.19       |
| SRR4342133_2  | 1.66       |
| SRR4342133_3  | 1.39       |
| SRR4342133_4  | 0.07       |
| SRR4342133_5  | 2.08       |
| SRR4342133_6  | 0.51       |
| SRR4342133_7  | 0.93       |
| SRR4342133_8  | 0.68       |
| SRR4342133_9  | 11.88      |
| SRR4342133_10 | 1.16       |
| SRR4342133_11 | 0.61       |
| SRR4342133_12 | 0.80       |
| SRR4342133_13 | 0.05       |
| SRR4342133_14 | 2.29       |
| SRR4342133_15 | 1.94       |
| SRR4342133_16 | 0.36       |
| SRR4342133_17 | 1.14       |
| SRR4342133_18 | 0.28       |
| SRR4342133_19 | 5.78       |
| SRR4342133_20 | 1.48       |
| SRR4342133_21 | 0.79       |

</td></tr> </table>

Comparison of RNA and DNA Mapping SRR4342129:
![Mapping SRR4342129](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/Mapping_SRR4342129.JPG)

Comparison of RNA and DNA Mapping SRR4342133:
![Mapping SRR4342133](https://github.com/kathiwaury/GenomeAnalysis4/blob/master/Results/Mapping_SRR4342133.JPG)

The percentages of mapped DNA and RNA to each bin often correlates quite well. Higher values for DNA mapping were expected. A high abundance (high amount of mapped DNA) matches often high transcription of mRNA for the same microbe (high amount of mapped RNA). SRR4342129_5, SRR4342133_9 and SRR4342133_19 have very high values for both mappings, therefore the high RNA amount can be explained by the abundance of the microbes. SRR4342129_6 and SRR4342129_7 seem to have a very active transcription at the time when the sample was taken as the relative mapped RNA was more than double the mapped DNA reads.

Comparing with the binning evaluation results one can see that the highly abundand microbes also have high genome completeness. For both assemblies, there is a high abundance of the root bin with 100% completeness but also high contamination, SRR4342129_5 and SRR4342133_19. 

### Conclusion

DNA Mapping helped clarify which bins had high amount of mapped RNA because of its bins abundance and which ones actually had a more active transcription. 

## Analyses of expression data

- _What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?_

SRR4342129 Bin 2
Unexpressed genes: 907
Expressed genes: 361 (39,80%)

SRR4342133 Bin 8
Unexpressed genes: 955
Expressed genes: 549 (57,49%)

- _In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data only from the read counts?_

Most expressed genes in SRR4342129 Bin 2:

| Protein                                                                 | Reads |
|-------------------------------------------------------------------------|-------|
| Hypothetical protein                                                    | 604   |
| Hypothetical protein                                                    | 193   |
| Chaperone protein DnaK                                                  | 51    |
| Leucine-, isoleucine-, valine-, threonine-, and alanine-binding protein | 44    |
| Hypothetical protein                                                    | 44    |
| Hypothetical protein                                                    | 37    |
| Hypothetical protein                                                    | 36    |
| Elongation factor Tu                                                    | 34    |
| Hypothetical protein                                                    | 26    |
| Amicyanin                                                               | 25    |

Most expressed genes in SRR4342129 Bin 8:

| Protein                                   | Reads |
|-------------------------------------------|-------|
| Hypothetical protein                      | 100   |
| Hypothetical protein                      | 48    |
| Chaperone protein DnaK                    | 47    |
| Lon protease 2                            | 46    |
| TonB-dependent receptor SusC              | 39    |
| Hypothetical protein                      | 36    |
| DNA-directed RNA polymerase subunit beta' | 34    |
| Hypothetical protein                      | 33    |
| Hypothetical protein                      | 31    |
| Hypothetical protein                      | 26    |

### Conclusion

Not many interpretations are possible as the bins can't be compared to each other and because many proteins that are highly expressed aren't identified by Prokka. The identified highly expressed genes are ubiquitous and don't offer conclusions about the difference in matebolism.

## References
1. http://emea.support.illumina.com/bulletins/2016/04/fastq-files-explained.html
2. Fuller et al. The challenges of sequencing by synthesis (2009). Nature Biotechnology 27(11): 1013-1023. doi:10.1038/nbt.1585.
3. Del Fabbro et al. An Extensive Evaluation of Read Trimming Effects on Illumina NGS Data Analysis (2013). PLOS ONE 8(12): e85024. https://doi.org/10.1371/journal.pone.0085024.
4. https://github.com/voutcn/megahit/wiki/contigs-output-by-MEGAHIT
5. Pacific Biosciences Hybrid Assembly Practical
6. Chikhi et al. Informed and automated k-mer size selection for genome assembly (2014). Bioinformatics 30(1):31–37. https://doi.org/10.1093/bioinformatics/btt310.
7. http://www.metagenomics.wiki/pdf/definition/assembly/n50
8. Olson et al. Metagenomic assembly through the lens of validation: recent advances in assessing and improving the quality of genomes assembled from metagenomes. Briefings in Bioinformatics, bbx098. https://doi.org/10.1093/bib/bbx098
9. Ayling et al. New approaches for metagenome assembly with short reads. Briefings in Bioinformatics, bbz020. https://doi.org/10.1093/bib/bbz020
10. Baker. De novo genome assembly: what every biologist should know (2012). Nature Methods 9:333–337.
11. Pride et al. Evolutionary implications of microbial genome tetranucleotide frequency biases (2003). Genome Res. 13(2):145–158. doi:10.1101/gr.335003.
12. Mrázek. Phylogenetic Signals in DNA Composition: Limitations and Prospects (2009). Molecular Biology and Evolution. 26(5):1163–1169. https://doi.org/10.1093/molbev/msp032.
13. Kang et al. MetaBAT, an efficient tool for accurately reconstructing single genomes from complex microbial communities (2015). PeerJ 3:e1165. https://doi.org/10.7717/peerj.1165.
14. Parks et al. CheckM: assessing the quality of microbial genomes recovered from isolates, single cells, and metagenomes (2015). Genome Res. 25:1043-1055. doi: 10.1101/gr.186072.114.
15. https://github.com/Ecogenomics/CheckM/wiki/Reported-Statistics#qa
16. Yandel et al. A beginner's guide to eukaryotic genome annotation (2012). Nature Reviews Genetics 13:329–342. https://doi.org/10.1038/nrg3174.
17. Seemann. Prokka: rapid prokaryotic genome annotation (2014). Bioinformatics 30(14):2068–2069. https://doi.org/10.1093/bioinformatics/btu153.
18. Edgar. Taxonomy annotation and guide tree errors in 16S rRNA databases (2018). PeerJ 6:e5030. doi:10.7717/peerj.5030.

