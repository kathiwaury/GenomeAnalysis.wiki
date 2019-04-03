## Overview

**Goals**

_What is the aim of your project? What question(s) do you want to answer with your research?_
- understand role of uncultivated plankton lineages in "dead zones"
- evaluate metabolism in absence/in low levels of oxidation
- phylogeny of found species

**Type of sample**

- samples collected at six different stations in the Gulf of Mexico (DO concentrations: 4 hypoxic, 2 oxic) 
- each sample contained 10 liters of sea water
- samples were filtered, concentrated and DNA/RNA extracted, purified

**Type of data**

_What types of data will you be handling? How much space do you need in order to store those data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)_
- Illumina HiSeq 2000 sequencing of DNA and RNA samples
- generated 100 bp, paired-end reads (180 bp insert size)

## Analyses + Software

_What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use?_
- Reads Quality Control (Software: FastQC)
- Trimming of RNA (Software: Trimmomatic)
- DNA assembly (Software: Megahit)
- Binning (Software: Metabat)
- Assembly evaluation (Software: CheckM/Quast)
- (Functional) Annotation (Software: Prokka)
- Phylogenetic placement (Software: PhyloPhlan)
- RNA Mapping (Software: BWA = Alignment viewer)
- Analyses of activity (no software usable)
 

## Time frame

**Checkpoints**

_What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?_
_Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?_

* Reads Quality Control + Trimming of RNA
  * Program: FastQC / Trimmomatic
  * Expected running time: ~ 15 min / unknown
  * Deadline: **05/04/19**

* Metagenome Assembly
  * Program: Megahit
  * Expected running time: ~ 6 h (2 cores)
  * Deadline: **12/04/19**

* Binning
  * Program: Metabat
  * Expected running time: < 30 min (2 cores)
  * Deadline: **24/04/19**

* Quality check of assembly and bins
  * Program: Quast / CheckM
  * Expected running time: ~ 45 min (2 cores) / ~ 2 h (2 cores)
  * Deadline: **02/05/19**

* Functional annotation
  * Program: Prokka
  * Expected running time: ~ 1 h (2 cores)
  * Deadline: **02/05/19**

* Analyses of activity of different bins by RNA Mapping
  * Program: BWA
  * Expected running time: ~ 4-6 h (2 cores)
  * Deadline: **07/05/19**

* Basic phylogenetic placement of bins
  * Program: PhyloPhlan
  * Expected running time: ~ 6 h (2 cores)
  * Deadline: **13/05/19**


**Plan for long running time**

Analyses with longest expected running time: Metagenome assembly, RNA Mapping and Phylogenetic placement

## Data Management Plan

_How will you organize your data?_

Proposed file organization (accoring to Data Management presentation):
* Data
  * Meta
  * Raw (**no editing**)
  * Primary
* Documents
  * Manuals
  * Related papers
* Intermediate (can be deleted)
* Logs
* Notebooks
* Results
  * Figures
  * Reports
  * Tables
* Scratch (can be deleted)

**“Your primary collaborator is yourself six months from now, and your past self doesn’t answer e-mails.”**