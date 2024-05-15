## Braker
Braker takes the repeatmasked fasta pilon output and the RNAsequences that were generated through star to create the annotation. It combines both GeneMark-ET and augustus. However, for this project, the augustus (which is the second part of the braker process) output failed to generate results in the differential expressiona naalysis, therefore most of the evaluation of the assembly is based on the GeneMark-ET from Braker.

## eggNOGmapper
### gff read
use gff read to transfer the gtf file from the braker

take the file that was shown to you: Braker/durian/GeneMark - ET/genemark.gtf. It is not an ideal file to use but could be useful. Thereafter you use gff read by giving it this file as wel as the fasta assembly file you used in Braker.
Takes the proteins equences from Braker (However, they need to be converted to fasta files)

25/4
Take the file produced from braker: augustus.hints.gff
You have to use gff read to compare these to the fasta file from repeadmasker (masked, used in braker).
Thereafter, to run eggnogmapper you have to use the protein sequence file generated from gffread
then you decorate it with the gff file as wel!


You will have to look at the functional annotation in comparision to the structural annotation
Eggnogmapper results will show the genes. You have to individually look them up for the heatmap.

8/5
Since htseq does not work for my augustus hints file, I have to redo it. The same script is available under the directory braker_gff (here hopefully a gff3 file will be generated)