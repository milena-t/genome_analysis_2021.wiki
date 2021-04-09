# preparation
For time reasons, only one scaffold from the provided four is chosen, in this case, the directory "sel1". A soft link is created to the trimmed rna_seq reads in that directory because they are relevant for the first part of this analysis, but they are too large to move. 

`ln -s /proj/g2021012/2_Eckalbar_2016/sel1/rna_seq_data/trimmed ./rna_s1_trim/ `

This command is executed in a separate directory outside of the GitHub clone, just for the links to the raw data. The other data (chipseq and wgs) are cloned later when they are needed.

# FastQC
The reads are already trimmed but potentially not in an adequate way, so a FastQC analysis is performed to judge the quality. The FastQC command is structured as follows: 
`fastqc [arguments] seqfile1 .. seqfileN `
 
The output directory here is in documents, namely /home/milenatr/private/genome_analysis_2021/documents/fastQC_first (because it is the first FastQC performed before the trimming), it is specified using `-o`. FastQC is also capable of multithreading using the `-t` argument, so on core, a maximum of 19 threads can be used. The format is set to fastq using the `-f` option, but the files don't need to be unzipped.

This means the final command will then be:

```
fastqc -o /home/milenatr/private/genome_analysis_2021/documents/fastQC_first -f fastq -t 19 /home/milenatr/private/genome_analysis_data/rna_s1_trim/trimmed/*.fastq.gz
```

The FastQC files were summarized with MultiQC, which takes no arguments except a directory that contains the fastQC results. The command was:

```
module load MultiQC/1.9
multiqc /home/milenatr/private/genome_analysis_2021/documents/fastQC_first
```

# Trimmomatic
Trimmomatic is also capable of multithreading, 2 threads are used here. No phred option is specified because trimmomatic can do it automatically since version 0.32 (here 0.36 was used). The parameters detailing the alignment were reused from a previous analysis with Illumina reads that were 150bp long, only adapted for the 100 bp long reads in this project. This results in:
* 2 seed mismatches
* 20 palindrome clip threshold
* 7 simple clip threshold
* 2 minimum adapter length
* `true` keep both reads
LEADING and TRAILING are used to remove low-quality bases from the beginning and end (specifying the min quality required to keep it, here 20 for both, the paper specified 17, but since the reads are pre-trimmed I wanted to make sure this new trim actually makes a difference), SLIDINGWINDOW performers a sliding window analysis (window length 5, min average quality 20), and MINLEN deletes reads entirely when they are below a minimum specified length (here 20)

Another fastQC analysis was performed after this with the same script as before, just a new input and output directory. It seemed the trimming worked, the adapter content is now almost nonexistent. The next step is the assembly
