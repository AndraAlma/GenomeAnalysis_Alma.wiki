Welcome to the GenomeAnalysis_Alma wiki!

## 1. Assembly
### Method
The assembly of PacBio reads was done with Canu which corrects, trims (preprocesses) and assembles the reads. The version used was 2.0 to avoid having to run 4 cores. The runfile for this can be found [here.](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Code/DNA_Assembly/01_run_assembly.sh) Here it is specified that the genome length is around 2.4 Mbp, which can be seen in Table 1 of the reference article, and that the reads are generated with PacBio. Additionally, the options -p and -d were used to specify the prefix of assembly files and specify the directory to put these in.
Assembly quality check was carried out with MUMmer as per [this](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Code/DNA_Assembly/02_run_assemblyQC.sh) run file. MUMmer aligns the assembled genome to a chosen reference, and then MUMmerplot visualizes this to see how the found contigs line up to the reference. Ideally this will reveal one straight line, indicating one contig perfectly lined up with the reference genome. The quality assessment was run with options -mum, to compute matches that are unique in both reference and query sequences, -b to compute both forward and reverse matches.
Additionally, Quast was run to get more numerical statistics compared to the reference genome.

Running time: Canu: 2h40min, MUMmer: <1min, Quast <1min

### Evaluation
The outputs of the assembly was a .contigs.fasta file with the assembled genome. From the .report file it was seen that Canu found 2 contigs, of size 2600663 and 50869. As seen in the plot below the assembly lines up with the reference quite well. The reason it is split into two lines is due to the circularity of the prokaryotic genome, where the reference genome and the assembled genome simply starts at different points on the genome, and therefore one line ends at the same position as the next line starts.
![Assembly MUMmer](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/DNAQA.png)

From the [Quast report](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Data_and_outfiles/report_quast.pdf) we can see that, for example, there is only a 0.09% difference in GC content between my assembly and the reference, and the N50/NG50/N75 is all equal to the length of the longest contig. Additionally we can see that the longer contig is about the same size as our estimated genome size from the article.

## 2. Annotation
### Method
The annotation was run with Prokka. The program uses Prodigal to find any ORFs and searching for protein homologs to annotate the assembly. The option -prefix was used to name the outfiles. 
### Evaluation
The main outputs of this is the .txt file with a summary, and a .gff file specifying all of the actual features found during annotation. From the .txt output file we see that Prokka has annotated 2653 CDS. In the original article 2541 genes were found, so as this value is relatively close it seems reasonable and the analysis will be carried on with this annotation. Using grep & wc -l in the command line, it was found that there were 1388 hypothetical proteins out of these. This can explain the difference from the article’s findings. 

**EXTRA:**

Prokka was also attempted with the option --proteins [reference strain] but this yielded no difference in results.

Additionally, eggNOGmapper was ran online to get additional information from the Prokka outfile. This generated a .csv outfile, where we see both the name of the protein, a desciption as well as other information about the gene along with a COG (clusters of orthologous groups) category describing the different functions of the genes, see [the question answers](https://github.com/AndraAlma/GenomeAnalysis_Alma/wiki/Questions#annotation) for more on this.

Running time: Prokka: <5min, eggNOG mapper: ~15 min

## 3. Synteny Comparison
### Method
For the synteny comparison, our assembled genome was compared to a reference genome of a closely related species using blastn, for nucleotide comparison. The option -outfmt 6 was used to get a tabular output. The closely related species in this case is the reference genome of Leptospirillum Ferriphilum. This result was then input to Artemis ACT for a visualization using an interactive session. 

Running time: Blast: 5min

### Evaluation
From the blast output we see that out genome has 99% identity with the reference genome (Identities = 1448812/1448971 (99%)). When the reference and our genome are input to ACT, as seen in the figure below, there are several big blocks of genes that appear to be moved half way across the genome. This is most likely due to the circularity of the genome, just as for the MUMmerplot. Otherwise, the genes seem to be lined up very well with the reference genome, apart from a few genes shown in blue, where the collinearity is disrupted.
![Synteny plot](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/act.png)

## 4. RNA Preprocessing
### Method
The RNA reads for transcriptomic analysis was obtained by paired-end Illumina sequencing. The trimming of adapters was carried out using Trimmomatic. The options used were -PE, for paired-end reads, -phred33 for the quality scoring, -basein for the input files and -baseout for the output file naming and location. Additionally the ILLUMINACLIP parameter was used to specify that it is Illumina adapters we want to trim away. LEADING, TRAILING, SLIDINGWINDOW, MINLEN and MAXINFO was set as follows, which is the same parameters used in the reference article:

LEADING:20

TRAILING:20

SLIDINGWINDOW:1:3

MINLEN:40

MAXINFO:40:0.5

The quality check for the RNA reads was carried out using FastQC, and this was done both before and after the trimming of the reads. FastQC checks many quality values and basic statistics. The options used were -o to specify directory of output files, --noextract to not extract the zip files (for storage saving) and -f fastq to specify fastq/illumina format input. In addition to this, MultiQC was used on the output files from FastQC to create a quick overview of all files at once. 

Running time: FastQC pre-trim: 40min, Trimmomatic: 1h10min, FastQC post-trim: 40min

### Evaluation
Trimmomatic outputs four files for each read,  paired and unpaired forward reads, as well as paired and unpaired reverse reads. As can be seen from the below summary, the untrimmed RNA reads seem to be okay looking at the basic statistics, per sequence quality, per base N quality and sequence length distribution. After trimming, per base sequence quality, and adapter content have improved, whereas the sequence length distribution has been marked yellow.

Looking into the categories that have not reached okay values:

Per tile sequence quality - The reads that are marked red are all of the unpaired ones, although we do not map these during the BWA run, so this is okay.

Per base sequence content - This can be due to some bias, or overrepresentation of some sequences

Per sequence GC content - There is a general peak at 55-60% GC content, although some sequences are deviating more or less from this, most of the red-marked reads (8 out of 11) are the unpaired reads, and therefore I will move forward with these reads anyways. The jagged peaks might be from contaminations in the samples.

Sequence length distribution - These are all yellow as the reads are not the same length, this is okay as it would be unreasonable to assume they are all equal in length.

Sequence duplication - These levels are probably doe to some PCR bias prior to the Illumina sequencing.

![MultiQC PreTrim](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Fig_multiQC_pretrim.png)
![MultiQC PostTrim](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Fig_multiQC_posttrim.png)

## 5. Differential Expression Analysis
### Method
To map the RNA reads to the assembled genome, BWA was used. It maps the sequences to the reference. Firstly, bwa index was used to index the assembled genome, then the bwa mem algorithm was applied to each of the paired RNA reads to align them to the reference. This was then piped to samtools sort, to sort the alignments and output to .bam files for storage saving. 
Before running HTSeq, the sorted bam files were indexed. They were then input to HTSeq count. This was run with the options -f bam, for the input files being in BAM format, -r pos for the input being sorted by position, -t CDS as we are searching for coding sequences, -i locus_tag to identify the counted genes, and -s no to consider reads to be overlapping with feature no matter which strand it is mapped to. The inputs to this was all the indexed, sorted BAM files as well as the gff file from the Prokka annotation. DESeq2 was then run on this count file though [this](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Code/Differential_Expression/09_run_DESeq.R) R script. This generated a report with all the features & their logFC values, as well as an MA plot and a PCA plot.

Running time: BWA: 2h30min, HTSeq: 5h

### Evaluation
MA plot from DESeq2 below. From this we see that we have a pretty even distribution of significant up- and downregulated genes.
![MA Plot](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Figure_Diff_Ex.png)

**EXTRA:** As can be seen from the PCA plot of the different cultures below, the two different cultures cluster together quite well.
![PCA plot](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Fig_diffexp_PCA.png)

The top up-/ and downregulated genes (as per [this report](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Data_and_outfiles/differential_expression_analysis.html) produced by DESeq2 and ReportingTools in R.)

**Batch culture:**

| Protein  | logFC |
| ------------- | ------------- |
| Cation efflux system protein CusA  | -5.170  |
| Cation efflux system protein CusB  | -4.190  |
| Cbb3-type cytochrome c oxidase subunit CcoN1  | -4.110  |
| Flagellum site-determining protein YlxH  | -4.020  |
| Flagellar biosynthesis protein FlhF  | -3.670  |


**Continuous cultures:**

| Protein  | logFC |
| ------------- | ------------- |
| Adenylylsulfate reductase subunit alpha  | 4.520  |
| Adenylylsulfate reductase subunit beta  | 4.320  |
| Sulfite reductase [ferredoxin]  | 3.060  |


From DESeq we also get a result on how many of the features were deemed up/downregulated, using a p-value of 0.05. This told us that there was 14% of the features with a logFC value of >0, and 14% with <0. As can be seen from the MA plot, there is a pretty even distrubution between which genes are up/downregulated between the two conditions. Looking at the report and the found proteins we can draw some biological conclusions of the two cultures.


As the cation efflux system proteins CusA and CusB are  "Part of a cation efflux system that mediates resistance to copper and silver" (Uniprot), we can conclude that the batch cultures, with high stress and high levels of minerals, expressed  more of the metal resistance proteins than the continuous batches. The continuous cultures on the other hand expressed more proteins related to sulfate reduction. 


## 6. Conclusions
To summarize the work, we have assembled the L. ferriphilum genome De Novo, and used transcriptomics to analyze the differential expression between batch and continuous cultures. The de novo assembly lines up well with the reference strain both looking at the read positions and the synteny, we can therefore conclude that this is a successful assembly. From our transcriptomic analysis we find roughly the same amount of features as the article found, and we can also see similar trends from the differential expression analysis. The biggest log fold change features from each culture was checked against known protein functions in UniProt to analyze the findings. 

In the bioleaching batch culture, under a lot of stress and high levels of metals (calcopyrite CuFeS2), expressed a higher amount of the CusA and CusB proteins that play roles in the metal resistance against copper and silver. Just as the article concluded, the CusABCF system " is thought to reflect
selective pressure by the presence of heavy metals"(Christel et al. 2017) which is exactly what has been achieved in the batch cultures. Additionally, the batch cultures showed higher expression of flagellar proteins, which is in line with the article's results.

The continuous culture on the other hand expressed more of the proteins catalyzing sulfide oxidation in ferrous iron, which was the substrate for these continuous cultures.
