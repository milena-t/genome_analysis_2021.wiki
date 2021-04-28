This step of the process is split into basic and extra analyses, and at the end the questions from the lab manual are answered.

# Basic analyses

### SOAPdenovo version
On uppmax, there are two possible versions of SOAPdenovo available, 63mer and 127mer, and they accept Kmer size of max. 63 or 127 respectively. The 127mer version doubles the memory usage, even if the actual Kmer size is smaller than 63, and since the paper has specified a Kmer size of 49, the 63mer variant is chosen (source: SOAPdenovo [manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)).

## SOAPdenovo config file
SOAPdenovo uses a config file to specify some parameters for the assembly. Most are left as they are in the example config file that is in the appendix of the [manual](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). The parameters that were changed are the ones that relate to read length `max_rd_len=100` and `rd_len_cutoff=101`, they stop the assembler from cropping the reads to a shorter length. The information provided on the dataset from [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study1/?acc=SRP111692&o=acc_s%3Aa) includes a value for the average insert size in the library name, it ranges from 400 to 10000 and is different for each library. Some libraries have a range, in this case the value in the middle is chosen.

The config file is separated into a general area at the very beginning, which consists only of the `max_rd_len=100` line, and multiple library sections, each starting with the tag `[LIB]`. For each library type, many parameters can be specified individually for the respective library. I started a new library for each set of fastq files (each group of forward and reverse paired and unpaired reads).

The metadata connected to the data can be downloaded [here](https://www.ncbi.nlm.nih.gov/Traces/study1/?acc=SRP051253&o=acc_s%3Aa) from the NCBI (download the RunInfo Table, only possible with the old Run selector), it is present here in the "files" directory, called "metadata". It could also give information about some library-specific parameters, mainly the average insert size, which is set to 200 by default, and when it is left like this, the contigs in the assembly are too short and the assembly quality is very low in general. The metadata table has an _insert size_ parameter, but it is 0 for all libraries.

## SOAPdenovo arguments
In the command line, SOAPdenovo also has several options, the relevant ones here are:
* `-o` prefix of the output. The output is a graph file
* `-K` the k-mer size (the paper used 49)
* `-p` How many threads are used in multithreading (default 8), see the number in the assembly.sh file to see how many I actually ended up using.
The rest of the parameters were left at their default values.

## Output
SOAPdenovo returns 21 files in total with different endings, of which 2 are important here. the `.contig` file contains all contig sequences of fixed length that do not incorporate information about the mate pairs, and `.scafSeq`, which contains the scaffold sequences ([manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)). The contig file is in fasta format, the shortest sequences are 50 bp, the longest is 23413 bp.

## Multiple runs
After each run, the assembly quality was assessed using QUAST, which produced the below statistics. (For specifications see the section on QUAST below)

### Run 1
The first run with `reverse_seq=0` did not go well. It took about 90 minutes and the statistics returned by quast were not good: 
```
Total length                 141836091       
Reference length             3990777         
GC (%)                       43.24           
Reference GC (%)             36.99           
N50                          67              
NG50                         3899            
N75                          52              
NG75                         1980   
```
The GC content was very different from the reference, and the N50 value is also very low. The length of the assembly is two orders of magnitude larger than the reference.
The longest contig was

### Run 2 
`reverse_seq=1` yielded the exact same results as the first run, there was no significant improvement.

### Run 3
`reverse_seq=1` is kept, and `asm_flags=3` is replaced with `asm_flags=1` to not do a contig and scaffold assembly, but only a contig assembly. This might be why this assembly only took about 50 minutes compared to the previous 90 minutes

## Questions from the student manual
* **What information can you get from the plots and reports given by the assembler?** The assembly returns a standard output with its progress (see next question), and final statistics at the end. Some of the statistics are: 


* **What intermediate steps generate informative output about the assembly?** The program prints the filepath for each file that is imported, and gives updates for the steps in the process (for example: "99434 (49717) edge(s) and 9060 extra node(s) constructed", "Overall time spent on constructing pre-graph: 2m", "Start to pinch bubbles", and so on).

* **How many contigs do you expect? How many do you obtain?** The expected number of contigs is E = N^(-c*sigma). The following list explains all components
1. _N_: number of reads. One read takes up four lines in a fastq file, so the number of reads is the number of lines divided by four. Paired-end reads in two different files are only counted once. So the number of reads is: 33092692*6/4 (6 runs of that size, one read takes up 4 lines), which is 49639038 reads.
2. _c_ is the coverage, c= NL/G, with L being the read length (101), and G being the genome size of the reference genome is 3990777 according to QUAST. c = 1256.282


* **What is the difference between a ‘contig’ and a ‘unitig’?** _I think_ a untig is when sequencing a circular genome? 

* **What is the difference between a ‘contig’ and a ‘scaffold’?** A contig is generated from a group of reads that continuously overlap. A scaffold is made up of multiple contigs with gaps in between, they can be formed by connecting paired-end reads in different contigs.

* **what are k-mers? What kmer(s) should you use? What are the problems and benefits of choosing a small or big k-mer?** A k-mer is a DNA sequence of length k. In an assembly, A read is turned into many k-mers for the assembly (Example: a read of length 10 generates 4 k-mers of length 7, from base 1 to 7, 2 to 8, 3 to 9, and 4 to 10), which are then turned into a hash table of k-mers. This hash table contains each possible kmer, and the reads in which it appears. This way, reads with the same k-mer can be matched and then extended. When k-mers are small, it is possible that it appears in two sequences by chance, and not by an actual connection, which leads to misassemblies (many false positives, but not many false negatives). When k-mers are too long, it has to be taken into account that sequencing errors can occur, because when k-mers of a read are long, it is likely for many of them to contain the error, which prevents them from being matched to connected reads in the hash table, creating less false positives, but many false negatives. This means, the k-mer length should be in a "sweet spot" somewhere in the middle.

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?** I disabled this step in spades with the option `--only-assembler` which leaves out the error correction. The error correction tool for illuminsa reads that would be used is [BayesHammer](http://bioinf.spbau.ru/en/spades/bayeshammer).

* **How different do different assemblers perform for the same data?** I have tried the SPADES assembly, but it ran out of RAM.
* **Can you see any other letter apart from AGCT in the assembly?** Not in the contig file, but in the .scafSeq file, there are a lot of Ns, which are gaps in the scaffold.


## Assembly quality - MUMmerplot
The assembly quality assessment will be performed using [MUMmerplot](http://mummer.sourceforge.net/manual/#mummerplot). There is already a correct assembly for each scaffold available to compare this assembly to. A soft link to it will be generated:

`ln -s /proj/g2021012/2_Eckalbar_2016/additional_data/sel1_NW_015504190.fna.gz .`

The template is now in this directory: `/home/milenatr/private/genome_analysis_data/example_scaffold/sel1_NW_015504190.fna.gz`. It is going to be used as the reference sequence for mummer, with the .contig file returned by the assembly being the query file. This output is then converted to a format compatible with gnuplot by MUMmerplot.

_It did not work? Don't know why_

## Assembly quality - QUAST
[QUAST](http://quast.sourceforge.net/docs/manual.html) can also be used to check the quality of an assembly, either on its own or compared to the template assembly. It is a .py file that has to be executed via python, the pyhton file is here: `/sw/bioinfo/quast/5.0.2/snowy/bin/quast.py`.

The `-r` option includes a reference genome. `--min-contig` sets a lower limit to the contig length that is included in the evaluation, I used 50 here (min contig length, as previously described), the default is 500. The number of threads can be specified with `-t`, here 2 (the default is an automatic estimation related to the available CPUs). `--eukaryote` is specified since the genome is eucaryotic. The other options were left at their default values.

### Results


## Questions from the student manual
* **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the assembly?** N50 means, that you go "along" the genome up until 50% of the sequence has passed, the value is the length of the contig in that spot (or the last one before it). N90, or N75 in my case, is the same just with 90% (or 75%) of the sequence. In principle, a higher value is considered better, because it means that the genome up to this point is made up of long contigs. It does not take potential gaps between the contigs into account, which means it can not be used on its own to judge the assembly quality.

* **How does your assembly compare to the reference assembly? what could have caused the differences?** I think my assembly is pretty bad (see result statistics above). Something is wrong with my parameters, which is also why it was so fast. I should definitely try a different assembler.

* **Why do you think your assembly is better or worse than the public one?** The public assembly used a lot more data, there are 4 scaffolds that were used, but for this assembly I only used the first one, which is likely why it is so bad, It is a lot less data.