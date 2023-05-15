# Welcome to the TMP wiki!

TRE-MPRA-Pipeline (TMP) was designed to allow users to be able to analyze their own fastq files after performing Massively Parallel Reporter Assays (MPRA) studies using the TRE library from the [English lab](https://www.english.biochem.utah.edu/). This pipeline relies heavily on [MPRAnalyze](https://www.bioconductor.org/packages/release/bioc/html/MPRAnalyze.html).

# Workflow 

The general workflow of TMP is as follows. For each of your runs, you will run TMP_empirical.py. This will generate the empirical results for all of the treatment types of that particular run. After running TMP_empirical.py for each of your runs, run TMP_comparative.py to create and run comparisons. TMP_comparative.py allows you to run pairwise comparisons (a baseline vs. a stimulated treatment) and multivariate comparisons (more than 2 treatments). 


[Here are instructions for setting up TMP and required dependencies](https://github.com/JGEnglishLab/TMP/wiki/Set-up)

We recommend running the test data to make sure you have set everything up correctly. See the following [walk-through](https://github.com/JGEnglishLab/TRE-MPRA-Pipeline/wiki/Walk-through-of-test-data) for details.

Here you can find an [in depth explanation of the pipeline](https://github.com/JGEnglishLab/TRE-MPRA-Pipeline/wiki/In-Depth-Explanation-of-Pipeline), [flags for TMP_empirical.py](https://github.com/JGEnglishLab/TMP/wiki/Flags-TMP_empirical.py) and the [flags for TMP_comparative.py](https://github.com/JGEnglishLab/TMP/wiki/Flags-TMP_comparative.py)



