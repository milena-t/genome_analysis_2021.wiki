This step of the process is split into basic and extra analyses, and at the end the questions from the lab manual are answered.

# Basic analyses

### SOAPdenovo version
On uppmax, there are two possible versions of SOAPdenovo available, 63mer and 127mer, and they accept Kmer size of max. 63 or 127 respectively. The 127mer version doubles the memory usage, even if the actual Kmer size is smaller than 63, and since the paper has specified a Kmer size of 49, the 63mer variant is chosen (source: SOAPdenovo [manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)).

## SOAPdenovo config file
SOAPdenovo uses a config file to specify some parameters for the assembly. Most are left as they are in the example config file that is in the appendix of the [manual](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). The parameters that were changed are the ones that relate to read length `max_rd_len=100` and `rd_len_cutoff=101`, they stop the assembler from cropping the reads to a shorter length. The information provided on the dataset from [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP111692&o=acc_s%3Aa) includes a value for the Average Spot Length (202). This is [_equivalent(?)_] to the average insert size parameter, which is 200 by default and thus close enough to leave it like this. 

The config file is separated into a general area at the very beginning, which consists only of the `max_rd_len=100` line, and multiple library sections, each starting with the tag `[LIB]`. For each library type, many parameters can be specified individually for the respective library. I started a new library for each set of fastq files (each group of forward and reverse paired and unpaired reads).

### Multiple runs
Since it is not clear which parameters are the optimal ones for the assembly (_or if anything that I am doing makes any sense at all_)

## SOAPdenovo arguments
In the command line, SOAPdenovo also has several options, the relevant ones here are:
* `-o` prefix of the output. The output is a graph file
* `-K` the k-mer size (the paper used 49)
* `-p` How many threads are used in multithreading (default 8), see the number in the assembly.sh file to see how many I actually ended up using.
The rest of the parameters were left at their default values.

## Output
SOAPdenovo returns 21 files in total with different endings, of which 2 are important here. the `.contig` file contains all contig sequences of fixed length that do not incorporate information about the mate pairs, and `.scafSeq`, which contains the scaffold sequences ([manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)). The contig file is in fasta format, the shortest sequences are 50 bp, the longest is 869 bp.

## assembly quality
### MUMmerplot
The assembly quality assessment will be performed using [MUMmerplot](http://mummer.sourceforge.net/manual/#mummerplot). There is already a correct assembly for each scaffold available to compare this assembly to. A soft link to it will be generated:

`ln -s /proj/g2021012/2_Eckalbar_2016/additional_data/sel1_NW_015504190.fna.gz .`

The template is now in this directory: `/home/milenatr/private/genome_analysis_data/example_scaffold/sel1_NW_015504190.fna.gz`. It is going to be used as the reference sequence for mummer, with the .contig file returned by the assembly being the query file.

This output is then converted to a format compatible with gnuplot by MUMmerplot.

### QUAST
[QUAST](http://quast.sourceforge.net/docs/manual.html) can also be used to check the quality of an assembly, either on its own or compared to the template assembly. It is a .py file that has to be executed via python, the pyhton file is here: `/sw/bioinfo/quast/5.0.2/snowy/bin/quast.py`.

The `-r` option includes a reference genome. `--min-contig` sets a lower limit to the contig length that is included in the evaluation, I used 50 here (min contig length, as previously described), the default is 500. The number of threads can be specified with `-t`, here 2 (the default is an automatic estimation related to the available CPUs). `--eukaryote` is specified since the genome is eucaryotic. The other options were left at their default values.





