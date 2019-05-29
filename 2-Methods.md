## Overview
**Basic analyses:**
* Reads preprocessing: trimming + quality check (before and after) ✓
* Metagenome assembly ✓
* Binning ✓
* Quality check of assembly and bins ✓
* Functional annotation ✓
* Basic phylogenetic placement of bins (Taxonomic ID) ✓
* Analyses of activity (expression level) of different bins ✓

**Extra analyses:**
* Abundance of different organisms/ bins ✓
* Refine taxonomic ID of assembled genomes
* Metabolic pathway reconstructions for chosen bins
* Analysis of expression data of chose gene groups (i.e: respiratory genes, genes involved in carbohydrate metabolism, etc) ✓
* Comparisons across bins (pathways, expression certain genes groups, etc)
* Comparative genomics of bins
* Ortholog gene clustering of bins

## Reads Quality Control
- Date: 04/04/19 
- Program: FastQC
- Run on: UPPMAX
- Modules: bioinfo-tools, FastQC


`fastqc -t 4 -o ~/results/FastQC/FastQC_DNA_trimmed SRR4342129_1.paired.trimmed.fastq.gz SRR4342129_2.paired.trimmed.fastq.gz SRR4342133_1.paired.trimmed.fastq.gz SRR4342133_2.paired.trimmed.fastq.gz `

`fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_untrimmed/ SRR4342137.fastq.gz SRR4342139.fastq.gz `
(not used)

- Date: 05/04/19 
- Program: FastQC
- Run on: UPPMAX
- Modules: bioinfo-tools, FastQC

`fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_untrimmed/ SRR4342137.1.fastq.gz SRR4342137.2.fastq.gz SRR4342139.1.fastq.gz SRR4342139.2.fastq.gz` 

`fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_trimmed/ SRR4342137_trimmed_1P.fq.gz SRR4342137_trimmed_2P.fq.gz SRR4342137_trimmed_1U.fq.gz SRR4342137_trimmed_2U.fq.gz`

`fastqc -t 4 -o ~/results/FastQC/FastQC_RNA_trimmed/ SRR4342139_trimmed_1P.fq.gz SRR4342139_trimmed_2P.fq.gz SRR4342139_trimmed_1U.fq.gz SRR4342139_trimmed_2U.fq.gz`


## Trimming of RNA
- Date: 05/04/2019
- Program: Trimmomatic
- Run on: UPPMAX
- Modules: bioinfo-tools, trimmomatic

`java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -trimlog ~/results/trimmomatic/RNA_trim_log_SRR4342137.txt -basein SRR4342137.1.fastq.gz -baseout ~/results/trimmomatic/SRR4342137_trimmed.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15 `

`java -jar $TRIMMOMATIC_HOME/trimmomatic.jar PE -threads 2 -trimlog ~/results/trimmomatic/RNA_trim_log_SRR4342139.txt -basein SRR4342139.1.fastq.gz -baseout ~/results/trimmomatic/SRR4342139_trimmed.fq.gz LEADING:3 TRAILING:3 SLIDINGWINDOW:4:15`

## Metagenome assembly
- Date: 05/04/2019
- Program: Megahit
- Run on: UPPMAX
- Modules: bioinfo-tools, megahit

script: megahit_script.sh

Submitted batch job 8429826: 190405_megahit_KW --> FAILED, Exit code 2

Submitted batch job 8430079: 190405_megahit_KW --> FAILED, Exit code 2 

Submitted batch job 8430184: 190405_megahit_KW --> FAILED, Exit code 0 (Time out)

Submitted batch job 8443443: 190405_megahit_KW --> FAILED, Exit code 2

Submitted batch job 8443501: 190405_megahit_KW --> FAILED, Exit code 0 (Time out)

- Date: 06/04/2019, 07/04/2019
- Program: Megahit
- Run on: UPPMAX
- Modules: bioinfo-tools, megahit

script: megahit_sbatch_SRR4342129.sh, megahit_sbatch_SRR4342133.sh

Submitted batch job 8449613: 190406_megahit_KW_SRR4342129 --> Run time 07:32:01, COMPLETED, ExitCode 0

Submitted batch job 8449617: 190406_megahit_KW_SRR4342133 --> FAILED, ExitCode 250

**Submitted batch job 8450136: 190407_megahit_KW_SRR4342133** --> Run time 04:02:27, COMPLETED, ExitCode 0

**Submitted batch job 8450420: 190407_megahit_KW_SRR4342129** --> Run time 02:45:23, COMPLETED, ExitCode 0

## Metagenome assembly evaluation 
- Date: 11/04/2019
- Program: Metaquast
- Run on: UPPMAX
- Modules: bioinfo-tools, quast

`metaquast.py ~/results/megahit_SRR4342129/final.contigs.fa -o ~/results/metaquast_SRR4342129 -t 2 -1 ~/data/raw/DNA_trimmed/SRR4342129_1.paired.trimmed.fastq.gz -2 ~/data/raw/DNA_trimmed/SRR4342129_2.paired.trimmed.fastq.gz`
(failed, Internet connection lost during genome download from NCBI)

- Date: 24/04/2019
- Program: Metaquast
- Run on: UPPMAX
- Modules: bioinfo-tools, quast

script: metaquast_sbatch_SRR4342129.sh, metaquast_sbatch_SRR4342133.sh

Submitted batch job 8604087: 190424_metaquast_KW_SRR4342129 --> Run time 01:34:37, COMPLETED, ExitCode 0

Submitted batch job 8605343: 190424_metaquast_KW_SRR4342133 --> Run time 01:27:11, COMPLETED, ExitCode 0

## Binning
- Date: 11/04/2019
- Program: MetaBat
- Run on: UPPMAX
- Modules: bioinfo-tools, metabat

`metabat -i ~/results/megahit_SRR4342129/final.contigs.fa -o ~/results/metabat_SRR4342129/bin_SRR4342129 -t 2`
--> 11 bins formed.

`metabat -i ~/results/megahit_SRR4342133/final.contigs.fa -o ~/results/metabat_SRR4342133/bin_SRR4342133 -t 2`
--> MetaBAT 2 (v2.12.1) using minContig 2500, minCV 1.0, minCVSum 1.0, maxP 95%, minS 60, and maxEdges 200. 
21 bins (42106649 bases in total) formed.

counting of contigs:
`grep -c ">" bin_SRR4342129-6.fa `

## Binning evaluation
- Date: 24/04/2019
- Program: CheckM
- Run on: UPPMAX
- Modules: bioinfo-tools, checkm

script: checkm_sbatch_SRR4342129.sh, checkm_sbatch_SRR4342133.sh

Submitted batch job 8604681: 190424_checkm_KW_SRR4342129 --> Run time 00:03:06, OUT_OF_MEMORY

Submitted batch job 8604726: 190424_checkm_KW_SRR4342129 --> Run time 00:00:12, COMPLETED, ExitCode 0 (FAILED)

Submitted batch job 8604756: 190424_checkm_KW_SRR4342129 --> Run time 00:02:06, OUT_OF_MEMORY

Submitted batch job 8604824: 190424_checkm_KW_SRR4342129 --> Run time 00:04:39, OUT_OF_MEMORY

**Submitted batch job 8604870: 190424_checkm_KW_SRR4342133** --> Run time 00:06:58, COMPLETED, ExitCode 0

**Submitted batch job 8605119: 190424_checkm_KW_SRR4342129** --> Run time 00:04:36, COMPLETED, ExitCode 0

## Metagenome annotation
- Date: 27/04/2019
- Program: Prokka
- Run on: UPPMAX
- Modules: bioinfo-tools, prokka

scripts: prokka_sbatch_SRR4342129.sh, prokka_sbatch_SRR4342133.sh

Submitted batch job 8636224: 190427_prokka_KW_SRR4342129 --> Run time 00:00:08, FAILED, ExitCode 2

Submitted batch job 8636225: 190427_prokka_KW_SRR4342129 --> Run time 02:23:19, COMPLETED, ExitCode 0

Submitted batch job 8636359: 190427_prokka_KW_SRR4342133 --> Run time 03:15:17, COMPLETED, ExitCode 0

- Date: 02/05/2019
- Program: Prokka
- Run on: UPPMAX
- Modules: bioinfo-tools, prokka

**Submitted batch job 8670568: 190502_prokka_KW_SRR4342129**  --> Run time 00:20:34, COMPLETED, ExitCode 0

**Submitted batch job 8670594: 190502_prokka_KW_SRR4342133**  --> Run time 00:48:59, COMPLETED, ExitCode 0

counting of hypothetical proteins:
`grep -c "hypothetical protein" prokka_SRR4342129_bin-4/annotation_SRR4342129_bin-4.faa`

## RNA Mapping
- Date: 12/05/2019
- Program: BWA
- Run on: UPPMAX
- Modules: bioinfo-tools, bwa

scripts: bwa_sbatch_SRR4342129_bin1.sh

Submitted batch job 8734755: 190512_bwa_KW_SRR4342129_bin1 --> Run time 00:01:02, COMPLETED, ExitCode 0

Submitted batch job 8735478: 190512_bwa_KW_SRR4342129_bin1 --> Run time 00:01:56, COMPLETED, ExitCode 0

- Date: 13/05/2019
- Program: BWA
- Run on: UPPMAX
- Modules: bioinfo-tools, bwa

scripts: bwa_sbatch_SRR4342129_bin2.sh, bwa_sbatch_SRR4342129.sh, bwa_sbatch_SRR4342133.sh

Submitted batch job 8744523: 190513_bwa_KW_SRR4342129_bin2 --> Run time 00:01:26, COMPLETED, ExitCode 0

Submitted batch job 8744639: 190513_bwa_KW_SRR4342129 --> Run time 00:09:00, COMPLETED, ExitCode 0 (wrong code)

**Submitted batch job 8745788: 190513_bwa_KW_SRR4342129** --> Run time 00:13:48, COMPLETED, ExitCode 0

**Submitted batch job 8747009: 190508_bwa_KW_SRR4342133** --> Run time 00:22:28, COMPLETED, ExitCode 0

## Phylogenetic Placement
- Date: 13/05/2019
- Program: Phylophlan
- Run on: UPPMAX
- Modules: bioinfo-tools, python, biopyhton, FastTree, muscle, usearch/5.2.32

Download of Phylophlan:
`wget https://bitbucket.org/nsegata/phylophlan/get/default.tar.gz`
`tar -xzvf default.tar.gz`

scripts: phylophlan_sbatch_SRR4342129.sh

Submitted batch job 8747011: 190513_phylophlan_KW_SRR4342129 --> Run time 00:00:13, FAILED, ExitCode 1

Submitted batch job 8747016: 190513_phylophlan_KW_SRR4342129 --> Run time 00:00:16, FAILED, ExitCode 127

Submitted batch job 8747177: 190513_phylophlan_KW_SRR4342129 --> Run time 00:00:52, FAILED, ExitCode 127

Submitted batch job 8747740: 190513_phylophlan_KW_SRR4342129 --> Run time 00:00:16, FAILED, ExitCode 1

- Date: 15/05/2019
- Program: Phylophlan
- Run on: UPPMAX
- Modules: bioinfo-tools, python, biopyhton, FastTree, muscle, usearch/5.2.32

`./phylophlan -i -t metagenome_29`
(failed)

- Date: 16/05/2019
- Program: Phylophlan
- Run on: UPPMAX
- Modules: bioinfo-tools, python, biopyhton, FastTree, muscle, usearch/5.2.32

`/phylophlan.py -i -t --nproc 4 metagenome_29`
(failed)

scripts: phylophlan_sbatch_SRR4342129.sh, phylophlan_sbatch_SRR4342133.sh

Submitted batch job 8796509: 190516_phylophlan_KW_SRR4342129 --> Run time 00:00:11, FAILED, ExitCode 127

Submitted batch job 8796729: 190516_phylophlan_KW_SRR4342129 --> Run time 08:00:12, TIMEOUT, ExitCode 0

Submitted batch job 8796855: 190516_phylophlan_KW_SRR4342133 --> Run time 08:00:38, TIMEOUT, ExitCode 0

- Date: 17/05/2019
- Program: Phylophlan
- Run on: UPPMAX
- Modules: bioinfo-tools, python, biopyhton, FastTree, muscle, usearch/5.2.32

scripts: phylophlan_sbatch_SRR4342129.sh

Submitted batch job 8805809: 190517_phylophlan_KW_SRR4342129 --> Run time 02:41:25, FAILED, ExitCode 1

Submitted batch job 8817923: 190517_phylophlan_KW_SRR4342129 --> Run time 02:57:54, FAILED, ExitCode 1

Submitted batch job 8826007: 190517_phylophlan_KW_SRR4342129 --> Run time 02:39:55, FAILED, ExitCode 1

- Date: 23/05/2019
- Program: Phylophlan
- Run on: UPPMAX
- Modules: bioinfo-tools, python, biopyhton, FastTree, muscle, usearch/5.2.32
scripts: phylophlan_sbatch_SRR4342129.sh, phylophlan_sbatch_SRR4342133.sh


**Submitted batch job 8901113: 190523_phylophlan_KW_SRR4342129** --> Run time 02:54:39, COMPLETED, ExitCode 0

**Submitted batch job 8916201: 190523_phylophlan_KW_SRR4342133** --> Run time 02:27:45, COMPLETED, ExitCode 0

## DNA Mapping

- Date: 25/05/2019, 26/05/2019
- Program: BWA
- Run on: UPPMAX
- Modules: bioinfo-tools, bwa

scripts: bwa_DNA_mapping_sbatch_SRR4342129.sh, bwa_DNA_mapping_sbatch_SRR4342133.sh

Submitted batch job 8941772: 190525_bwa_DNA_KW_SRR4342129 --> Run time 00:55:36, FAILED, ExitCode 1

Submitted batch job 8942305: 190525_bwa_DNA_KW_SRR4342129 --> Run time 04:14:10, COMPLETED, ExitCode 0

Submitted batch job 8943164: 190525_bwa_DNA_KW_SRR4342133 --> Run time 12:00:15, TIMEOUT, ExitCode 0
(ran until bin 19)

Submitted batch job 8944290: 190525_bwa_DNA_KW_SRR4342133 --> Run time 00:48:57, COMPLETED, ExitCode 0
(bin 20 + 21)

## Analysis of expression data

- Date: 26/05/2019
- Program: Samtools
- Run on: UPPMAX
- Modules: bioinfo-tools, samtools

scripts: sam_to_bam_sorted.sh

Submitted batch job 8944808: 190526_sam_to_bam_KW --> Run time 00:35:36, COMPLETED, ExitCode 0

Editing of .gff prokka files for HTSeq:
`sed '/##FASTA/Q' prokka_SRR4342133_bin-1/annotation_SRR4342133_bin-1.gff > prokka_SRR4342133_bin-1/annotation_SRR4342133_bin-1_out.gff`

- Date: 27/05/2019
- Program: HTSeq
- Run on: UPPMAX
- Modules: bioinfo-tools, htseq

scripts: htseq_sbatch_SRR4342129.sh, htseq_sbatch_SRR4342133.sh

Submitted batch job 8947741: 190527_htseq_KW_SRR4342129 --> Run time 00:10:18, COMPLETED, ExitCode 0

Submitted batch job 8948386: 190527_htseq_KW_SRR4342133 --> Run time 00:20:41, COMPLETED, ExitCode 0

**Submitted batch job 8948902: 190527_htseq_KW_SRR4342129** --> Run time 00:14:20, COMPLETED, ExitCode 0

**Submitted batch job 8948903: 190527_htseq_KW_SRR4342133** --> Run time 00:20:13, COMPLETED, ExitCode 0