## Htseq

created bai files for every star results, to be used as indexes fr htseq. 
Htseq take a gff file (this is the augustus hints containing all the annotated genes)
Htseq couldnt take the augustus file (complained that is was in the wrong frmat). But could take the genemark file that is less detailed.

I do every star result one by one and redirect the results to a htseq_res folder.

## DESeq2
Here it is important to differ in the analysis based on cultivar (or something else such as tissue where the RNA sample is taken from). The article mentions that the RNA samples has been taken from multiple culivars of the durian fruit. To investigate biological processes associated with durian fruit traits.
"we sequenced expressed RNAs (RNA-seq) from different plant organs
of the Musang King cultivar, including ripe fruit arils and stem, leaf,
and roots. In addition, we sequenced RNA from ripe fruit arils of
two other durian cultivars"

You look at the metadata and the different smaples, make a file when you want to look at cultivars vs place of smapling
So for example, only choosing one cultivar when regarding the difference ine xpression on different parts of the fruit.
Only choosing one part of the fruit when looking at expression between species.