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

**How can this affect your future analyses and results? **

As very little data was dropped, less than 1 percent in most the samples, this should not affect the further analysis to any greater extent.

**How is the quality of your data after trimming?**

The quality is slightly better, the main improvements are the adapter content and the per base sequence quality

**What do the LEADING, TRAILING and SLIDINGWINDOW options do?**

Leading and trailing removes leading or trailing low quality data, whereas the sliding window scans a window of a set size and removes data under a set quality threshold.
