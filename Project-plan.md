# Overview

## Goal
Bats are the only mammals capable of flight and the development of their forelimbs is very different from other mammals like mice. The goal of the project is to find genes and pathways that cause the development of bat wings, Specifically genes that are differentially expressed compared to the bat hindlimb or mice.

This is done by mapping RNA reads to a self-assembled genome. The RNA reads are sequenced using ILLUMINA sequencing and generate libraries with insert sizes of 5-6kb and 8-10kb.

# Workflow

The analysis will be carried out in the /home/milenatr directory, using a reference to the dataset (ln -s). First the quality of the data is assessed by running FastQC.

## Trimming the reads
The reads are trimmed using trimmomatic. The data for this project was already trimmed, and depending on the fastQC results, only a few samples need to be re-trimmed

## Assembly
The paper used SOAPdenovo as an assembler, [Manual here](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). It is specifically designed to assemble Illumina GA short reads. The data is usually organized in multiple read sequence files generated from multiple libraries.

It uses a configuration file to tell the assembler where everything is. It has a section for global information and multiple library sections. Library information and the information of sequencing data generated from the library should be organized in the corresponding library section. Each library section starts with a tag [LIB]. Also, see the example config file in the manual. The kmer size used in the paper was 49

### Assembly evaluation
None of the software listed in the student manual was mentioned in the article. The suggested tool was [QUAST](http://quast.sourceforge.net/docs/manual.html), which assesses the quality without the need for a reference genome, and accepts multiple assemblies.

## Structural annotation
Maker2 ([Citation](http://www.yandell-lab.org/publications/pdf/maker2.pdf), [Manual]())


