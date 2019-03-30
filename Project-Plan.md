## Overview

**Goals**

_What is the aim of your project? What question(s) do you want to answer with your research?_
- understand role of uncultivated plankton lineages in "dead zones"
- evaluate metabolism in absence/in low levels of oxidation
- phylogeny of found species

**Type of sample**

- samples collected at six different stations in the Gulf of Mexico (DO concentrations: 4 hypoxic, 2 oxic) 
- each sample contained 10 litres sea water
- samples were filtered, concentrated and DNA/RNA extracted

**Type of data**

_What types of data will you be handling? How much space do you need in order to store those data? (You might not know that in advance, but pay attention to this as you work and manage your available space!)_
- Illumina HiSeq 2000 sequencing of DNA and RNA samples
- generated 100 bp, paired-end reads (180 bp insert size)

## Analyses + Software

_What type of analyses will you perform in order to answer these questions? And in which order? Which softwares will you use?_
- Reads Quality Control (Software: FastQC)
- DNA assembly (Software: Megahit)
- Binning (Software: Metabat)
- Assembly evaluation (Software: CheckM/Quast) --> Bin evalution?
- (Functional) Annotation (Software: Prokka)
- Phylogenetic placement (Software: PhyloPhlan)
- Aligner (Software: BWA = Alignment viewer)
- Analyses of activity (no software usable)
 

## Time frame

**Checkpoints**

_What is the time frame for your project? Can you define some time checkpoints for when you should have finished certain analyses? When do you need to have finished running all the softwares so you can start to analyze the data?_
_Are there any time bottlenecks? If so, can you identify any analyses that will require longer times?_

Day    Hours   Deadline for                          Expected running time
29/3   2       Project Plan
4/4    4       
5/4    4       Reads Quality Control                 ~ 15 min
11/4   4       Assembly                              ~ 6 h (2 cores)
12/4   4       Binning                               < 30 min (2 cores)
24/4   4 
25/4   4       Bin quality assessment + annotation   ~ 2 h (2 cores) + ~ 1 h (2 cores)
2/5    4       RNA Mapping                           ~ 4-6 h (2 cores)
7/5    4       Phylogeny                             ~ 6 h (2 cores)
13/5   4
16/5   4
17/5   4
23/5   4
24/5   4

**Plan for long running time**

## Data Management Plan

_How will you organize your data?_

Proposed file organization (accoring to Data Managment presentation):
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