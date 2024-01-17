
## Set Up

### Required Dependencies
TMP has a few dependencies required to run. If you do not want to download these software, we highly recommend using the docker image we've created that will include all of the needed dependencies. Follow the link to this [github](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker) for instructions on how to download and run the docker image.


* [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
  * Miniconda will be used to download Starcode, Trim-Galore, and Snakemake
  * (See set up section for more details on setting up a conda environment)
* [Starcode](https://anaconda.org/bioconda/starcode) (starcode-v1.4 2021-09-22)
* [Trim-galore](https://anaconda.org/bioconda/trim-galore) (version 0.6.10)
* [ea-utils](https://expressionanalysis.github.io/ea-utils/)
  * Once it has been downloaded and built (see additional [instructions](https://github.com/ExpressionAnalysis/ea-utils/blob/wiki/Compiling.md))you must add it to your path.
  * [Here](https://gist.github.com/nex3/c395b2f8fd4b02068be37c961301caa7) are some instructions on how to add something to your path if you are unfamiliar.
* [R](https://www.r-project.org/)
  * R will require the following packages
    * tidyverse
    * dplyr
    * testit
    * png
    * ggplot
    * stringr
    * BiocParallel
    * MPRAnalyze
* Python 3.9.7
  * Python will require the following packages
    * numpy
    * pandas
    * biopython
    
### Set Up

* General 
  * Clone the repository into the desired location
  * In the cloned repo go to the /barcode_map_data directory and unzip the finalBarcodeMap.csv.zip file
* Setting up a conda environment
  * Set up a new environment `conda create -y -n tmp_env`
  * Activate your new environment `conda activate tmp_env`
  * Run the following commands
    * `conda install python=3.9.7`
    * `conda install -c bioconda trim-galore`
    * `conda install -c bioconda starcode`
    * `conda install -c bioconda snakemake`