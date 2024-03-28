### Project Plan for Student Elin Berg for Project in the Course Genome Analysis

The durianfruit in
Based on the article "The draft genome of tropical fruit durian (Durio zibethinus)" by Tean Teh et al (2017) provides an overview of the genome assembly of a durian fruit. In this project, the following is to be completed for one set of isolated chromosomes that were referneced in the article:

- De novo assembly of long reads obtained using Nanopore sequencing, followed by polishing with short Illumina reads.
- Transcriptomics and differential expression analyses of a hyperproducer S. rimosus (HP126 or DV3) compared to the wild-type strain (R7)

the steps that will follow (that are also shown in the map).

FAST QC - Reads quality control
Assemble PacBio long reads. (DNA Assembly pilon)
Illumina Genome Assembly (Trimmomatic is a fast, multithreaded command line tool that can be used to trim and
crop Illumina (FASTQ))
RNA assembly , based on RNA-Seq data. (Trinity)

Binning? (Meatbat) CheckM binning evaluation.

Annotation (BRAKER)

Perform a Differential Expression

Mapping (STAR)

The 14 samples extracted for the project were gathered from the stem of the duria fruit.

Potential bottlenecks: The differential equation can only be done after all the steps have been completed - it is important it is done at the planned deadline.
Both illumina and PacBio reads need to have been assembled to be evaluated and conclude the assembly. It is important that both are run.
RNA assembly through Trinity can become a bottleneck since it is needed for the annotation.
