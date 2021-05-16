# Assembly
Since the assembly with SOAPdenovo did not go well, I will try [Spades](http://cab.spbu.ru/files/release3.14.0/manual.html), which also works with paired-end reads. The student manual mentions that Spades should be run with just one kmer size (while it uses several by default), and without the --careful option to limit memory use and computing time. The error correction part can also be skipped (even though it will increase memory use)

In the command line interface, spades can only use up to nine different paired-end libraries, but in the data, there are 18. More input files can be specified with the [YAML data set file](http://cab.spbu.ru/files/release3.14.0/manual.html#yaml). Since we have RNAseq data, `rnaspades` was used (specifically rnaspades, not the normal spades with the -rna option).

The options used were:
* `--only-assembler` to skip the error correction
* `--dataset read_library.yaml` for the yaml library with the reads
* `-t` for the number of threads, default is 16, the student manual says 1-7 days for 6.
* `-m` which limits the amount of RAM (GB). Uppmax allows 15, but I am not sure whether this includes or excludes exactly 15GB, so I used 14.
* `--tmp-dir $SNIC_TMP` for temporary files (that are only generated for the error correction, but in case the documentation is outdated here, I still decide to use it)
* `-k` comma separated list of kmer sizes, here only 49

## Spades output
Spades returns one file with contigs and one with scaffolds in fasta format, the assembly graph in two formats, and the path through the assembly graph that results in the scaffolds or contigs file. The output is explained in detail in the log file, transcripts.fasta is the file containing the contigs. It still took only 3 minutes, I really don't know what I am doing wrong

# Results
**The assembly process did not finish!** Spades quit after 2 hours because it exceeded the RAM limit (did not use the option -m yet) and I chose not to rerun for now since we are supposed save core hours. Maybe I will again at the end of the project.


