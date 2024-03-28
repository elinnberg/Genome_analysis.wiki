> Project Plan for Student Elin Berg for Project in the Course Genome Analysis

The durian is a unique fruit popular in Southeast asia, which has a distinct odor and taste. This project will be based on the article "The draft genome of tropical fruit durian (Durio zibethinus)" by Tean Teh et al (2017). which is a stydy that provides an overview of the genome assembly of a durian fruit including full sequencing, assembly and annotation of the fruit's genome. The 14 samples extracted for the project were gathered from the stem of the durian, for one set of isolated chromosomes that were referneced in the article. In this porect, however, the same analysis is performed, but over only one isolated scaffold (scaffold 10).

The aim of the project is to carry out the following:

- De novo assembly of long reads obtained using Nanopore sequencing, followed by polishing with short Illumina reads.
- Transcriptomics and differential expression analyses of a hyperproducer S. rimosus (HP126 or DV3) compared to the wild-type strain (R7)

## Order of analysis: flowchart
![Project_flowchart drawio](https://github.com/elinnberg/Genome_analysis/assets/114988747/952f900c-d816-4a34-8fef-6bee8cd4cdf8)

### Potential bottlenecks: 
- The differential equation can only be done after all the steps have been completed, therefore it is important it is done at the planned deadline.
- Both illumina and PacBio reads need to have been assembled to be evaluated and conclude the assembly. It is important that both are run.
- RNA assembly through Trinity can become a bottleneck since it is needed for the annotation.
- Pilon wants bam file for mapping and reference assembly, so both the short reads (illumina) and long reads (Pacbio) need to be finished assembled at this point.

## Planning - assigned time frame and deadlines
![2024-03-28 (3)](https://github.com/elinnberg/Genome_analysis/assets/114988747/e37acbb1-cc57-467a-8589-b1442815d9aa)

## Project Organization
### Organizational structure of data in Uppmax
![2024-03-28 (6)](https://github.com/elinnberg/Genome_analysis/assets/114988747/680e52d9-8f58-4ec7-9ba5-ff38e8078475)


## Important things to consider

### Structure
- Collect metadata and organize it in line with the corresponding files (csv-format)
- Keep data files with unique and informative names.
- Using numbering for my files. For example, rename every job in bash scripts and change names for output files.

### Storage
- Compress FastQ files.
- Remove false results and/or files that you no longer need for the analysis
