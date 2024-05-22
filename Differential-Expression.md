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

## Presenting & Interperating results
Here, the samples beginning with SRR604 were chosen, as they were the isolates provided from the Musang King cultivar of the Durian fruit. The samples were collected from different parts of the fruit (aril, stem, root, leaf)

**Volcano plot Musang King cultivar**

![01_volcano_plot_musangking](https://github.com/elinnberg/Genome_analysis/assets/114988747/f1bac897-96eb-4e5c-98a0-e44c2b6e98a2)

**Heatmap of tissues**

![image](https://github.com/elinnberg/Genome_analysis/assets/114988747/59e684b2-4049-4933-8fc0-9b65b41b39dd)

Most improtant genes and found data regarding them, from the funtional annotation in eggnogmapper:

_**Expressed highly in alil:**_

**2811_t:**

Streptophyta	S	invertase inhibitor.	
This is a type of invertase inhibitors that is in higher plants as essential regulators of sucrose metabolism such that there is enough sucrose present in the plant. These genes were highly expressed in the aril, ehich makes sense since that part of the fruit has the most sugar.

**1239_t:**

Pkinase: These are protein kinases, which are enzymes that modify other proteins by adding phosphate groups to them.

**1324_t:**

Myb_DNA-bind_4
DNA binding domain

**2389_t:**

Cys_Met_Meta_PP
Enzymes involved in cysteine and methionine metabolism.
Is listed with GO term (from eggnogmapper) that is relevant to **Sulfur compound metabolic process**. The term encompasses pathways involving sulfur- containing compounds. It is therefore related to sulfur metabolism. Methionine metabolism is a precursor in ethylene biosynthesis. So it could also be a gene relevant for **ethylene processes**.

**151_t:**

(NAC) domain-containing protein.They can regulate gene expression in response to ethylene and play roles in fruit ripening and stress responses. Which means that this gene is relate to **ethylene processes**.

**2596_t:**

Belongs to the ubiquitin-conjugating enzyme family. Enzymes responsible for the attachment of ubiquitin to cellular proteins


_**Expressed highly in other tissues**_:

**2532_g:**

WRKY Transcription Factor (DNA-binding).
Is to be expected since DNA binding is needed in multiple parts of an organism.

**241_t:**

Alpha-1,4-glucan-protein synthase (UDP-forming).

**2650_t:**

Ethylene-responsive transcription factor. Acts as a regulator in contact with strees. (This makes sense that it is located at the outer parts of the fruit such as the root and stem). Therefore relevant in **ethylene processes**.

**3136_t:**

Transcription factor 
 
**Volcano plot aril - 5 samples**

Here, different cultivars of the fruit were gathered based on that the smaples were taken from the aril of the fruit. The two cultivars were musang king and Monthong. In total there were 5 samples: 2 from Musang King and 3 from Monthong.
![02_volcano_plot_aril](https://github.com/elinnberg/Genome_analysis/assets/114988747/93b96600-021b-4750-b5b5-244d167631a6)

For this volcano plot it seemingly looks like there is no significant genes of interest when comparing cultivars of the fruit. While not as many variations is to be expected when comparing the same tissue between cultivars, it is surprising that there are no significant genes in this analysis. It might be possible that if the braker annotation through augustus could possibly have resulted in a more detailed volcano plot.

**PCA plot**

![01_pca_plot](https://github.com/elinnberg/Genome_analysis/assets/114988747/415e8edc-cfc2-41cc-b0c4-7356c374251b)

This showcases the variance between the different types of samples. Generally, the aril in both species are quite far apart from the other types of tissues, which shows how different they are in their expression. A lot of the samples from aril are close together in the plot, indicating their similarity. However, all of them are not as close as one would expect based on the Volcano plot. The leaf and root are close together on the plot, as would be expected since they are both on the outside of the plant.

Based on the results from the PCA-plot another differental expression was performed for the aril based on solely the aril samples that are far away from another (SRR6040094, SRR6040097 and SRR6156066).

**Volcano plot aril - 3 samples**

![04_volcano_plot_aril](https://github.com/elinnberg/Genome_analysis/assets/114988747/5811db72-7623-4c2a-a01e-309e1380677c)

This volcano plot is the result of 2 musang king aril samples and one from Monthong.

**Heatmap of Cultivars**

![image](https://github.com/elinnberg/Genome_analysis/assets/114988747/f9a321bc-7f21-4e02-87b2-14606470f673)

The first 7 genes are related to DNA bidning and ATP processes that could be present in multiple plants. However these are not visible in the Musang King cultivars. This could potentially be due to different methods of extraction, or perhaps differennt performance of the sequencing of the RNAseq, since it was sequenced in different experiments.

However there are some one genes that are higly expressed in the Musang King cultivar that is not as much in the Monthong Cultivar, one of these: **2611_t** is a gene coding for. Glutamate-cysteine ligase (GSH1), which is highly relevant to sulfur regulation since it is tied to sulfur metabolism.


## Discussion
In the result comparing tissues it is apparent that the aril of the fruit expresses a lot of genes that could be common within the flesh of a fruit. And the heatmap showcases that there is a large difference between the genes expressed in the aril vs other tissues, which is to be expected as they are very different to another. With tissues asuch as leaf, root and stem showing more simialrities to another in expression. 

The litterature this project is based on mentions how the analysis found high expressions of sulfur-containing metabolites and proteins involved in ethylene regulation in the aril of the musang king cultivar of the duran fruit. This is the cultivar that has the distinct potent smell and flavour. Which could indicate that these findings are conencted to its flavour. At least one sulfur-related gene was found here among the significant genes found in the aril of the musang king cultivar. As well as a few genes involved in ethylene processes. Which confirms that these are present int he aril of the musang king. However, the comparison between the cultivars did not provide any genes of significance.

For the analysis regarding the different cultivars: When scaled down, one key difference in expression of sulfur-containing metabolites could be found between single samples. However, since it was scaled down, no final conclusions can be drawn. When using all smaples gathered for this experiment, no statistically significant genes were found between the different cultivars. Again, the genemark, used as the base of the htseq counts, might not have been the most detailed and an improvement for better results would definetly be to manage to load an augustus file instead of the genemark one.

Something important to take into account is that this analysis in comparison to the litterature, only focuses on one single scaffold, which might not be coding for the types of enzymes found in the article. It might be located somewhere else in the genome. Which could also be an explanation for not many significant differences between the musang king and Monthong. Even though Monthong is the cultivar without the sulfury smell, the genes coded on scaffold 10 might have a similar function between these 2 cultivars.