Welcome to the GenomeAnalysis_Alma wiki!

## Assembly
### Method
The assembly of PacBio reads was done with Canu which corrects, trims (preprocesses) and assembles the reads. The version used was 2.0 to avoid having to run 4 cores. The runfile for this can be found [here.](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assembly.sh) Here is is specified that the genome length is around 2.4mb and that the reads are from PacBio.

### Evaluation
The outputs of the assembly was a .contigs.fasta file with the assembled genome. From the .report file it was seen that Canu found 2 contigs, of size 2600663 and 50869. This file was checked with MUMmer plot as per [this](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assemblyQC.sh) run file. As seen in the plot below the assembly lines up with the reference quite well. The reason it is split into two lines is due to the circularity of the prokaryotic organism, where the reference genome and the assembled genome simply starts at different points on the genome, and therefore one line ends at the same position as the next line starts.![Assembly MUMmer](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/DNAQA.png)

## Annotation
### Method
The annotation was run with Prokka. It used Prodigal to annotate the genome. 
### Evaluation
From the .txt output file we see that Prokka has annotated 2653 CDS. In the original article 2541 genes were found, so as this value is relatively close it seems reasonable and the analysis will be carried on with this annotation.

## Synteny Comparison
### Method
For the synteny comparison, Our assembled genome was compared to a reference genome of a closely related species using blast. This result was then input to Artemis ACT for a visualization. 
### Evaluation
As seen in the figure below, there are several big blocks of genes that appear to be moved half way across the genome. This is most likely due to the circularity of the genome, just as for the MUMmerplot.
![Synteny plot](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Comparison/act.png)
## Differential Expression Analysis
### Method
The differential expression analysis was run with HTSeq and DESeq2.

### Evaluation
![MA Plot](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/Images/Figure_Diff_Ex.png)