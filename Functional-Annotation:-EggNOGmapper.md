[EggNOGmapper](http://eggnog-mapper.embl.de/) is a web interface for functional annotation of protein fasta files. 

# Generate the protein fasta file from GFF

A protein fasta file can be generated from the structural annotation (gff file) and the reference genome (or the assembly) using the [gffread](http://ccb.jhu.edu/software/stringtie/gff.shtml#gffread_ex) function, which is part of cufflinks (version 2.2.1).

The program returns a long output file with many warnings for the fasta records that it can't find, but it still runs fine and returns a complete genome fasta. I tried a short manual search (using the pattern search function of 'less') for the apparently nonexistent records to verify that they are truly not in any of the example scaffolds (and it's not just a problem with the program), and they are not. However, there are only 24 sequences in the returned fasta file, but I don't know what to do about that. 

Both the scaffold and the .gff file were provided for me (since my assembly quality was very low, and BRAKER had a bug), so it is very unlikely that there was an error in the generation of those files.

# Run EggNOGmapper

I copied the fasta file to my private computer with `rsync`, and then loaded it into the EggNOGmapper web server. I used the "Auto adjust perquery (RECOMMENDED)" setting for Taxonomic shape, and "Transfer annotations from one-to-one orthology only" for Orthology restrictions, and specified no advanced options. 

The student manual says there is a bug when retrieving the best hit with 'Diamond', and that 'HMM' should be used instead, but I can't find the setting for this.

(The mapping questions are on a separate page)


