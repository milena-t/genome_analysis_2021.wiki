# Overview

## Goal
Bats are the only mammals capable of flight and the development of their forelimbs is very different from other mammals like mice. The goal of the project is to find genes and pathways that cause the development of bat wings, Specifically genes that are differentially expressed compared to the bat hindlimb or mice.

This is done by mapping RNA reads to a self-assembled genome. The RNA reads are sequenced using ILLUMINA sequencing and generate libraries with insert sizes of 5-6kb and 8-10kb.

# Workflow

The analysis will be carried out in the /home/milenatr directory, using a reference to the dataset (ln -s). First the quality of the data is assessed by running FastQC.

## Trimming the reads
The reads are trimmed using trimmomatic. The data for this project was already trimmed, and depending on the fastQC results, only a few samples need to be re-trimmed. FastQC is run again after the trimming. [quick start guide](http://www.usadellab.org/cms/?page=trimmomatic), [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf).

Trimmomatic can be used in paried-end mode, where the forward and reverse paired reads are used as input, and returns forward/reverse paired and forward/reverse unpaired files (4 in total). The output should directly be piped to a zipped file to save space. The paper did not mention any special parameters for trimmomatic, so I assume the default parameters for ILLUMINA reads were used

## Assembly
The paper used SOAPdenovo as an assembler, [Manual here](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). It is specifically designed to assemble Illumina GA short reads. The data is usually organized in multiple read sequence files generated from multiple libraries.

It uses a configuration file to tell the assembler where everything is. It has a section for global information and multiple library sections. Library information and the information of sequencing data generated from the library should be organized in the corresponding library section. Each library section starts with a tag [LIB]. Also, see the example config file in the manual. The kmer size used in the paper was 49.

### Assembly evaluation
None of the software listed in the student manual was mentioned in the article. The suggested tool from the student manual was [QUAST](http://quast.sourceforge.net/docs/manual.html), which assesses the quality without the need for a reference genome, and accepts multiple assemblies.


## Mapping
The paper used TopHat, but I was told before that it's old and shouldn't be used anymore. I have used HiSat before and it worked well. The student manual suggests BWA and STAR, but BWA can not handle an exon-intron structure, so only STAR remains.

## Structural annotation
The automated structural annotation usually makes mistakes and requires manual correction. 
Maker2 ([Citation](http://www.yandell-lab.org/publications/pdf/maker2.pdf), the article from publication, could not find a manual) was used for the annotation in the paper. 

The student manual lists two viable options (the third is only for prokaryotic genomes). The first is BRAKER (or BRAKER2?, [tutorial](https://bioinformaticsworkbook.org/dataAnalysis/GenomeAnnotation/Intro_to_Braker2.html#gsc.tab=0), [Citation](https://academic.oup.com/nargab/article/3/1/lqaa108/6066535)), which combines GeneMark-ET and AUGUSTUS and uses genomic RNASeq data to automatically generate full gene structure annotations in novel genomes. It is used on UPPMAX, the student manual lists several adjustments that need to be made before it works.

The second option is [EggNOGmapper](http://eggnog-mapper.embl.de/), which works in a web interface (There is a bug, see student manual before using).

## Homology search
Compare sequences at the gene level to homologous sequences by alignment with [blastn](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=tblastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome). It can be used to compare the assembled genome against a database. The article used relaxed blast settings (75% coverage, 80% identity, e-value cutoff at 5*10^-9). _I don't really understand what I am supposed to do with this, do I use the output?_
After the alignment, [Exonerate](https://www.ebi.ac.uk/about/vertebrate-genomics/software/exonerate-manual) was used to identify introns and exons.

The student manual suggests BWA or STAR. BWA is good for low-divergent reads and will be extensively used in the labs but it does not handle exon-intron structure, STAR also includes splice junctions.

## Post-mapping analyses 
Use the [Samtools](https://www.htslib.org/doc/) library.
potentially use a pipe to immediately move the output from the mapping to [samtools view](https://www.htslib.org/doc/samtools-view.html) and [samtools sort](https://www.htslib.org/doc/samtools-sort.html) (again see research training notes for specifics (arguments, etc)). The paper did not mention what was used.

## Read counting
Both the paper and the student manual recommend HTSeq. I used specifically [HTSeq-count](https://htseq.readthedocs.io/en/master/count.html)

## Expression analyses.
They are carried out in R with the count files generated by HTSeq, using the DESeq2 Package (part of Bioconductor)

## Visualization of the genomes
This is done using IGV
