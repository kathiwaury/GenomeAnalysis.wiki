## To Do
- genome assembly evaluation
- binning
- metadata sheet for DNA
- upload manuals to UPPMAX

## Batch jobs
**05/04/19**
- Submitted batch job: 190405_megahit_KW 8429826 --> Exit code 2 (option -k not recognized)
- Submitted batch job: 190405_megahit_KW 8430079 --> Exit code 2 (Output directory /home/kwaury/results/megahit/ already exists, please change the parameter -o to another value to avoid overwriting.)
- Submitted batch job: 190405_megahit_KW 8430184 --> Exit code 0 (Time out)
- Submitted batch job: 190405_megahit_KW 8443443 --> Exit code 2 (Output directory /home/kwaury/results/megahit/ already exists, please change the parameter -o to another value to avoid overwriting.)
- Submitted batch job: 190405_megahit_KW 8443501 --> Exit code 0 (Time out)

**06/04/19**
- Submitted batch job: 190406_megahit_KW_SRR4342129 8449613 
- Submitted batch job: 190406_megahit_KW_SRR4342133 8449617

**07/04/19**
- Submitted batch job: 190407_megahit_KW_SRR4342133 8450136 --> Run time 04:02:27, COMPLETED, ExitCode 0
- Submitted batch job: 190407_megahit_KW_SRR4342129 8450420 --> Run time 02:45:23, COMPLETED, ExitCode 0


## Problems
- trimmomatic needs two input files for paired end reads, zip of RNA data contains forward and reverse read combined, trimmomatic not able to read it as two files
- batch scripts work only written in Kate (not Notepad); sbatch: error: Batch script contains DOS line breaks (\r\n), instead of expected UNIX line breaks (\n).
- genome assembly takes a lot longer than expected (>15 hours)
- disk usage is full if wrong assemblies are not deleted before starting new one
- metaquast is not working, internet connection is lost and programme is terminated

## Linux help
- mkdir: create new directory
- mv: move files or rename files
- cd: change directory
- ln -s: create soft link

- rsync -r kwaury@rackham.UPPMAX.uu.se:~/path/on/uppmax /path/on/computer
- du -m --max-depth 1 | sort -rn [show disk usage sorted by file]
- ls -lsh [show file size]
- uquota [show allowed and used disk storage on Uppmax]  

## Links
**UPPMAX:**
- https://www.uppmax.uu.se/support/user-guides/slurm-user-guide/#tocjump_4772382060142797_1

**Megahit:** 
- https://github.com/voutcn/megahit/wiki 
- http://www.metagenomics.wiki/tools/assembly/megahit

**Quast:**
- http://quast.sourceforge.net/
