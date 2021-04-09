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

## Questions from the student manual
1. **What is the structure of a FASTQC file?** The FASTQC returns a zip file and an HTML file for each fastq file that was tested. The HTML file can be opened in any browser and contains graphs and statistics for the quality of the reads, the base content, sequence length, sequence duplication, and adapter content. All are rated according to how "good" they are, but for example, the sequence duplication levels are rated as very bad, because they are high. This is true for DNA sequencing data because many duplicated sequences can indicate contamination in the sample, but for RNA reads duplication is completely normal, because there are many RNA strands for each gene depending on how highly it is expressed.
2. **How is the quality of the data stored in the fastq files?** A fastq file consists of four lines for each read: A sequence identifier, the sequence, a separator (+), and the quality scores for each base. They are letters because ASCII characters are used to represent the numbers, which are the probability that a base is sequenced incorrectly.
3. **How are paired-end reads identified?** The first line for each read is a sequence identifier as previously described. At the end of the identifier, there can be either /1 or /2 in different files (here P1 and P2), or there is another part of the identifier like described [here](https://help.basespace.illumina.com/articles/descriptive/fastq-files/) that identifies paired-end reads. In this case, they are separated by the filename, which can be `*_P1.fastq` for forward and `*_P2.fastq` for reverse reads.
4. **How is the quality of your data?** The quality of all reads is in the green area of the fastQC plot, which is for phred scores above 28. The score P is defined by the base error probabilities Q, with a score of 30 meaning the base call accuracy is 99.9%.
5. **What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses?** According to the FastQC halp, in a random library, the per sequence GC content should be normally distributed around a mean, but here it is not at all. The GC content is very low.


# Trimmomatic
Trimmomatic is also capable of multithreading, 2 threads are used here. No phred option is specified because trimmomatic can do it automatically since version 0.32 (here 0.36 was used). The parameters detailing the alignment were reused from a previous analysis with Illumina reads that were 150bp long, only adapted for the 100 bp long reads in this project. This results in:
* 2 seed mismatches
* 20 palindrome clip threshold
* 7 simple clip threshold
* 2 minimum adapter length
* `true` keep both reads
LEADING and TRAILING are used to remove low-quality bases from the beginning and end (specifying the min quality required to keep it, here 20 for both, the paper specified 17, but since the reads are pre-trimmed I wanted to make sure this new trim actually makes a difference), SLIDINGWINDOW performers a sliding window analysis (window length 5, min average quality 20), and MINLEN deletes reads entirely when they are below a minimum specified length (here 20)

Another fastQC analysis was performed after this with the same script as before, just a new input and output directory. It seemed the trimming worked, the adapter content is now almost nonexistent. The next step is the assembly
