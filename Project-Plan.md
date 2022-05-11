Welcome to the GenomeAnalysis_Alma wiki!

### Aim & Project Goals
This project is based on the study Multi-omics Reveals the Lifestyle of the Acidophilic, Mineral Oxidizing Model Species Leptospirillum ferriphilum. The aim is to assemble and annotate the complete genome of Leptospirillum ferriphilum as well as compare the protein expression levels of continuous vs. batch cultures.

### General workflow outline

Genome assembly of PacBio reads:  
* I will use the software Canu for the DNA assembly.
* Inputs are the unprocessed PacBio DNA long-reads, the software preprocesses them, assembles the genome and outputs an assembled DNA genome.
* Here, the long reads are preprocessed, and the genome is then assembled de novo based on the contigs available. 

Assembly quality assessment: 
* For this step I will use Quast or MUMmerplot.
* Input is the assembled DNA genome, and it outputs measures of quality to check that the assembly is okay to use for further analysis.

Structural and functional annotation:
* The Prokka software will be used.
* The annotation inputs the assembled and quality checked assembled DNA genome, and outputs an annotated genome.
* Here, the different parts of the genome gets labeled to connect the biological function to the structure of the genome.

Synteny comparison with a closely related genome:
* Inputs the assembled and annotated DNA genome from multiple species for comparison, and outputs some measures of how the gene segments have moved/how similar the species are by looking at the synteny of the recently assembled genome compared to a closely related species.
* The BLAST software will be used

Reads preprocessing on RNA: trimming + quality check (before and after):
* The software FastQC will be used for for quality checks, and Trimmomatic for trimming
* Inputs raw Illumina RNA reads and outputs trimmed, quality checked RNA reads
* Here, the RNA illumina reads are trimmed to remove the adapters, as well as a quality check to confirm the quality is better after trimming, and that the data is ready to be used in the next step.

Mapping and counting RNA-seq reads, and analyzing differential expression 
* Inputs the assembled & annotated DNA genome as well as the trimmed RNA reads, and outputs measures of differential expression
* Software BWA will be used for mapping, Htseq will be used for counting RNA reads, and the Deseq2 will be used for differential expression analysis

See the following figure for a visualized schema of the workflow order:
![Fig_ProjPlan_schema](https://user-images.githubusercontent.com/95489040/160569865-c06284bd-5fe8-49b4-a26c-f7464f5fd713.png)




### Data management
All data will be stored in this GitHub repository, both figures, data files and code used, with the exception of the original raw data files and really big output files that are stored on Uppmax. This is to ensure that everything is easy to find and to use the version control feature to not lose older versions due to bad file naming. The data, code and other files such as figures and instructions will be kept in separate folders. All of the file names needs to be easily readable, with a descriptive title, no blank spaces etc. Therefore each code file will be named with a number representing which step it is in the analysis process as well as run_[name of step].

### Time management
The most important step in this process is to assemble the DNA genome, as the estimated time for this step will be 11.5 hours. It will be crucial to complete this step early on. 
As for the RNA reads, these are already trimmed, so running a couple to see the process won't be too time consuming, and could be done while the DNA is processing.
The second possible time bottleneck will be the alignment of RNA reads on the DNA genome as well as differential expression. It is therefore important to start these as soon as the DNA and RNA are individually processed. 
Apart from these, the deadlines set in the student manual will be followed.

