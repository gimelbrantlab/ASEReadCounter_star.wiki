# ASEReadCounter* pipeline for Allelic Counting
([GATK](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-015-0762-6)-like) data preprocessing for Allele-specific expression analysis on RNA-seq data.

The pipeline can be divided into two main parts:

1. **Reference preparation** ([worked example](https://github.com/gimelbrantlab/ASEReadCounter_star/wiki/1.-Reference-preparation))
  constructs individual paternal and maternal genomes, creates heterozigous VCF.

1. **Creation of tables with Allelic Counts** ([worked example](https://github.com/gimelbrantlab/ASEReadCounter_star/wiki/2.-Allelic-Counts-Table-Creation))
  maps the reads from RNA-seq experiments to these genomes and counts the number of reads which map to either the reference or alternate allele at each heterozygous SNP, estimates allelic imbalance for individual genes summarizing information from SNPs.

The resulting allelic counts tables can be used for allelic imbalance analysis via [QCumber](https://github.com/gimelbrantlab/QCumber).

![pic](https://github.com/gimelbrantlab/ASEReadCounter_star/wiki/img/ASEReadCounter_star_flowchart.svg)

This pipeline was used as the main procedure for creating tables of gene allelic counts for the further AI analysis with [QCumber](https://github.com/gimelbrantlab/QCumber) in paper

>_"Unexpected variability of allelic imbalance estimates from RNA sequencing", Mendelevich A.\*, Vinogradova S.\*, Gupta S., Mironov A., Sunyaev S., Gimelbrant A._

***


<p align="center">
  [Next](https://github.com/gimelbrantlab/ASEReadCounter_star/wiki/1.-Reference-preparation)
</p>
