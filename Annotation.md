## Braker
Braker takes the repeatmasked fasta pilon output and the RNAsequences that were generated through star to create the annotation.

## eggNOGmapper
use gff read to transfer the gtf file from the braker
take the file that was shown to you: Braker/durian/GeneMark - ET/genemark.gtf. It is not an ideal file to use but could be useful. Thereafter you use gff read by giving it this file as wel as the fasta assembly file you used in Braker.
Takes the proteins equences from Braker (However, they need to be converted to fasta files)