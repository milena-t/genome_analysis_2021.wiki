# Software choice

After the genome has been assembled, it can be structurally annotated, where sequence composition is used to determine gene positions. In the paper, MAKER2 ([homepage](http://www.yandell-lab.org/software/maker.html), [tutorial](https://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018), [citation](https://pubmed.ncbi.nlm.nih.gov/22192575/)) was used. The Student manual suggests BRAKER ([tutorial from the student manual](https://github.com/Gaius-Augustus/BRAKER#running-braker), [other, easier tutorial](https://fossies.org/linux/augustus/docs/tutorial2018/index.html) the latter of which I will follow here) (not BRAKER2).

# Repeat masking the genome 
To correctly map the RNAseq data later, repeats in the genome need to be recognized and masked, this can be achieved with 
RepeatScout and RepeatMasker (which are included in BRAKER and Augustus, _I think? TODO_)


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
* Braker needs the paths to different software to run: 
```
--AUGUSTUS_CONFIG_PATH=/home/milenatr/private/genome_analysis_2021/code/augustus_config
--AUGUSTUS_BIN_PATH=/sw/bioinfo/augustus/3.4.0/snowy/bin
--AUGUSTUS_SCRIPTS_PATH=/sw/bioinfo/augustus/3.4.0/snowy/scripts
--GENEMARK_PATH=/sw/bioinfo/GeneMark/4.33-es/snowy
```
The config path it actually needs is to this directory: `/sw/bioinfo/augustus/3.4.0/snowy/config`, but I don't have writing rights or copy rights there. 
* The species needs to be updated with `--useexisting` flag once a new species file is created
* If the genome is masked, the `--softmasking` flag of braker.pl should be used. (As far as I am aware it is not)
* The student manual suggests to run it with 8 cores.

## Specifications in the BRAKER command

* `--genome genomefile.fa` Since my assembly quality was not very good, I will continue with the reference assembly for the annotation and mapping. I used the compressed version.
* `--cores 8` As specified in the student manual, 8 cores
No time was given for the expected duration of the annotation in the student manual, I just entered 5 hours.


