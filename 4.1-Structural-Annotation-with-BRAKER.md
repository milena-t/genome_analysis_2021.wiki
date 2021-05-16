# Software choice

After the genome has been assembled, it can be structurally annotated, where sequence composition is used to determine gene positions. In the paper, MAKER2 ([homepage](http://www.yandell-lab.org/software/maker.html), [tutorial](https://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018), [citation](https://pubmed.ncbi.nlm.nih.gov/22192575/)) was used. The Student manual suggests BRAKER ([tutorial from the student manual](https://github.com/Gaius-Augustus/BRAKER#running-braker), [other, easier tutorial](https://fossies.org/linux/augustus/docs/tutorial2018/index.html) the latter of which I will follow here) (not BRAKER2).

# Repeat masking the genome 
--The Example scaffold is already masked, but this is how it would work--

To correctly map the RNAseq data later, repeats in the genome need to be recognized and masked, this can be achieved with 
RepeatScout and RepeatMasker (Versions: RepeatMasker/4.1.0 and RepeatScout/1.0.6 on Uppmax). Accoring to the [README](http://bix.ucsd.edu/repeatscout/readme.1.0.5.txt) of the current version, the process is split into four steps:
1. `build_lmer_table` makes a table of all relevant l-mers (_why not k-mer?_) in the sequence.
2. `RepeatScout` makes a fast file of all repetitive sequences from the previous output. `filter-stage-1.prl`, a perl script, removes low-complexity output.
3. `RepeatMasker` runs on the assembly using the filtered library generated in (2.), and `filter-stage-2.prl` filters out repeats that appear less that x (by default 10) times.
4. `compare-out-to-gff.prl` uses the locations found in (3.), together with gff files that describe "uninteresting" regions, to remove sequences that are unlikely to be mobile elements.




# Running BRAKER

## preparations specified in the student manual
Braker can be run with the previously generated genome assembly (`--genome=genome.fa`), and can be supplemented with several options, like a bam file or a gff file, but none of these are available here. The student manual specifies some steps that need to be executed before the annotation can be performed. 

* copy the config file to the code directory: `cp /sw/bioinfo/augustus/3.4.0/snowy/augustus_config_copy /home/milenatr/private/genome_analysis_2021/code/augustus_config`
* Augustus needs writing access to the configuration file: `chmod a+w -R /home/milenatr/private/genome_analysis_2021/code/augustus_config`
* GeneMark key needs to be copied to the home directory: `cp -vf /sw/bioinfo/GeneMark/4.33-es/snowy/gm_key $HOME/.gm_key`
* The following modules need to be loaded:
```
module load bioinfo-tools
module load braker/2.1.1_Perl5.24.1
module load augustus/3.2.3_Perl5.24.1
module load bamtools/2.5.1
module load blast/2.9.0+
module load GenomeThreader/1.7.0
module load samtools/1.8
module load GeneMark/4.33-es_Perl5.24.1
```
* According to the easier tutorial, braker needs two environmental variables set before it can run: `GENEMARK_PATH` and `BAMTOOLS_PATH`. The first is mentioned in the student manual and will be entered in the braker command, the second will be modified to contain the correct filepth and be applied here:
```
export BAMTOOLS_PATH=/sw/bioinfo/bamtools/2.5.1/snowy/bin
```
**This has to be rerun when a new terminal is opened!**

* The braker config file can be copied to the current directory by `source $AUGUSTUS_CONFIG_COPY` while the current augustus module (part of bioinfo-tools) is loaded
* Braker needs the paths to different software to run: 
```
--AUGUSTUS_CONFIG_PATH=/home/milenatr/private/genome_analysis_data/braker_annotation/config
--AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin
--AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts
--GENEMARK_PATH=/sw/bioinfo/GeneMark/4.33-es/snowy
```
* The species needs to be updated with `--useexisting` flag once a new species file is created
* If the genome is masked, the `--softmasking` flag of braker.pl should be used.
* The student manual suggests to run it with 8 cores.

## Specifications in the BRAKER command

* `--genome genomefile.fa` Since my assembly quality was not very good, I will continue with the reference assembly for the annotation and mapping. I used the compressed version.
* `--cores 2` for a maximum of 2 cores used during the runtime
* `--softmasking` since the genome was already softmasked
* `--bam=[...]` a list of all the bam files generated during mapping. For the exact list check bam_files_list.csv in the code directory
* `--species=m.nataliensis` for the relevant bat species Miniopterus nataliensis



