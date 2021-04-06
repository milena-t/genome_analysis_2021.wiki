# preparation
For time reasons, only one scaffold from the provided four is chosen, in this case, the directory "sel1". A soft link is created to the trimmed rna_seq reads in that directory because they are relevant for the first part of this analysis, but they are too large to move. 

`ln -s /proj/g2021012/2_Eckalbar_2016/sel1/rna_seq_data/trimmed ./rna_s1_trim/ `

This command is executed in a separate directory outside of the GitHub clone, just for the links to the raw data. The other data (chipseq and wgs) are cloned later when they are needed.

# FastQC
The reads are already trimmed but potentially not in an adequate way, so a FastQC analysis is performed to judge the quality. 
 