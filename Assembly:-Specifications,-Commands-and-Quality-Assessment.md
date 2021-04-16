This step of the process is split into basic and extra analyses, and at the end the questions from the lab manual are answered.

# Basic analyses

### SOAPdenovo version
On uppmax, there are two possible versions of SOAPdenovo available, 63mer and 127mer, and they accept Kmer size of max. 63 or 127 respectively. The 127mer version doubles the memory usage, even if the actual Kmer size is smaller than 63, and since the paper has specified a Kmer size of 49, the 63mer variant is chosen (source: SOAPdenovo [manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)).

## SOAPdenovo config file
SOAPdenovo uses a config file to specify some parameters for the assembly. Most are left as they are in the example config file that is in the appendix of the [manual](https://www.animalgenome.org/bioinfo/resources/manuals/SOAP.html). The parameters that were changed are the ones that relate to read length `max_rd_len=100` and `rd_len_cutoff=101`, they stop the assembler from cropping the reads to a shorter length. The information provided on the dataset from [NCBI](https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP111692&o=acc_s%3Aa) includes a value for the Average Spot Length (202). This is [_equivalent(?)_] to the average insert size parameter, which is 200 by default and thus close enough to leave it like this. 

The config file is separated into a general area at the very beginning, which consists only of the `max_rd_len=100` line, and multiple library sections, each starting with the tag `[LIB]`. For each library type, many parameters can be specified individually for the respective library. I started a new library for each set of fastq files (each group of forward and reverse paired and unpaired reads).

The metadata connected to the data can be downloaded [here](https://www.ncbi.nlm.nih.gov/Traces/study1/?acc=SRP051253&o=acc_s%3Aa) from the NCBI (download the RunInfo Table, only possible with the old Run selector), it is present here in the "files" directory, called "metadata". It could also give information about some library-specific parameters, mainly the average insert size, which is set to 200 by default, and when it is left like this, the contigs in the assembly are too short and the assembly quality is very low in general. The metadata table has an _insert size_ parameter, but it is 0 for all libraries.

### Multiple runs
With the default value for the average insert size, the assembly is of very low quality. This indicates that the actual library size is different, but I can't find the actual value in the metadata. So I will try a different assembler (see extra analyses at the bottom).

## SOAPdenovo arguments
In the command line, SOAPdenovo also has several options, the relevant ones here are:
* `-o` prefix of the output. The output is a graph file
* `-K` the k-mer size (the paper used 49)
* `-p` How many threads are used in multithreading (default 8), see the number in the assembly.sh file to see how many I actually ended up using.
The rest of the parameters were left at their default values.

## Output
SOAPdenovo returns 21 files in total with different endings, of which 2 are important here. the `.contig` file contains all contig sequences of fixed length that do not incorporate information about the mate pairs, and `.scafSeq`, which contains the scaffold sequences ([manpage](http://manpages.ubuntu.com/manpages/trusty/man1/soapdenovo-31mer.1.html)). The contig file is in fasta format, the shortest sequences are 50 bp, the longest is 869 bp.

## Questions from the student manual
* **What information can you get from the plots and reports given by the assembler?** The assembly returns a standard output with its progress (see next question), and final statistics at the end (no plots). Some of the statistics are: 

```
 Scaffold number                  140
 In-scaffold contig number        2152
 Total scaffold length            50746
 Average scaffold length          362
 Filled gap number                22
 Longest scaffold                 1824
 Scaffold and singleton number    1989
 Scaffold and singleton length    279334
 Average length                   140
 N50                              139
 N90                              99
 Weak points                      0
```
* **What intermediate steps generate informative output about the assembly?** The program prints the filepath for each file that is imported, and gives updates for the steps in the process (for example: "99434 (49717) edge(s) and 9060 extra node(s) constructed", "Overall time spent on constructing pre-graph: 2m", "Start to pinch bubbles", and so on).

* **How many contigs do you expect? How many do you obtain?** _expect? check lecture!_ From the statistics in the first question: `In-scaffold contig number: 2152`

* **What is the difference between a ‘contig’ and a ‘unitig’?**

* **What is the difference between a ‘contig’ and a ‘scaffold’?**

* **what are k-mers? What kmer(s) should you use? What are the problems and benefits of choosing a small or big k-mer?**

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?** I don't think my assembler does this.

* **How different do different assemblers perform for the same data?** _TRy a different one_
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
The results are saved in /files/assembly_quality_results/report.txt. An abbreviated version here: 
```
Assembly                     assembly_test
# contigs (>= 0 bp)          8288         
# contigs (>= 1000 bp)       0               
Total length (>= 0 bp)       746382       
Total length (>= 1000 bp)    0              
# contigs                    8288         
Largest contig               869    
```
This is probably pretty bad?
```      
Total length                 746382       
Reference length             3990777      
GC (%)                       41.83        
Reference GC (%)             36.99   
```
I don't think the N values are good either. 
```     
N50                          100          
N75                          56           
L50                          2149         
L75                          4685         
# misassemblies              16           
# misassembled contigs       11           
Misassembled contigs length  4671         
# local misassemblies        3            
# scaffold gap ext. mis.     0            
# scaffold gap loc. mis.     0            
# unaligned mis. contigs     1            
# unaligned contigs          7496 + 0 part
Unaligned length             619943       
Genome fraction (%)          2.080        
Duplication ratio            1.549        
# N's per 100 kbp            0.00         
# mismatches per 100 kbp     1745.45      
# indels per 100 kbp         143.31       
Largest alignment            728          
Total aligned length         112205 
```

## Questions from the student manual
* **What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the assembly?** N50 means, that you go "along" the genome up until 50% of the sequence has passed, the value is the length of the contig in that spot (or the last one before it). N90, or N75 in my case, is the same just with 90% (or 75%) of the sequence. In principle, a higher value is considered better, because it means that the genome up to this point is made up of long contigs. It does not take potential gaps between the contigs into account, which means it can not be used on its own to judge the assembly quality.

* **How does your assembly compare to the reference assembly? what could have caused the differences?** I think my assembly is pretty bad (see result statistics above). Something is wrong with my parameters, which is also why it was so fast. I should definitely try a different assembler.

* **Why do you think your assembly is better or worse than the public one?** I don't know what happened, but its not good


# Extra analysis

## Assembly with Spades
Since the assembly with SOAPdenovo did not go well, I will try [Spades](http://cab.spbu.ru/files/release3.14.0/manual.html), which also works with paired-end reads. The student manual mentions that Spades should be run with just one kmer size (while it uses several by default), and without the --careful option to limit memory use and computing time. The error correction part can also be skipped (even though it will increase memory use)

In the command line interface, spades can only use up to nine different paired-end libraries, but in the data, there are 18. More input files can be specified with the [YAML data set file](http://cab.spbu.ru/files/release3.14.0/manual.html#yaml). 

The options used were:
* `-rna` since we assemble RNAseq reads (it wants an option for it, like -1, -2, -s bit I cant find their meaning anywhere. so I left it out)
* `--only-assembler` to skip the error correction
* `--dataset read_library.yaml` for the yaml library with the reads
* `-t` for the number of threads, default is 16, the student manual says 1-7 days for 6. _I used 16, the first assembly only took 3 mins, I decided I am allowed to do that_
* `--tmp-dir $SNIC_TMP` for temporary files (that are only generated for the error correction, but in case I decide to use it)
* `-k` comma separated list of kmer sizes, here only 49

### Spades output
Spades returns one file with contigs and one with scaffolds in fasta format, the assembly graph in two formats, and the path through the assembly graph that results in the scaffolds or contigs file.