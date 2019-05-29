## 04/04/2019
- got familiar with directory structure on Uppmax
- created soft links for the project data to my home directory
- reads quality control for trimmed DNA + untrimmed RNA
- assembly of metadata spreadsheet

## 05/04/2019
- created new soft link for changed raw data (split untrimmed RNA sequences)
- reads quality control for changed raw data (split untrimmed RNA sequences)
- trimming of RNA
- reads quality control of trimmed RNA
- assessment of quality control results
- created batch script (megahit_sbatch.sh) for genome assembly
- submitted batch script (megahit_sbatch.sh) to Uppmax (11:30AM), retry (11:45), retry (11:55), retry (19:20), retry (19:25)

 ## 06/04/2019
- edited batch script (megahit_sbatch.sh) for genome assembly
- submitted batch script (megahit_script_SRR4342129.sh, megahit_script_SRR4342133.sh) to Uppmax (18:55, 19:00)
- created local github repository on solander computer

 ## 07/04/2019
- edited batch script (megahit_sbatch_SRR4342133.sh) for genome assembly
- submitted batch script (megahit_sbatch_SRR4342133.sh, megahit_sbatch_SRR4342129.sh) to Uppmax (11:10, 15:25)

 ## 11/04/2019
- evaluation of genome assembly using metaquast, crashed twice (skipped for now)
- binning of DNA assemblies using MetaBat

 ## 24/04/2019
- retry metaquast assembly evalution with batch script (metaquast_sbatch_SRR4342129.sh, metaquast_sbatch_SRR4342133.sh) submitted to Uppmax (9:55, 12:15)
- created batch scripts (checkm_sbatch_SRR4342129.sh, checkm_sbatch_SRR4342133.sh)
- submitted batch script for binning evaluation (checkm_sbatch_SRR4342129.sh) to Uppmax (10:30), retry (10:45), retry (10:50), retry (11:15), retry (12:00)
- submitted batch script for binning evaluation (checkm_sbatch_SRR4342133.sh) to Uppmax (11:20)

## 27/04/2019
- created batch scripts for metagenome annotation (prokka_sbatch_SRR4342129.sh, prokka_sbatch_SRR4342133.sh)
- submitted batch script for annotation (prokka_sbatch_SRR4342129.sh) to Uppmax (16:55), retry (17:00)
- submitted batch script for annotation (prokka_sbatch_SRR4342133.sh) to Uppmax (20:00)

## 02/05/2019
- edited batch scripts for metagenome annotation (prokka_sbatch_SRR4342129.sh, prokka_sbatch_SRR4342133.sh)
- submitted batch script for annotation (prokka_sbatch_SRR4342129.sh, prokka_sbatch_SRR4342133.sh) to Uppmax (15:05, 15:05)

## 07/05/2019
- created batch scripts for RNA Mapping (bwa_sbatch_SRR4342129.sh, bwa_sbatch_SRR4342133.sh)
- discussion about further project work (repeat steps starting from metagenome assembly again // continue with two separate assemblies for two DNA samples, see Notebook for further comments)

## 12/05/2019
- edited batch scripts for RNA Mapping for only first bin (bwa_sbatch_SRR4342129_bin1.sh, bwa_sbatch_SRR4342133_bin1.sh)
- submitted batch script for RNA Mapping (bwa_sbatch_SRR4342129_bin1.sh) to Uppmax (14:10) with trimmed RNA paired reads
- edited batch scripts for RNA Mapping for only first bin with untrimmed RNA instead (bwa_sbatch_SRR4342129_bin1.sh)
- submitted batch script for RNA Mapping (bwa_sbatch_SRR4342129_bin1.sh) to Uppmax (15:20) with untrimmed RNA

## 13/05/2019
- edited batch scripts for RNA Mapping for only second bin (back to trimmed RNA)
- submitted batch script for RNA Mapping (bwa_sbatch_SRR4342129_bin2.sh) to Uppmax (15:45)
- submitted batch script for all RNA Mapping (bwa_sbatch_SRR4342129.sh, bwa_sbatch_SRR4342133.sh) to Uppmax (16:05, 17:25)
- created batch scripts for phylogenic placement (phylophlan_sbatch_SRR4342129.sh)
- copied .fa and .faa files from bins into input file for Phylophlan (only metagenome_29)
- submitted batch script for phylogenic placement (17:20), retry (17:30), retry (17:40), retry (17:55)

## 14/05/2019
- added outline of Interpretation wiki page
- reinstalled Phylophlan, copied .fa and .faa files from bins into input file for Phylophlan (only metagenome_29)

## 15/05/2019
- phylogenetic placement of SRR4342129 bins (failed)
- edited Interpretation wiki page

## 16/05/2019
- phylogenetic placement of SRR4342129 bins (failed)
- edited batch scripts for phylogenic placement (phylophlan_sbatch_SRR4342129.sh, phylophlan_sbatch_SRR4342133.sh)
- submitted batch script for phylogenic placement (phylophlan_sbatch_SRR4342129.sh) to Uppmax (13:20), retry (13:35)
- copied .fa and .faa files from bins into input file for Phylophlan (only metagenome_33)
- submitted batch script for phylogenic placement (phylophlan_sbatch_SRR4342133.sh) to Uppmax (13:40)
- added a custom sidebar 

## 17/05/2019
- transfer of result files from uppmax to solander account, deletion of files on uppmax (bwa results)
- submitted batch script for phylogenic placement (phylophlan_sbatch_SRR4342129.sh) to Uppmax (10:45), retry (14:20), retry (19:25)

## 19/05/2019
- uploaded results for interpretation to Github
- added interpretation for Reads quality control 

## 21/05/2019
- added interpretation for metagenome assembly

## 22/05/2019
- added interpretation for binning

## 23/05/2019
- edited interpretation for binning
- edited batch scripts for phylogenetic placement (phylophlan_sbatch_SRR4342129.sh, phylophlan_sbatch_SRR4342133.sh)
- submitted batch script for phylogenetic placement (phylophlan_sbatch_SRR4342129.sh) to Uppmax (14:10)
- submitted batch script for phylogenetic placement (phylophlan_sbatch_SRR4342133.sh) to Uppmax (22:20)

## 24/05/2019
- visulaized trees on iTOL
- added interpretation for phylogenetic placement

## 25/05/2019
- edited interpretation for phylogenetic placement
- created/edited batch script for DNA mapping (bwa_DNA_mapping_sbatch_SRR4342129.sh, bwa_DNA_mapping_sbatch_SRR4342133.sh)
- submitted batch script for DNA mapping (bwa_DNA_mapping_sbatch_SRR4342129.sh) to Uppmax (18:10), retry (21:35)

## 26/05/2019
- submitted batch script for DNA mapping (bwa_DNA_mapping_sbatch_SRR4342133.sh) to Uppmax (8:50)
- created batch scripts for sorted BAM file creation (sam_to_bam_sorted.sh)
- submitted batch script for sorted BAM file creation (sam_to_bam_sorted.sh) to Uppmax (23:50)

## 27/05/2019
- edited .gff files from Prokka for use with HTSeq
- created batch scripts for expression analysis (htseq_sbatch_SRR4342129.sh, htseq_sbatch_SRR4342133.sh)
- submitted batch script for expression analysis (htseq_sbatch_SRR4342129.sh) to Uppmax (11:25), retry (12:35)
- submitted batch script for expression analysis (htseq_sbatch_SRR4342133.sh) to Uppmax (12:05), retry (12:35)

## 29/05/2019
- edited interpretation

## 30/05/2019