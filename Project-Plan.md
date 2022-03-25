Welcome to the GenomeAnalysis_Alma wiki!

Genome assembly of PacBio reads.  
Canu
Inputs PacBio reads, preprocesses them, outputs assembled genome
Assembly quality assessment.  
Quast/MUMmerplot?
Input assembled DNA genome
Structural and functional annotation. 
Prokka
Assembled DNA genome
Synteny comparison with a closely related genome  
Assembled DNA genome from multiple species
BWA
Reads preprocessing on RNA: trimming + quality check (before and after) 
FastQC for quality check, Trimmomatic for trimming
Input raw Illumina RNA reads,
Outputs trimmed RNA reads
Mapping and counting RNA-seq reads, and analyzing differential expression 
Input Assembled DNA genome, trimmed RNA reads
(BWA for mapping,) Htseq for counting, mapping, Deseq2 for differential expression
Input diff expression: output from mapping+counting
Output: Assembled genome with differential expression data
