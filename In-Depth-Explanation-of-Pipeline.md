# Creating Snakemake files

Each time TMP_empirical.py is run. A new directory is created in the `runs/` directory that contains a Snakemake file, and all the necessary files and directories to run said Snakemake file. The following are the steps run by the Snakemake file.

## trim_fastqs

### input: file_info.csv
file_info.csv is created by TMP_empirical.py. It contains the path to each fastq file and a boolean stating if that file must be joined or not. TMP_empirical.py automatically finds which file names should be joined by looking for file names that are the same except for an `R1` vs. `R2`.

### output: fastqs_trimmed.txt
This is an empty text file to tell Snakemake that this step is complete.

### script: fastq_trim_SM.py
It loops through all of the files that will later be joined and trims them using trim_galore. Single-end read files will not be trimmed or joined. The point of the trimming is to ease the joining process.

## join_fastqs

### input: fastqs_trimmed.txt
Also uses a csv file names `joined_files/matching_names.csv` created by TMP_empirical.py. This file contains the names that will be used for joined files.
### output: fastqs_joined.txt
This is an empty text file to tell Snakemake that this step is complete.\
Also creates a directory called `un_files`. This contains files that have the un-joined reads from read 1 and read2.\
Also creates a csv file named `joined_files/merge_stats.csv`. This file contains the number of reads that were joined and the number of reads that were not joined from read 1 and read 2. 
### script: fastq_join_SM.py
Loops through files that need to be joined and joins them. The joined files are written in the `joined_files` directory.


## count_barcodes

## make_starcode_input

## run_starcode

## analyze_starcode

## make_dna_and_rna_samples

## make_mpra_input

## create_alphas