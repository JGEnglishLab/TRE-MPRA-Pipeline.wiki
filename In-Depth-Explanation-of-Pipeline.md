# Creating Snakemake files

Each time TMP_empirical.py is run. A new directory is created in the `runs/` directory that contains a Snakemake file, and all the necessary files and directories to run said Snakemake file. The following are the steps run by the Snakemake file.

## trim_fastqs

### input:
file_info.csv is...

### output:
fastqs_trimmed.txt
just.....

## join_fastqs

## count_barcodes

## make_starcode_input

## run_starcode

## analyze_starcode

## make_dna_and_rna_samples

## make_mpra_input

## create_alphas