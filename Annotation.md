## Braker
Braker takes the repeatmasked fasta pilon output and the RNAsequences that were generated through STAR to create the annotation. It combines both GeneMark-ET and augustus in a pipeline. However, for this project, the augustus (which is the second part of the braker process) output failed to generate results in the differential expressiona analysis, therefore most of the evaluation of the assembly is based on the GeneMark-ET from Braker.

## eggNOGmapper
Is supposed to take the file produced from braker: augustus.hints.gff
Eggnog mapper is a program that can provide the functional annotation of a genome. It works for both genes and proteins, however, in this project, when regarding RNA transcripts, looking at protein sequences is of interest to us. Since eggnogmapper one is used after generating the heatmap (under DESeq2) to find gene functionality, the genemark gtf file was used from braker for the mapping (as it was used to generate the heatmap).

The program gff read was used here to compare these to the fasta file from repeadmasker (masked, used in braker).
To run eggnogmapper you have to use the protein sequence file generated from gffread then decorate it with the gff file provided form braker.
In this project, the resulting functional annotation appeared based on the transcripts generated in gffread.
