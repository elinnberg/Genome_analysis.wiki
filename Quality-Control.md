The data used for this project is a specific scaffold of a Durian fruit.The project will perform assembly and annotation through pacbio long reads as wel as illumina short reads. There is also expression genes (illumina) from different isolates that will provide the base for expression analysis on different parts of the fruits of different species.

## FastQC
Quality control is perfromed on the provided illumina short reads through the program FastQC. The output from Fast QC is a htlm file: SRR6058604_scaffold_10.1P_fastqc.html

![2024-05-15 (1)](https://github.com/elinnberg/Genome_analysis/assets/114988747/9a103796-316a-409a-b20c-20ce70ebdeb8)


The results indicated a quite high quality in the sample (as to be expected since the samples used for this project were already processed somewhat). There are a lot of even graphs.

Quality control is also performed on the transcriptome for the functional annotation. FastQC is performed on the paired end reads beofre trimming generates the result below, read 1 to the elft, read 2 to the right.
<p align="center">
  <img src="https://github.com/elinnberg/Genome_analysis/assets/114988747/6b2ddc28-a1c0-4081-8596-6776a1c5485f" alt="Image 1" width="300"/>
  <img src="https://github.com/elinnberg/Genome_analysis/assets/114988747/2ce0fd05-7906-4a83-87c4-704bc5bb646d" alt="Image 2" width="300"/>
</p>

## Trimmomatic

After using trimmomatic the FastQC results showcased some improvement. Especially in the variance of the quality score becoming a bit tighter.

<p align="center">
  <img src="https://github.com/elinnberg/Genome_analysis/assets/114988747/5b20a53f-49df-4e39-8bc2-34930cf3c929" alt="Image 1" width="300"/>
  <img src="https://github.com/elinnberg/Genome_analysis/assets/114988747/92e9b8b0-7338-4f95-a92a-3dcbe5178556" alt="Image 2" width="300"/>
</p>

