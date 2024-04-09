> Project Plan for Student Elin Berg for Project in the Course Genome Analysis

The durian is a unique fruit popular in Southeast asia, which has a distinct odor and taste. This project will be based on the article "The draft genome of tropical fruit durian (Durio zibethinus)" by Tean Teh et al (2017). which is a stydy that provides an overview of the genome assembly of a durian fruit including full sequencing, assembly and annotation of the fruit's genome. The 14 samples extracted for the project were gathered from the stem of the durian, for one set of isolated chromosomes that were referneced in the article. In this porect, however, the same analysis is performed, but over only one isolated scaffold (scaffold 10).

The aim of the project is to carry out the following:

- De novo assembly of long reads obtained using Nanopore sequencing, followed by polishing with short Illumina reads.
- Transcriptomics and differential expression analyses of a hyperproducer S. rimosus (HP126 or DV3) compared to the wild-type strain (R7)

## Order of analysis: flowchart
The flowcahrt visualizes the flow of the work, where analyses might be connected, and in which order the steps are to be concluded.
![Project_flowchart drawio (1)](https://github.com/elinnberg/Genome_analysis/assets/114988747/20f7a437-d006-47d3-bce6-68a2d5fe6e01)

### Potential bottlenecks: 
- Pilon wants bam file for mapping and reference assembly, so both the quality control from illumina and the asembly from the long reads (Pacbio) need to be finished assembled at this point. 
- RNA mapping through STAR can become a bottleneck since it is needed for the annotation.
- The differential equation can only be done after all the steps have been completed, therefore it is important it is done at the planned deadline.

## Planning - assigned time frame and deadlines
![2024-03-28 (10)](https://github.com/elinnberg/Genome_analysis/assets/114988747/bddb644c-a56e-4cb0-b185-7c41ce0ed64a)

## Project Organization
### Organizational structure of data in Uppmax
![2024-03-28 (9)](https://github.com/elinnberg/Genome_analysis/assets/114988747/6602b75d-f8e7-4476-8d18-63e540e9254c)

## Important things to consider

### Structure
- Collect metadata and organize it in line with the corresponding files (csv-format)
- Keep data files with unique and informative names.
- Using numbering for my files. For example, rename every job in bash scripts and change names for output files.

### Storage
- Compress FastQ files.
- Remove false results and/or files that you no longer need for the analysis
