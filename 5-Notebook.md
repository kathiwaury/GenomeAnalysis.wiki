## To Do
- metadata sheet for DNA
- upload manuals to UPPMAX
- for 23/05/19:
    - phylophlan not working
    - contig coverage = contig abundance?
    - workflow for extra analyses (abundance of organism: mapping of bin to assembly?)
    - contig numbers in bins okay? (very low)
- number of contigs: table instead of plot

- use .gff from prokka (but remove sequence at the end) and sam files from BWA for HTSeq

## Problems
- trimmomatic needs two input files for paired end reads, zip of RNA data contains forward and reverse read combined, trimmomatic not able to read it as two files
- batch scripts work only written in Kate (not Notepad); sbatch: error: Batch script contains DOS line breaks (\r\n), instead of expected UNIX line breaks (\n).
- genome assembly takes a lot longer than expected (>15 hours)
- disk usage is full if wrong assemblies are not deleted before starting new one
- metaquast is not working, internet connection is lost and programme is terminated
- annotation first ran on whole metagenome, repeated on bins
- problem before staring RNA mapping: work with combined or separate genome assemblies?
    - work with combined genomes assembly? --> repetition of all analyses starting from genome assembly (assembly, evaluation, binning, binning evaluation, annotation)
    - work with separate genomes assembly? --> comparison of two used samples difficult if we don't do analysis an the same combined genome assembly but two assemblies (RNA mapping etc.)
- phylophlan won't run if not installed in home directory

## Linux help
- ln -s [create soft link]
- rsync -r kwaury@rackham.UPPMAX.uu.se:~/path/on/uppmax /path/on/computer
- du -m --max-depth 1 | sort -rn [show disk usage sorted by file]
- ls -lsh [show file size]
- uquota [show allowed and used disk storage on Uppmax]  
- scancel "batch number" [cancel job]
- less "reads.fq.gz" [show content of zipped file]

## Links
**UPPMAX:**
- https://www.uppmax.uu.se/support/user-guides/slurm-user-guide/#tocjump_4772382060142797_1

**Megahit:** 
- https://github.com/voutcn/megahit/wiki 
- http://www.metagenomics.wiki/tools/assembly/megahit

**Quast:**
- http://quast.sourceforge.net/

**Prokka:**
- https://github.com/tseemann/prokka#invoking-prokka

**BWA/Samtools:**
- http://bio-bwa.sourceforge.net/bwa.shtml
- http://genomeast.igbmc.fr/wiki/doku.php?id=training:dudijon:mapping

**PhyloPhlan:**
- https://bitbucket.org/nsegata/phylophlan/wiki/Home