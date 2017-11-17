Swi9 [2017 Study](https://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-016-1417-7) compares 9 SNV
deepSNV, GATK HaplotypeCaller, GATK UnifiedGenotyper, JointSNVMix2, MuTect, SAMtools, SiNVICT, SomaticSniper, and VarScan2 and does parameter selection on some of the callers

Gor4 [2016 Study](https://www.nature.com/articles/srep36540) compares 4 SNV
Varscan, SomaticSniper, Strelka and MuTect2 


Den9 [2016 Study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4803342/) compares 9 SNV/indel callers
EBCall, Mutect, Seurat, Shimmer, Indelocator, Somatic Sniper, Strelka, VarScan 2 and Virmid 


Bcb8 [2015](http://bcb.io/2015/03/05/cancerval/) compares 8 variant callers
[evaluated](https://bcbio-nextgen.readthedocs.io/en/latest/contents/testing.html#cancer-tumor-normal) cancer tumor/normal variant calling with [synthetic dataset 3](https://www.synapse.org/#!Synapse:syn312572/wiki/62018) from the DREAM challenge, using multiple approaches to detect SNPs, indels and structural variants 
MuTect, VarDict, FreeBayes, Varscan, Scalpel, LUMPY, DELLY, WHAM


Bcb3 compares 3 SV variant callers (2014)
delly, lumpy, cm.mops
uses 12878 trio for validation


Bro5 [2014 Study](https://academic.oup.com/bioinformatics/article/30/20/2843/2422145) compares 5 haplotyping variant callers with different mappers
GATK HC, GATK UG, Platypus, FreeBayes, SAMTools


Qia5 [2014 Study](https://www.ncbi.nlm.nih.gov/pubmed/24678773) compares 5 somatic mutation callers
GATK UG with subtraction, MuTect, Strelka, SomaticSniper and VarScan2 


Aus4 [2013 Study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3753564/) compares 4 variant callers on cancer/normal exome somatic tumor data
VarScan, SomaticSniper, JointSNVMix and Strelka 
"the proportion of somatic sites found by any other caller (at any probability threshold) improves as the candidate sets are reduced to their top calls. "


Van6 [2013 Study](https://genomemedicine.biomedcentral.com/articles/10.1186/gm495) compares 6 SNV/indel callers
JointSNVMix, SomaticSniper, Strelka, and VarScan 2, MuTect and EBCall


CSH5 [2013 Study](https://genomemedicine.biomedcentral.com/articles/10.1186/gm432) compares 5 pipelines
SOAP, BWA-GATK, BWA-SNVer, GNUMAP, and BWA-SAMtools 


Bcb3 variant caller [comparison](https://bcbio.wordpress.com/2013/10/21/updated-comparison-of-variant-detection-methods-ensemble-freebayes-and-minimal-bam-preparation-pipelines/) (2013): GATK UG, GATK HC both with and without Picard and GATK adjustments, and FreeBayes
GATK UG, GATK HC, Freebayesl tools, where the maximum sensitivity was 71% with the same precision. "
