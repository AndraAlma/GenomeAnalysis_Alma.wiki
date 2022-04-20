Welcome to the GenomeAnalysis_Alma wiki!

## Assembly
### Method
The assembly of PacBio reads was done with Canu which corrects, trims (preprocesses) and assembles the reads. The version used was 2.0 to avoid having to run 4 cores. The runfile for this can be found [here.](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assembly.sh) Here is is specified that the genome length is around 2.4mb and that the reads are from PacBio.

### Evaluation
The outputs of the assembly was a .contigs.fasta file with the assembled genome. This file was checked with MUMmer plot as per [this](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assemblyQC.sh) run file. As seen in the plot below we have found 2 contigs.![Assembly MUMmer](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/DNAQA.png)
