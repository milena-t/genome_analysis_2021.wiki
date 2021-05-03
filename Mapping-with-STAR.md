The student manual suggests [STAR](https://hbctraining.github.io/Intro-to-rnaseq-hpc-O2/lessons/03_alignment.html) for the mapping. It was recommended to do each library individually (since other wise it might use too much RAM) instead of supplying them to one STAR run at once. (Also using HISAT2 is probably not a good idea since it may use a different file header which confuses breaker later)

The RNAseq reads are already trimmed, but if they weren't the same script that trimmed the reads for the assembly could be used. It is currently modified for the correct filepath. 

# STAR specifications

* `--runThreadN 2` Number of threads
* `--runMode genomeGenerate` _TODO what does that mean?_
* `--genomeDir` The path where the genome index is saved
* `--genomeFastaFiles` path to the fasta file fo the genome
* `--sjdbGTFfile` wtf where am I supposed to get that