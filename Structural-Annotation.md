After the genome has been assembled, it can be structurally annotated, where sequence composition is used to determine gene positions. In the paper, MAKER2 ([homepage](http://www.yandell-lab.org/software/maker.html), [tutorial](https://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018), [citation](https://pubmed.ncbi.nlm.nih.gov/22192575/)) was used. The Student manual suggests [BRAKER](https://github.com/Gaius-Augustus/BRAKER#running-braker) (not BRAKER2).

# Running BRAKER

## preparations specified in the student manual
Braker can be run with RNAseq data (`--genome=genome.fa`), and can be supplemented with several options, like a bam file or a gff file, but none of these are available here. The student manual specifies some steps that need to be executed before the annotation can be performed. First, Augustus needs writing access to the configuration file


