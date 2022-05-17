# RNA preprocessing
**What is the structure of a FASTQ file? How is the quality of the data stored in the FASTQ files? How are paired reads identified?**
 
The FASTQ files start with an identifier, followed by the sequence. The last line then has quality values in ASCII characters. In the identifier, there is a <read> attribute, that will then be put to 1 and 2 respectively for each of the paired reads. 

**How is the quality of your data?**

The quality of the data is not the best, there is a lot of flagged attributes, for example per base sequence content, sequence duplication and adapter content.

**What can generate the issues you observe in your data?**

The per base sequence content could be due to a PCR bias, as well as the sequence duplications. The issue is GC content could be due to contamination, and the sequence length distribution could be due to the fact that the sequences are simply no the same length.

**Can these cause any problems during subsequent analyses?**

Sequence duplications can cause some skewed results so it’s important to keep this in mind, as well as the issues with sequence content. The Length distribution should not be an issue.

**How many reads have been discarded after trimming?**

The samples had: 88.78% both surviving, 86.18%, 75.17%, 57.25%, 88.88%. 
Dropped: 54860(0.22%), 295365(1.09%), 86463(0.42%), 55422(0.22%), 40693(0.17%)

**How can this affect your future analyses and results?**

As very little data was dropped, less than 1 percent in most the samples, this should not affect the further analysis to any greater extent. We still have a lot of data to work with and the data that was dropped was most likely adapters or low quality data, so the data is now of greater quality.

**How is the quality of your data after trimming?**

The quality is slightly better, the main improvements are the adapter content and the per base sequence quality

**What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

Leading and trailing removes leading or trailing low quality data, whereas the sliding window scans a window of a set size and removes data under a set quality threshold.

# Assembly
**What information can you get from the plots and reports given by the assembler (if you get any)?**

The assembly report tells us the amount of reads and bases found before and after preprocessing, as well as the coverage. It also tells us about the k-mers found, the number of reads with or without overlaps as well as some statistics on the trimming.

**What intermediate steps generate informative output about the assembly?**

The intermediate steps are the correction and trimming of reads

**How many contigs do you expect? How many do you obtain?**

The ideal is getting one single contig covering the whole genome, although I obtained two. One of these seem to be unaligned according to the Quast report, so this could be some form of contaminant.

**What is the difference between a ‘contig’ and a ‘unitig’?**

A contig is a set of reads that spans an interval of the genome, whereas a unitig is a set of reads or part of a contig that has very high confidence, and no competing overlaps

**What is the difference between a ‘contig’ and a ‘scaffold’?**

A scaffold is the whole set of contigs and the gaps between them spanning the contigs.

**What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer?**

K-mers are sub-pieces of the sequence of size k.  They are used to find where the reads overlap each other. By picking a small k-mer size we will get a bigger chance of the k-mers overlapping, but it will make the assembly harder as there will be more ambiguity. There might also be issues with correctly assembling repeats, as the small k-mers won’t cover the whole repeat. If we on the other hand choose larger k-mers, we will get an easier assembly as there are less possible paths if using a graph. It also means that there is a bigger chance to not find any overlaps that is large enough, leading to gaps in the scaffold.

**Some assemblers can include a read-correction step before doing the assembly. What is this step doing?**

The correction step can create a consensus to replace/correct some low quality sequences to improve the quality.

**Can you see any other letter apart from AGTC in your assembly? If so, what are those?**

No, not apart from the header

# QA
**What do measures like N50, N90, etc. mean?**

N50 tells us the shortest contig length at 50% of the genome length, N90 is the same measure but at 90% of the total genome length. The N50 is then basically the median of the contig lengths assuming the contigs cover the whole genome.

**How can they help you evaluate the quality of your assembly?**

A high N50 score shows that we have longer, higher quality contigs covering more of the genome than if we have many many small fragments . 

**Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)**

I would say the total size of the contigs, to see how well that add up to the total genome size. Even if we have a high N50 and good coverage, it doesn’t matter if we’ve only assembled a half genome.

**How does your assembly compare with the reference assembly? What can have caused the differences?**

My assembly is very similar to the reference assembly, the GC content only differs by 0.09%, with a genome fraction of 97,57% covering almost the whole reference assembly. Any differences in the plots can be explained by a different starting point in the genomes.

**Why do you think your assembly is better/worse than the public one**

Probably worse, the public one might have other settings that are more well-tried.


# Annotation
**What types of features are detected by the software? Which ones are more reliable a priori?**

CDS, tRNA, rRNA, tmRNA and miscellaneous. The most reliable ones would be the tRNA and rRNA that are very conserved.

**How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?**

CDS: 2653 present, tRNA: 51 present, rRNA: 6 present, misc_feature: 1 present, tmRNA: 1 present
Author found: CDS: 2486, tRNA: 48, rRNA: 6 , misc_feature/CRISPR: 1 present, tmRNA: 1 
That means our results differ by 167 CDS & 3 tRNA

**Why is it more difficult to do the functional annotation in eukaryotic genomes?**

Eukaryotic genomes have both introns and alternative splicing which complicate protein prediction, and they have no upstream regulation that is conserved.

**How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?**

1388 hypothetical proteins. This is because Prokka hasn’t found any match for these proteins and cannot annotate them in a better way even though they are identified as possible proteins by the algorithm. Something that could improve this might be to provide a reference genome with similar annotations.

**How can you evaluate the quality of the obtained functional annotation?**

We can look at similar genomes and compare, if any similarly annotated genomes have known functions we can compare and see how well the functional annotation matches.

**Extra analysis: How comparable are the results obtained from two different structural annotation softwares?**

I have annotated with Prokka and EggNOGmapper. As EggNOGmapper was run on the results from Prokka the amount of CDS found do not differ, although there is a big difference in how much information is found. With prokka we recieve a file based on the locus tag, and then it tells us the predicted protein product with it's name. EggNOGmapper on the other hand takes this information and gives us more information about the actual proteins. Here we see both the COG category, telling us a general functionality, a description, the preferred name of the protein, the COG "code" and some more values/categories specific for the groupings. Therefore, I will conclude that the information from Prokka might be sufficient to get the basic information and find candidate genes for further investigation, whereas eggNOGmapper gives us more information that's good if we want to find specific functions in the organisms.

# Homology Search
**How relevant is the output format that you choose?**

In this case we need it to be in a crunch format for the ACT synteny comparison to work.

**How do the resulting hits vary when you change the minimum e-value?**

**How is the alignment score calculated?**

The alignment score is a sum of the scores assigned for a matched pair, and the scores for all gaps in the alignment.

**How important is the number of threads when you blast against a database, or against a particular sequence?**

For a particular sequence, it might matter less, but for blasting against a whole database one might want to use more threads to decrease running time.


# Mapping
**What percentage of your reads map back to your contigs? Why do you think that is?**

Just counting the alignments in the bam files, we get that: samtools flagstat ERR2036630.sorted.bam

29: Raw: 43107186, mapped: 42928053, 99,58%

30: Raw: 43416760, mapped: 43258096, 99,63%

31: Raw: 30901670, mapped: 21482013, 69,52%

32: Raw: 31052296, mapped: 22234621, 71,60%

33: Raw: 44261566, mapped: 44159150, 99,77%

**What percentage of reads map to genes?**

This is calculated by 1-(not aligned or too log quality/total reads), the numbers are gotten from samtools flagstats as above and from the mapped read counts text file.

29: 1-((127990+22481089+111322)/43107186)= 1-0.5270676=47,29%

30:44,70%

31: 66,75%

32: 51,77%

33: 46,92%

**How many reads do not map to genes? What does that mean?**

This was calculated as reads that didn’t map or too low quality/total reads that mapped

29:52,93%

30: 55,50%

31: 47,82%

32: 67,35%

33: 53,21%

**What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects?**

If the mRNA doesn’t map this could be due to either contamination, that the sequences simply aren’t the same or for example chimeric reads where several exons have fused to the extent where they don’t match the reference genome. For eukaryotes we also have to consider, for example, alternative splicing where the mRNA might not cover the whole gene. 

**How does that relate to the type of sequencing data you are mapping? What do you interpret from your read coverage differences across the genome?**

What we can say about this is that is varies between the two cultures. We can see clear differences in how many reads mapped back to contigs, with the continuous cultures having over 99%, and the batch cultures having ~70%. We can also see that more of the batch cultures mapped back to genes than in the continuous cultures. This shows a difference in coverage, that more of the batch cultures mapped back to genes, and we can conclude that the bioleaching cultures expressed more of the proteins than the continuous cultures.


**Do you see big differences between replicates?**

No, the replicates within each culture follows similar trends. 

# Read Counting
**What is the distribution of the counts per gene?**

This varies a lot, both between the different genes but also between the different cultures. We have some where all the  counts are really low, and some where one culture expresses >10 times more than the other. 

For example:

|Cont. |Cont.|Batch|Batch|Cont.|
|-----|-----|-----|-----|-----|
|0|0|3|0|0|
|18727|11546|139263|107503|16246|

**Are most genes expressed? How many counts would indicate that a gene is expressed?**

Yes, most genes are expressed. Looking at the count file, there are only a couple at the top and bottom that have no counts. How many counts depends on what the gene and the biological interpretations?


# Expression Analysis
**If your expression results differ from those in the published article, why could it be?**

They do not necessarily differ, but as they have identified more proteins than my analysis, my conclusions are not as extensive. My findings regarding metal resistance proteins are the same as in the article, with the CusAB being highly expressed in bioleaching cultures.  Additionally, in the top 5 highest log fold change proteins in bioleaching cultures, I found two proteins regarding flagellar biosynthesis and site-determination, which corresponds to the article’s findings that these proteins were enhanced in the batch cultures.

**How do the different samples and replicates cluster together?**

The samples cluster together quite well in their condition, as can be seen in [this plot.](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Fig_diffexp_PCA.png) The replicates within each condition are also close together, as the PC2 only has an 8% variance.

**What effect and implications has the p-value selection in the expression results?**

The p-value is important as it tells us how many of our tests we accept to be false positives.

**What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant?**

The p-value tells us the probability that the result is purely by chance, and the q-value is adjusted to also account for the false positive rate, therefore the q-value is better to use.

**Do you need a normalization step? What would you normalize against? Does DESeq do it?**

Yes we do, we need to normalize against for example read length as this can skew the analysis if many reads have mapped to the same feature due to its length. DESeq does this for us.
