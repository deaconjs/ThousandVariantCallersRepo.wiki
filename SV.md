## Structural Variant Callers


|Caller|Year|From|Study|Source|Algorithm|
|------|----|----|-----|------|---------|
|[svaba](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#svaba)|2017|Broad Institute|[study](http://biorxiv.org/content/early/2017/02/01/105080)|[source](https://github.com/walaj/svaba)|
|[valor](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#valor)|2017|Bilkent University|[study](https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-016-3444-1)|[source](https://github.com/BilkentCompGen/Valor)|
|[novobreak](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#novobreak)|2017|University of Texas Maryland Anderson Cancer Center|[study](http://www.nature.com/nmeth/journal/v14/n1/full/nmeth.4084.html)|[source](https://github.com/abjonnes/novoBreak)|
|[vardict](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#vardict)|2016|Astra Zeneca|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4914105/)|[source](https://github.com/AstraZeneca-NGS/VarDict)|split-read start, paired end, soft clipping, explicit alignment|
|[gridss](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#gridss)|2016|Walter and Eliza Hall Institute of Medical Research|[study](http://smbe-2016.p.asnevents.com.au/days/2016-07-05/abstract/35482)|[source](https://github.com/PapenfussLab/gridss/)|
|[sv-bay](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#sv-bay)|2016|Curie Institute|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4896370/)|[source](https://github.com/InstitutCurie/SV-Bay)|discordant reads, classify, read coverage, bayesian caller|
|[cosmos](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#cosmos)|2016|Advanced Industrial Science and Technology (AIST), Tokyo|[study](http://nar.oxfordjournals.org/content/44/8/e78)|[source](http://wall-lab.stanford.edu/projects/cosmos/)|discordant reads, classify, read coverage, score by binom dist on flanking read depths|
|[svstat](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#svstat)|2016|Baylor College of Medicine|[study](https://scfbm.biomedcentral.com/articles/10.1186/s13029-016-0051-0)|[source](https://github.com/abjonnes/novoBreak)|
|[svelter](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#svelter)|2016|University of Michigan|[study](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-016-0993-1)|[source](https://github.com/mills-lab/svelter)|
|[skald](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#skald)|2016|University of Kansas Medical Center|[study](http://www.nature.com/articles/npjgenmed201626?utm_source=feedburner&utm_medium=feed&utm_campaign=Feed%3A+npjgenmed%2Frss%2Fcurrent+(npj+Genomic+Medicine))|N/A|
|[devro](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#devro)|2016|Uppsala University|[study](http://biorxiv.org/content/early/2016/12/15/094474)|N/A|
|[seq2c](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#seq2c)|2015|AstraZeneca|[study](http://cancerres.aacrjournals.org/content/76/14_Supplement/5268.short)|[source](https://libraries.io/github/AstraZeneca-NGS/Seq2CJava)|
|[manta](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#manta)|2015|Illumina|[study](https://academic.oup.com/bioinformatics/article-lookup/doi/10.1093/bioinformatics/btv710)|[source](https://github.com/Illumina/manta)|split-read start, paired end, soft clipping, classification, assembly|
|[metasv](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#metasv)|2015|Bina/Roche|[study](https://www.ncbi.nlm.nih.gov/pubmed/25861968)|[source](http://bioinform.github.io/metasv/)|meta-caller|
|[wham](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#wham)|2015|U of Utah|[study](http://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004572)|[source](https://github.com/zeeev/wham)|soft-clipping, cluster alternative alignments from bwa output|
|[breakmer](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#breakmer)|2015|Broad, MacConaill|[study](http://nar.oxfordjournals.org/content/43/3/e19)|[source](https://github.com/ccgd-profile/BreaKmer)|split-read start, paired end, soft clipping, assemble kmer collections of sv reads|
|[indelminer](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#indelminer)|2015|Penn State U|[study](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/s12859-015-0483-6)|[source](https://github.com/aakrosh/indelMINER)|split-read start, paired end, soft clipping, explicit alignment (indel)|
|[breakseek](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#breakseek)|2015|Chinese Academy of Sciences|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4538813/)|[source](https://sourceforge.net/projects/breakseek/)|soft-clipping, paired-end classification, sophisticated probabilistic scoring for indels|
|[raptr-sv](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#raptr-sv)|2015|USDA|[study](https://academic.oup.com/bioinformatics/article/31/13/2084/195773/RAPTR-SV-a-hybrid-method-for-the-detection-of)|[source](https://github.com/njdbickhart/RAPTR-SV)|split-read start, paired end, soft clipping|
|[speedseq](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#speedseq)|2015|WashU St Louis, Hall|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4589466/)|[source](https://github.com/hall-lab/speedseq)|
|[lumpy](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#lumpy)|2014|U Virginia|[study](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2014-15-6-r84)|[source](https://github.com/arq5x/lumpy-sv)|breakpoint probability map, read-pair, split read, read-depth|
|[scalpel](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#scalpel)|2014|Cold Spring Harbor, Simons Center for Quantitative Biology|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4180789/)|[source](http://scalpel.sourceforge.net/)|de bruijn graph, iterative k-mer adjustment|
|[gindel](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#gindel)|2014|U Conneticut|[study](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0113324)|[source](https://sourceforge.net/projects/gindel/)|Support Vector Machine (SVM)|
|[gustaf](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#gustaf)|2014|Freie U, Berlin|[study](http://bioinformatics.oxfordjournals.org/content/30/24/3484)|[source](http://www.seqan.de/apps/gustaf/)|split-read start, align unmapped reads for breakpoints|
|[smufin](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#smufin)|2014|Barcelona Supercomputing Center|[study](http://www.nature.com/nbt/journal/v32/n11/full/nbt.3027.html)|[source](http://cg.bsc.es/smufin/)|somatic reference free, quaternary sequence tree|
|[socrates](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#socrates)|2014|The Walter and Eliza Hall Institute of Medical Research|[study](http://bioinformatics.oxfordjournals.org/content/30/8/1064)|[source](https://github.com/PapenfussLab/socrates)|split-read start, merge clusters|
|[ulysses](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#ulysses)|2014|Lab of Computational and Quantitative Biology, Paris|[study](http://bioinformatics.oxfordjournals.org/content/31/6/801.full?keytype=ref&%2520ijkey=fiLPQEO731TMaNt)|[source](http://www.lcqb.upmc.fr/ulysses/#citeUlysses)|
|[vivar](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#vivar)|2014|Ghent U, Belgium|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4264741/)|[source](https://www.cmgg.be/vivar/)|
|[bellerophon](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#bellerophon)|2013|Case Western|[study](https://www.ncbi.nlm.nih.gov/pubmed/23734783)|[source](http://cbc.case.edu/Bellerophon/)|discordant reads, interchromosomal, soft-clipping breakpoints|
|[sv-m](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#sv-m)|2013|Max Planck Institute|[study](https://bmcgenomics.biomedcentral.com/articles/10.1186/1471-2164-14-132)|[source](https://github.com/BorgwardtLab/Indel-Prediction-SV-M)|
|[pesv-fisher](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#pesv-fisher)|2013|Center for Genomic Regulation, Spain|[study](https://www.ncbi.nlm.nih.gov/pubmed/23704902/)|[source](http://gd.crg.eu/tools/)|
|[isvp](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#isvp)|2013|Tohoku University, Japan|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4029547/)|[source](http://nagasakilab.csml.org/en/isvp)|meta-caller|
|[meerkat](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#meerkat)|2013|Harvard, Park|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3704973/)|[source](http://compbio.med.harvard.edu/Meerkat/)|discordant reads, classify, recognize specific complex events e.g. repair pathways|
|[soapindel](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#soapindel)|2013|BGI Shenzhen|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3530679/)|[source](http://soap.genomics.org.cn/soapindel.html)|de bruijn graph, identifies breakpoints from discordant reads|
|[softsearch](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#softsearch)|2013|Mayo Clinic, Kocher|[study](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0083356)|[source](http://bioinformaticstools.mayo.edu/research/softsearch/)|soft-clipping, heuristic, number of soft-clipped reads|
|[tigra](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#tigra)|2013|WashU MD Anderson Cancer Center, Weinstock|[study](http://genome.cshlp.org/content/early/2013/12/04/gr.162883.113)|[source](http://bioinformatics.mdanderson.org/main/TIGRA)|de bruijn graph, requires input break points|
|[delly](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#delly)|2012|EMBL|[study](http://bioinformatics.oxfordjournals.org/content/28/18/i333.abstract)|[source](https://github.com/dellytools/delly)|discordant reads, classify, adds long-range mate pairs, split reads to get breakpoint|
|[cn.mops](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#cn.mops)|2012|Johannes Kepler U, Australia|[study](http://nar.oxfordjournals.org/content/40/9/e69)|[source](http://www.bioconductor.org/packages/release/bioc/html/cn.mops.html)|
|[battenberg](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#battenberg)|2012|Welcome Trust Sanger Institute, UK|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3428864/)|N/A|
|[breakpointer](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#breakpointer)|2012|Max Plank Institute, Haas|[study](http://bioinformatics.oxfordjournals.org/content/28/7/1024)|[source](https://github.com/ruping/Breakpointer)|
|[clever](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#clever)|2012|Life Sciences Group, Amsterdam|[study](http://bioinformatics.oxfordjournals.org/content/28/22/2875.long)|[source](http://www.mybiosoftware.com/clever-2-0rc1-clique-enumerating-variant-finder.html)|discordant reads, cluster on concordant pairs|
|[forestsv](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#forestsv)|2012|University of California San Diego, Sebat lab|[study](https://www.ncbi.nlm.nih.gov/pubmed/22751202)|[source](http://sebatlab.ucsd.edu/index.php/software-data)|
|[gasvpro](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#gasvpro)|2012|Brown U|[study](http://genomebiology.biomedcentral.com/articles/10.1186/gb-2012-13-3-r22)|[source](https://code.google.com/archive/p/gasv/)|
|[prism](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#prism)|2012|U Toronto,|[study](http://bioinformatics.oxfordjournals.org/content/28/20/2576)|[source](http://compbio.cs.toronto.edu/prism/)|
|[splitread](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#splitread)|2012|Howard Hughs Medical Institute|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3269549/)|[source](http://splitread.sourceforge.net/)|split-read start, hamming distance, de novo via read depth|
|[clipcrop](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#clipcrop)|2011|U Tokyo|[study](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-12-S14-S7)|[source](https://github.com/shinout/clipcrop)|
|[crest](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#crest)|2011|St Jude, Zhang|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3527068/)|[source](http://www.stjuderesearch.org/site/lab/zhang)|soft-clipping, binomial distribution, assembly/mapping|
|[genomestrip](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#genomestrip)|2011|Broad, McCarroll|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5094049/)|[source](http://software.broadinstitute.org/software/genomestrip/)|discordant reads, reassemble by allele, read-depth, breakpoint database|
|[ingap-sv](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#ingap-sv)|2011|Chinese Academy of Sci, Zhao|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3125812/)|[source](http://ingap.sourceforge.net/)|depth of coverage, paired end|
|[hydra](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#hydra)|2010|U Va|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2860164/)|[source](https://code.google.com/archive/p/hydra-sv/)|split-read start, paired end|
|[age](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#age)|2010|Yale, Gerstein|[study](http://bioinformatics.oxfordjournals.org/content/27/5/595.abstract)|[source](http://sv.gersteinlab.org/age/)|
|[slope](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#slope)|2010|WashU St Louis, Pfiefer|[study](https://academic.oup.com/bioinformatics/article/26/21/2684/214667/SLOPE-a-quick-and-accurate-method-for-locating-non)|[source](http://www-genepi.med.utah.edu/suppl/SLOPE/slope_guide.txt)|
|[svdetect](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#svdetect)|2010|Curie Institute|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2905550/)|[source](http://svdetect.sourceforge.net/Site/Manual.html)|discordant reads, classify, sliding window clustering, mate-pair|
|[svmerge](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#svmerge)|2010|Sanger Institute|[study](http://genomebiology.biomedcentral.com/articles/10.1186/gb-2010-11-12-r128)|[source](http://svmerge.sourceforge.net//)|meta-caller|
|[pindel](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#pindel)|2009|EMBL, Ning|[study](https://www.ncbi.nlm.nih.gov/pubmed/19561018)|[source](http://gmt.genome.wustl.edu/packages/pindel/index.html)|split-read start|
|[breakdancer](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#breakdancer)|2009|WashU St Louis, Mardis|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC3661775/)|[source](http://gmt.genome.wustl.edu/packages/breakdancer/)|discordant reads, classify, maq-based|
|[breakseq](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#breakseq)|2009,15|Yale, Gerstein|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2951730/)|[source](http://sv.gersteinlab.org/breakseq/)|map reads to breakpoints|
|[pemer](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#pemer)|2009|Yale, Gerstein|[study](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2688268/)|[source](http://sv.gersteinlab.org/pemer/)|split-read start, merge clusters|

### svaba 

Author:  perform local assembly to create consensus contigs from sequence reads with
divergence from the reference, and to apply this procedure to every region of the genome. The
contigs are then compared to the reference to annotate the variants. By uniting the different
classes of variant-supporting reads into a single framework, we further expect that this assemblyfirst
approach would be effective for variants of all sizes and require few parameters

Notes: low memory, fast

### valor

Author:  (variation using long range information). Briefly, valor searches for both read pair and split clone sequence signatures using the mapping locations of long range sequencing reads, and requires split clones from different pools to cluster at the same putative inversion breakpoints. Ambiguity due to multiple possible pairings of split clones are resolved using an approximation algorithm for the maximal quasi clique problem.

Notes: long range sequencing e.g. 10X Genomics linked-read sequencing, pooled clone sequencing

### novobreak

Author: obtains genome-wide local assembly of breakpoints from clusters of reads sharing a set of k-mers uniquely present in a subject genome but not in the reference genome or any control data. When applied to somatic breakpoint detection from matched tumor and normal tissue data, novoBreak first constructs a hash table from the tumor reads, containing all the k-mers, their host reads and frequencies in the set. Next, it filters out k-mers representing reference alleles or sequencing errors, and retains those representing variants or novel sequences not present in the reference genome. It then queries the normal reads and further classifies the k-mers into 1) germline k-mers, those present in both the tumor and the normal genome, and 2) somatic k-mers, those present in the tumor but not the normal genome. Then, novoBreak identifies clusters of read pairs spanning each somatic breakpoint, and assembles each cluster of reads into contigs. By comparing the resulting high-quality contigs with the reference, novoBreak identifies breakpoints and associated SVs. Finally, novoBreak quantifies the amount of the supporting evidences at each breakpoint and outputs a final report.

### vardict

Author: "Calls SNV, MNV, InDels, complex and structural variants, performs local realignments on the fly. Performance scales linearly to sequencing depth. Performs amplicon aware variant calling for polymerase chain reaction (PCR)-based targeted sequencing often used in diagnostic settings. Is able to detect PCR artifacts. Detects differences in somatic and loss of heterozygosity variants between paired samples."

comments: Efficient with ultra deep seq. calls complex variants (same read, multiple vars). filters PCR artifacts. Estimates SV allele frequency. Large insertions not yet called. inter-chromosomal fusion not yet called. can perform amplicon-aware calling but for single samples only.

validated vs: GATK UG/HC, Freebayes, varscan, pindel, scalpel, manta, lumpy

used by: SomaticSeq, RAVE, bcbio

benchmarked in: bcb8


### gridss

Author: GRIDSS is composed of an assembler that performs alignment-constrained whole genome breakend assembly using a novel positional de Bruijn graph algorithm and a probabilistic structural variant caller that combines assembly, split read, and read pair evidence in a unified variant scoring model. Our novel assembly approach identifies breakend contigs, that is, contigs assembled from a single side of a breakpoint. By incorporating positional information into the assembly graph GRIDSS performs whole genome assembly of all contigs, with no separation into windows or prior identification of candidate regions required.

Used by: bcbio

### sv-bay
Author: we combine both PEM signatures and information about changes in DOC in regions flanking each candidate rearrangement. Our method takes into account GC-content and mappability. The use of a Bayesian framework based on both PEM and DOC information allows us to significantly decrease the level of false positive predictions while retaining high sensitivity. Additionally, SV-Bay infers 15 different types of structural variant from the detected novel genomic adjacencies

Validated with: gasvpro, breakdancer, lumpy, delly

Notes: works with paired end or mate pair; analyzes tumor/normal pair concurrently

### cosmos

Author: compares the mapping read status of paired-end short reads in a tumor sample with a normal sample in an asymmetric manner: groups of discordant read pairs, which are indicative of SVs, are generated from the tumor sample, following which the groups are filtered against individual discordant read pairs, instead of the group equivalents, in the normal sample to eliminate false positives. Next, we introduce the concept of strand-specific read depth, which allows prioritization of candidate SVs more efficiently than the conventional strand-independent read depth. 

Validated with: Breakdancer, GasVPro, Delly, Lumpy, first using synthetic SVs introduced to hg19 with simulated impurity levels, then using hypermutable mouse ESC model with gamma irradiation

Notes: compares the statistics of the mapped read pairs in tumor samples with isogenic normal control samples in a distinct asymmetric manner

### svstat

Author: we explored methods for quantifying support for nucleotide-resolved breakpoints of SVs without PE, SR, or DN. all reads are aligned to the reference genome... Recurrent alignment stop or start coordinates indicate candidate breakpoints... Candidate breakpoint regions are paired with each other to form a sequence “library” of candidate junctions. Stack reads are then aligned to the library of candidate SVs, and evidence for each candidate junction (C) is calculated based on 1) the number of bases in the tails aligned to the partner region, and 2) the quality scores of the alignments.

### svelter

### skald

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)

### devro

### seq2c

### manta

### metasv

### wham

### breakmer

### indelminer

### breakseek

### raptr-sv

### speedseq

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)

### lumpy

### scalpel

### gindel

### gustaf

### smufin

### socrates

### ulysses

### vivar

### bellerophon

### sv-m

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)

### pesv-fisher

### isvp

### meerkat

### soapindel

### softsearch

### tigra

### delly

### cn.mops

### cpgbattenberg

### breakpointer

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)

### clever

### forestsv

### gasvpro

### prism

### splitread

### clipcrop

### crest

### genomestrip

### ingap-sv

### hydra

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)

### age

### slope

### svdetect

### svmerge

### pindel

### breakdancer

### breakseq

### pemer

[top](https://github.com/deaconjs/ThousandVariantCallersRepo/wiki/SV#structural-variant-callers)
