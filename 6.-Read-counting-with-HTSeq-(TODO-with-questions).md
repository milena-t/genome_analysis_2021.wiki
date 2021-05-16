# Running HTSeq

According to the student manual, htseq should be run with one core and not take longer than 5 minutes. [Here](https://htseq.readthedocs.io/en/master/count.html) is the documentation for htseq count.
 
The specifications I used were:
* `-f bam` the input files are in bam format
* `-r pos` the data has been sorted by position
* `-s yes` The data is from a strand-specific assay
* `-a 10` skip all reads with a alignment quality lower than 10 (default value)
* `-i ID` The attribute in the gff file to be used as feature ID

The output files were named according to the input bam files with the IDs, for example `RR1719013_`.

# Results

The counting results in a tab separated file for each input bam, with the first column being the gene ID and the second the hits for that gene. Since there was an error in the mapping step which I do not have time to fix, I only had bam files for half of the runs (just developmental stage CS15, as seen [here](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP051253&o=acc_s%3Aa)).
The top 20 hits can be extracted with: `cut -f2 RR1719013_ | sort -gr | head -n20` (to check if the counting worked).



# Questions from the student manual

* **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?** Most genes are not expressed. With the command described above to see the top 20 counts, you can see that the last 5 (for RR1719013_) are already 0, which leads to the assumption that most genes are not expressed. Whether a gene is expressed or not can be judged by comparing biological replicates, the experiment association for the sample names can be found [here](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP051253&o=acc_s%3Aa), where we can see that there are three biological replicates per sample. It seems logical to me to set a gene as expressed when there is more than one read found, either across multiple replicates (1 read in A and one in B , while none in C for the same conditions), or in one replicated (two in A, with 0 in B and C), while less (1 in A with 0 in B and C) would not be counted as expressed.

