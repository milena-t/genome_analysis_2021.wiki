# Project plan

## Overview
Bats are the only mammals capable of flight and the development of their forelimbs is very different from other mammals like mice. The goal of the project is to find genes and pathways that cause the development of bat wings, Specifically genes that are differentially expressed compared to the bat hindlimb or mice.

This is done by mapping RNA reads to a self-assembled genome. The RNA reads are sequenced using ILLUMINA sequencing and generate libraries with insert sizes of 5-6kb and 8-10kb.

## Trimming the reads
First, do a quality control using FastQC, then trim the reads using trimmomatic and then check if the trimming has worked with another FastQC analysis. 

The data for this project was already trimmed, and depending on the fastQC results, only few samples need to be re-trimmed

*Question: no multiQC?* 


## Assembly
SOAPdenovo 

## Structural annotation
Maker2


