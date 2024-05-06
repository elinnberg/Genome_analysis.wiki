## Assembly creation
The assembly from the provided PacBio reads were coducted through the program Flye. It simply took the raw data from the scaffold 10 and provides several files, such as the assembly.fasta file containing the assembled contig sequence.

## Assembly improvement
### BWA
BWA was performed with aligning the illumina short reads to the assmebled Fasta output obtained from Flye.
### Pilon
Pilon takes the bam file, as a result of the sorted alignments frm the BWA analysis. As well as the assembly to perform fine tuning on the alignment

## Assembly Evaluation
### QUAST
Takes the output from pilon to produce several files regarding the quality of the assembly. Available in a local rackham directory called quast_result.

### RepeatMasker
Assembly fine tuning, so sending in the improved assembly provided from pilon.
It changes the file i have from pilon, which is called pilon_output.fasta to delete repeats. It is now in pilon_output.fasta.masked
This is wrong, and this si where i first did  my star and braker with: it is in the directory: RM_63597.WedApr101426272024/

## Eggnogmapper
"is a tool for fast functional annotation of already predicted
sequences (works both for genes and proteins) using precomputed eggNOG-based
orthology entries."
emapper.py -m diamond --itype CDS --translate -i pilon_output.fasta.masked -o eggnogresult_final --decorate_gff /home/elinb/Genome_analysis/braker/Durian/augustus.hints.gff