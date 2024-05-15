## Htseq
Htseq is a program that counts every gene provided from the annotation. It ocunts (here, for each sample used for RNA sequencing analysis) the amount of gene-coding transcripts detected. This is needed for the DESeq2 analysis. Sicne we need statistics about which genes are expressed more in our sample to determine a difference between samples and/or different cultivars.
To perform the analysis bai files for every star results were used as indexes for the htseq analysis. 
Htseq couldnt take the augustus file (complained that is was in the wrong format) generated from BRAKER. However, it could take the genemark file that is less detailed and refined. This means that the result of the project as is, will not be as refined as it possibly could be.

## DESeq2
Here it is important to differ in the analysis based on cultivar (or something else such as tissue where the RNA sample is taken from). The article mentions that the RNA samples has been taken from multiple culivars of the durian fruit. To investigate biological processes associated with durian fruit traits.
"we sequenced expressed RNAs (RNA-seq) from different plant organs
of the Musang King cultivar, including ripe fruit arils and stem, leaf,
and roots. In addition, we sequenced RNA from ripe fruit arils of
two other durian cultivars"

Here, different at the metadata and the samples are used for the different analysis. One metadata file to usewhen you want to look at cultivars vs tissue. By only choosing transcripts from one cultivar when regarding the difference in the expression on different parts of the fruit and
Only choosing one part of the fruit when looking at expression between cultivars for the same tissue.

### Presenting & Interperating results
Here, the samples beginning with SRR604 were chosen, as they were the isolates provided from the Musang King cultivar of the Durian fruit. The samples were collected from different parts of the fruit (aril, stem, root, leaf)
#### Volcano plot Musang King cultivar
![01_volcano_plot_musangking](https://github.com/elinnberg/Genome_analysis/assets/114988747/f1bac897-96eb-4e5c-98a0-e44c2b6e98a2)

#### Heatmap
![image](https://github.com/elinnberg/Genome_analysis/assets/114988747/59e684b2-4049-4933-8fc0-9b65b41b39dd)

Most expressed genes:
**2811_g**	3641.EOY24105	3.36e-75	232.0	2AQXS@1|root,2RZK0@2759|Eukaryota,37V6Y@33090|Viridiplantae,3GIHV@35493|Streptophyta	35493|Streptophyta	S	invertase inhibitor	-	-	-	-	-	-	-	-	-	-	-	-	PMEI
**1239_t**	3641.EOY22417	1.41e-157	449.0	29FU5@1|root,2RNZZ@2759|Eukaryota,37VT9@33090|Viridiplantae,3GEQP@35493|Streptophyta	35493|Streptophyta	-	-	-	-	-	-	-	-	-	-	-	-	-	-	-
**1324_t**	3641.EOY22640	9.34e-165	467.0	28ME2@1|root,2SIB4@2759|Eukaryota,37YC0@33090|Viridiplantae,3GIHZ@35493|Streptophyta	35493|Streptophyta	K	Myb/SANT-like DNA-binding domain	-	-	-	-	-	-	-	-	-	-	-	-	Myb_DNA-bind_4
**2389_t**	3641.EOY23895	8.59e-297	813.0	COG0626@1|root,KOG0053@2759|Eukaryota,37RGY@33090|Viridiplantae,3GB43@35493|Streptophyta	35493|Streptophyta	E	methionine	-	GO:0000096,GO:0000097,GO:0000098,GO:0001101,GO:0003674,GO:0003824,GO:0003962,GO:0004123,GO:0005488,GO:0005575,GO:0005622,GO:0005623,GO:0005737,GO:0005829,GO:0006082,GO:0006520,GO:0006534,GO:0006555,GO:0006790,GO:0006807,GO:0006950,GO:0007154,GO:0008144,GO:0008150,GO:0008152,GO:0008652,GO:0009056,GO:0009058,GO:0009063,GO:0009066,GO:0009067,GO:0009068,GO:0009069,GO:0009070,GO:0009086,GO:0009087,GO:0009092,GO:0009267,GO:0009414,GO:0009415,GO:0009605,GO:0009628,GO:0009970,GO:0009987,GO:0009991,GO:0010035,GO:0016043,GO:0016053,GO:0016054,GO:0016740,GO:0016765,GO:0016829,GO:0016846,GO:0017144,GO:0018826,GO:0019343,GO:0019344,GO:0019346,GO:0019458,GO:0019752,GO:0019842,GO:0022607,GO:0030170,GO:0031667,GO:0031668,GO:0031669,GO:0033554,GO:0036094,GO:0042221,GO:0042594,GO:0042631,GO:0043167,GO:0043168,GO:0043436,GO:0043933,GO:0044085,GO:0044237,GO:0044238,GO:0044248,GO:0044249,GO:0044272,GO:0044273,GO:0044281,GO:0044282,GO:0044283,GO:0044424,GO:0044444,GO:0044464,GO:0046394,GO:0046395,GO:0048037,GO:0050662,GO:0050667,GO:0050896,GO:0051259,GO:0051260,GO:0051262,GO:0051289,GO:0051716,GO:0065003,GO:0070279,GO:0070887,GO:0071214,GO:0071229,GO:0071265,GO:0071266,GO:0071462,GO:0071496,GO:0071704,GO:0071840,GO:0097159,GO:0104004,GO:1901363,GO:1901564,GO:1901565,GO:1901566,GO:1901575,GO:1901576,GO:1901605,GO:1901606,GO:1901607,GO:1901700,GO:1901701	4.4.1.11	ko:K01761	ko00270,ko00450,map00270,map00450	-	R00654,R04770	RC00196,RC00348,RC01209,RC01210	ko00000,ko00001,ko01000	-	-	-	Cys_Met_Meta_PP

### Alil tissue
Here, different cultivars of the fruit were gathered based on that the smaples were taken from the aril of the fruit. The two cultivars were musang king and Monthong.

![02_volcano_plot_aril](https://github.com/elinnberg/Genome_analysis/assets/114988747/93b96600-021b-4750-b5b5-244d167631a6)

Fo rthis volcano plot it seemingly looks like there is no significant genes of interest when comparing cultivars of the fruit. While not as many variations is to be expected when comparing the same tissue between cultivars, it is surprising that there are no significant genes in this analysis.