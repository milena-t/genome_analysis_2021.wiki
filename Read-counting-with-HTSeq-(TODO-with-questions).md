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

The counting results in a tab separated file for each input bam, with the first column being the gene ID and the second the hits for that gene.
The top 20 hits can be extracted with: `cut -f2 RR1719013_ | sort -gr | head -n20` (to check if the counting worked).



# Questions from the student manual

* **What is the distribution of the counts per gene? Are most genes expressed? How many counts would indicate that a gene is expressed?**

