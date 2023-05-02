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
> > > run1X1_220401_A00421_0429_AH3JCHDRX2_S1_L002_R1_001.fastq.gz\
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
Note that some of these files are single-end reads, like sample 1 in `run1_rna`, and some paired-end reads, like sample 8 in `run1_rna`. TMP accepts both types of reads. 

Here is an in-depth explanation of these file names

`run1X1_220401_A00421_0429_AH3JCHDRX2`**`_S1_L001_R1_`**`001.fastq.gz` (Sample1, Lane1, Read1)
`run1X1_220401_A00421_0429_AH3JCHDRX2`**`_S1_L002_R1_`**`001.fastq.gz` (Sample1, Lane2, Read1)
`run1X8_220722_A00421_0459_AHH3JFDRX2`**`_S8_L001_R1_`**`001.fastq.gz` (Sample8, Lane1, Read1)
`run1X8_220722_A00421_0459_AHH3JFDRX2`**`_S8_L001_R2_`**`001.fastq.gz` (Sample8, Lane1, Read2)

In the bolded section of each name, you can see the sample number, (`S1` or `S8`) the lane number (`L001` or `L002`), and the read number (`R1` or `R2`). The first two files are single-end reads because they are both read 1 (`R1`) and they don't have a corresponding read 2 (`R2`) file. The last two files are paired-end because they are from the exact same except for their read number. 

This is how TMP detects paired-end files. If every character in the file name is the same except for a `1` and `2` following and `R` they will be paired. For example, 

`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R`**`1`**`_001.fastq.gz`\
`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R`**`2`**`_001.fastq.gz`\
These two files would be paired because the only difference in the file name is the `1` and `2` directly following the `R`

`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L00`**`1`**`_R`**`1`**`_001.fastq.gz`\
`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L00`**`2`**`_R`**`2`**`_001.fastq.gz`\
These two files would not be paired because even though they are read1 and read2 files, they belong to different lanes.

It is ok if your file names do not follow all the same conventions.

However, _**it is very important to note**_, all of your fastq files must contain an `R` followed directly by a `1` or `2`. If they do not, TMP will not be able to detect your fastq files, as it automatically tries to look for paired files.

