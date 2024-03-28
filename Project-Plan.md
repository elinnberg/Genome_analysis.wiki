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

● What is the aim of your project? What question(s) do you want to answer with your
research?
● What type of analyses will you perform in order to answer these questions? And in
which order? Which softwares will you use? Are there any time bottlenecks? If so,
can you identify any analyses that will require longer times?

![](file:///C:/Users/Elin/AppData/Local/Temp/e8f3cbb5-82c2-46e6-8399-a4882273b963_Gneome%20analysis%20calendar.zip.963/Sheet1.html)
![](https://docs.google.com/spreadsheets/d/155JAgUtz3RYdNL_MnwUc5N2MAoBrGx0Fg04ivyygVq8/edit#gid=0)
● What is the time frame for your project? Can you define some time checkpoints for
when you should have finished certain analyses? When do you need to have finished
running all the softwares so you can start to analyse the data?
● What types of data will you be handling? How much space do you need in order to
store the data? (You might not know that in advance, but pay attention to this as you
work and manage your available space!)
● How will you organise your data? (see “Project Organization”)

https://docs.google.com/spreadsheets/d/155JAgUtz3RYdNL_MnwUc5N2MAoBrGx0Fg04ivyygVq8/edit#gid=0

##Data Organization

- Collect metadata and organize it in line with the corresponding files. 8csv-format)
I will keep data files with unique and informative names.
Using numbering for my files.
- Compress FastQ files.
