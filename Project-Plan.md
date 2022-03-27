Welcome to the GenomeAnalysis_Alma wiki!

### General workflow outline

Genome assembly of PacBio reads:  
* I will use the software Canu for the DNA assembly.
* Inputs are the unprocessed PacBio DNA long-reads, the software preprocesses them, assembles the genome and outputs an assembled DNA genome.

Assembly quality assessment: 
* For this step I will use Quast or MUMmerplot.
* Input is the assembled DNA genome, and it outputs measures of quality to check that the assembly is okay to use for further analysis.

Structural and functional annotation:
* The Prokka software will be used.
* The annotation inputs the assembled and quality checked assembled DNA genome, and outputs an annotated genome.

Synteny comparison with a closely related genome:
* Inputs the assembled and annotated DNA genome from multiple species for comparison, and outputs some measures of how the gene segments have moved/how similar the species are by looking at the synteny.
* The BWA software will be used

Reads preprocessing on RNA: trimming + quality check (before and after):
* The software FastQC will be used for for quality checks, and Trimmomatic for trimming
* Inputs raw Illumina RNA reads and outputs trimmed, quality checked RNA reads

Mapping and counting RNA-seq reads, and analyzing differential expression 
* Inputs the assembled & annotated DNA genome as well as the trimmed RNA reads, and outputs measures of differential expression
* Software Htseq will be used for counting and mapping, and the Deseq2 will be used for differential expression analysis

For a visualized schema of this, see Images folder.

### Data management

Aim/project goals/reseach questions?
