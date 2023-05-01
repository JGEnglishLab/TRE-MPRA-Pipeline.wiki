# Welcome to the TMP wiki!

TRE massively parallel reporter assay pipeline (TMP) was designed to allow users to be able to analyze their own fastq files after performing Massively Parallel Reporter Assays (MPRA) studies using the TRE library from the [English lab](https://www.english.biochem.utah.edu/). This pipeline relies heavily on [MPRAnalyze](https://www.bioconductor.org/packages/release/bioc/html/MPRAnalyze.html).

# Workflow 

The general work flow of TMP is as follows. For each of your runs, you will run TMP_empirical.py. This will generate the alpha results for all of the treatment typs of that particular run. After running TMP_empirical.py for each of your runs, run TMP_comparative.py to create and run comparisons. TMP_comparative.py allows you to run pairwise comparisons (a baseline vs. a stimulated treatement) and multivareate comparisons (more than 2 treatmens). The results from the comparisons will be found in the multi_comparitive_results/ and pairwise_comparitive_results/ directories.


[Here are instructions for setting up TMP and required dependencies](https://github.com/JGEnglishLab/TMP/wiki/Set-up)

[Here are flags for TMP_empirical.py](https://github.com/JGEnglishLab/TMP/wiki/Flags-TMP_empirical.py)

[Here are flags for TMP_comparative.py](https://github.com/JGEnglishLab/TMP/wiki/Flags-TMP_comparative.py)