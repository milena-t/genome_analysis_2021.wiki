I did not use SAMtools, since the STAR mapper had the option to directly return a sorted bam file.

* **What is the structure of a SAM file and how does it relate to a BAM file?** The samtools github provides a documentation for the SAM/BAM format specification [here](https://samtools.github.io/hts-specs/SAMv1.pdf). SAM files are separated into a header (lines start with @) and an alignment section, where one line describes one alignment. BAM files are sorted and indexed, so that alignments that overlap in the same section of the genome can be extracted.

* **What is the structure of vcf and bcf files?** vcf stands for variant calling format, it is used to describe variations in the genome, such as single nucleotide variations, indels or sequence variations. It is tab-separated into columns, some of them are: reference bases (to show the background against which the variations are compared), Alternate bases (the variations), and Variant quality (Phred quality of the alternatives).

* **How many SNPs and INDELS do you get?** 

* **How is the quality of those variants?**

* **What is the difference between variant quality, mapping quality, and the fastq quality?**

* **How are these variantes distributed along the genome?**

