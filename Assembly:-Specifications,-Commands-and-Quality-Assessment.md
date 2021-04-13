This step of the process is split into basic and extra analyses, and at the end the questions from the lab manual are answered.

# Basic analyses

## SOAPdenovo config file
SOAPdenovo uses a config file to specify some parameters for the assembly. Most are left as they are in the example config file that is in the appendix of the [manual](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). The parameters that were changed are the ones that relate to read length `max_rd_len=100` and `rd_len_cutoff=101`, they stop the assembler from cropping the reads to a shorter length.

The config file is separated into a general area at the very beginning, which consists only of the `max_rd_len=100` line, and multiple library sections, each starting with the tag `[LIB]`. For each library type, many parameters can be specified individually for the respective library. I started a new library for each set of fastq files (each group of forward and reverse paired and unpaired reads).

### Multiple runs
Since it is not clear which parameters are the optimal ones for the assembly (_or if anything that I am doing makes any sense at all_)

## SOAPdenovo arguments
In the command line, SOAPdenovo also has several options, the relevant ones here are:
* `-o` prefix of the output. The output is a graph file
* `-K` the k-mer size (the paper used 49)
* `-p` How many threads are used in multithreading (default 8), see the number in the assembly.sh file to see how many I actually ended up using.
The rest of the parameters were left at their default values.

_The assembly went too fast (3 mins), I definitely did something wrong_

## assembly quality
The assembly quality assessment will be performed using [MUMmerplot](http://mummer.sourceforge.net/manual/#mummerplot). 



