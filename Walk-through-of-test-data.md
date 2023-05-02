If you would like to run through TMP using some test data download and unzip the test_data.gz file.

# Explanation of files

> test_data
> > run1_dna
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L002_R1_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L002_R2_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L001_R1_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L001_R2_001.fastq.gz\
> > > etc.
> > 
> > run1_rna
> > > run1X1_220401_A00421_0429_AH3JCHDRX2_S1_L001_R1_001.fastq.gz\
> > > run1X1_220401_A00421_0429_AH3JCHDRX2_S1_L001_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R2_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L002_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L002_R2_001.fastq.gz\
> > > etc.
> > 
> > spike-ins.txt\
> > run1.tsv\
> > run1_dna_map.tsv

## Fastq files in run1_rna and run1_dna

Note that these are raw fastq files after demultiplexing. It is not necessary to split RNA and DNA fastq files into separate directories. Either option (having all fastq files in 1 directory, or splitting into a DNA and RNA directory) is perfectly fine, and both make sense depending on the needs of the user. 

### Sample numbers
The sample number can be seen in each file here `_S{}_`. TMP will automatically look for a number following `S` to detect a sample number. If your files have a different format, for example, `run1_220722_A00421_0459_AHH3JFDRX2_sample42_L002_R1_001.fastq.gz` you would need to use the `-sr` flag to specify a new regex pattern to detect sample numbers from file names. For example, using `-sr sample` would automatically detect 42 as the sample number for the file `run1_220722_A00421_0459_AHH3JFDRX2_sample42_L002_R1_001.fastq.gz`

### Paired files
Note that 



