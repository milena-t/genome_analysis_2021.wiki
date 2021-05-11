* **What information can you get from the plots and reports given by the assembler?** The assembly returns a standard output with its progress (see next question), and final statistics at the end, which are saved in the "files" directory. The statistics contain the contig number (1860740) and maximum length (23413)

* **What intermediate steps generate informative output about the assembly?** The program prints the filepath for each file that is imported, and gives updates for the steps in the process (for example: "99434 (49717) edge(s) and 9060 extra node(s) constructed", "Overall time spent on constructing pre-graph: 2m", "Start to pinch bubbles", and so on).

* **How many contigs do you expect? How many do you obtain?** The expected number of contigs according to the lecture is E = Ne^(-c*sigma). The following list explains most components:
1. _N_: number of reads. One read takes up four lines in a fastq file, so the number of reads is the number of lines divided by four. Paired-end reads in two different files are only counted once. So the number of reads is: 33092692*6/4 (6 runs of that size, one read takes up 4 lines), which is 49639038 reads.
2. _c_ is the coverage, c= NL/G, with L being the read length (101), and G being the genome size of the reference genome, which is 3990777 according to QUAST. c = 1256.282
3. _sigma_ = 1- T/L, with T being the minimum detectable overlap, and L again the read length of 101. I don't know a specific minimal detectible overlap, in the lecture Lisa mentions 40 as a reliable value.
4. _e_ is coverage. According to the paper, it is 77x for the full genome, there is no information on the coverage of the scaffold that I used here.


* **What is the difference between a ‘contig’ and a ‘unitig’?** A untig is when sequencing a circular genome

* **What is the difference between a ‘contig’ and a ‘scaffold’?** A contig is generated from a group of reads that continuously overlap. A scaffold is made up of multiple contigs with gaps in between, they can be formed by connecting paired-end reads in different contigs.

* **what are k-mers? What kmer(s) should you use? What are the problems and benefits of choosing a small or big k-mer?** A k-mer is a DNA sequence of length k. In an assembly, A read is turned into many k-mers for the assembly (Example: a read of length 10 generates 4 k-mers of length 7, from base 1 to 7, 2 to 8, 3 to 9, and 4 to 10), which are then turned into a hash table of k-mers. This hash table contains each possible kmer, and the reads in which it appears. This way, reads with the same k-mer can be matched and then extended. When k-mers are small, it is possible that it appears in two sequences by chance, and not by an actual connection, which leads to misassemblies (many false positives, but not many false negatives). When k-mers are too long, it has to be taken into account that sequencing errors can occur, because when k-mers of a read are long, it is likely for many of them to contain the error, which prevents them from being matched to connected reads in the hash table, creating less false positives, but many false negatives. This means, the k-mer length should be in a "sweet spot" somewhere in the middle.

* **Some assemblers can include a read-correction step before doing the assembly. What is this step doing?** I disabled this step in spades with the option `--only-assembler` which leaves out the error correction. The error correction tool for illuminsa reads that would be used is [BayesHammer](http://bioinf.spbau.ru/en/spades/bayeshammer).

* **How different do different assemblers perform for the same data?** I have tried the SPADES assembly, but it ran out of RAM. Otherwise, I have tried to run SOAPdenovo with different parameters as described in the SOAPdenovo section of the wiki. They were about the same, the biggest numerical difference was the runtime. Since none of them performed particularly well, I used the reference assembly for all further analyses

* **Can you see any other letter apart from AGCT in the assembly?** Not in the contig file, but in the .scafSeq file, there are a lot of Ns, which are gaps in the scaffold.
