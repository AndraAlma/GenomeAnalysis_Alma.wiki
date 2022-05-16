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

The papers had: 88.78% both surviving, 86.18%, 75.17%, 57.25%, 88.88%. 
Dropped: 54860(0.22%), 295365(1.09%), 86463(0.42%), 55422(0.22%), 40693(0.17%)

**How can this affect your future analyses and results?**

As very little data was dropped, less than 1 percent in most the samples, this should not affect the further analysis to any greater extent.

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

The ideal is getting one single contig covering the whole genome, although I obtained 2 which is due to the starting point of the circular genome being in a different point than the actual genome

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
