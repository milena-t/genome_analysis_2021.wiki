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
