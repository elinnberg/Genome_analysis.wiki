## Assembly creation
The assembly from the provided PacBio reads were coducted through the program Flye. It simply took the raw data from the scaffold 10 and provides several files, such as the assembly.fasta file containing the assembled contig sequence.

## Assembly improvement
### BWA
This is a package that is used ofr mapping short reads to a refernece genome. Therefore, the provided illumina short reads of the genome could be mapped to the assembled PacBio long reads. BWA was therefore performed by mapping the quality controlled illumina short reads to the assmebled Fasta output obtained from Flye.
### Pilon
Pilon is a program that does fine tuning for assemblies by using different methods to find inconsistencies. In this case it takes the bam file, as a result of the sorted alignments from the BWA analysis. As well as the original assembly from Flye to perform fine tuning on the alignment.

## Assembly Evaluation
### QUAST
QUAST can be used to evaluate the quality of an assembly.
Takes the output from pilon to produce several files regarding the quality of the assembly (such as a pdf and htlm report). Available in a local rackham directory called quast_result.

![2024-05-15 (4)](https://github.com/elinnberg/Genome_analysis/assets/114988747/a74c567d-64b1-4597-896f-00e3f9568303)

The result from QUAST. We have a bit over 400 contigs. The indication of a good assembly is to have as less contigs as possible sicne we idealy want a full genome assembled.
![2024-05-15 (5)](https://github.com/elinnberg/Genome_analysis/assets/114988747/00c9d582-de38-4546-b82c-8f1f7865cc49)

This graph showcases how we have several contigs that are quite large, which is indication of a good assembly.

### RepeatMasker
Repeatmasker is used for assembly fine tuning. Here is the improved assembly provided from pilon inserted to detect repeats in the assembly and thereafter masking them to be able to ignore repeats with further analysis. In this project, the assembly was softmasked (as is RepeatMaskers default).
