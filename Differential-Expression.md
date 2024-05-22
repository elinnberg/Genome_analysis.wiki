## Htseq
Htseq is a program that counts every gene provided from the annotation. It ocunts (here, for each sample used for RNA sequencing analysis) the amount of gene-coding transcripts detected. This is needed for the DESeq2 analysis. Since we need statistics about which genes are expressed more in our sample to determine a difference between samples and/or different cultivars.
To perform the analysis, bai files for every star results were used as indexes for the htseq analysis. 
Htseq couldn't take the augustus file as an input (it complained that is was in the wrong format) generated from BRAKER. However, it could take the genemark file that is less detailed and refined. This means that the result of the project as is, will not be as refined as it possibly could be.

## DESeq2
Here the count files from htseq is used to compare the differences between expression of genes depending in the smaples. It is important to differ in the analysis based on cultivar (or something else such as tissue where the RNA sample is taken from). The article mentions that the RNA samples has been taken from multiple culivars of the durian fruit. To investigate biological processes associated with durian fruit traits.
"we sequenced expressed RNAs (RNA-seq) from different plant organs
of the Musang King cultivar, including ripe fruit arils and stem, leaf,
and roots. In addition, we sequenced RNA from ripe fruit arils of
two other durian cultivars"

Different identifiers from the metadata and the samples are used for the different analysis. One metadata file to use when you want to look at cultivars vs tissues. By only choosing transcripts from one cultivar (musang king) when regarding the difference in the expression on different parts of the fruit and choosing one part of the fruit (aril) when looking at expression between cultivars for the same tissue.