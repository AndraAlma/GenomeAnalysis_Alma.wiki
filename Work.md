Welcome to the GenomeAnalysis_Alma wiki!

## Assembly
### Method
The assembly of PacBio reads was done with Canu which corrects, trims (preprocesses) and assembles the reads. The version used was 2.0 to avoid having to run 4 cores. The runfile for this can be found [here.](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assembly.sh) Here is is specified that the genome length is around 2.4mb and that the reads are from PacBio.

### Evaluation
The outputs of the assembly was a .contigs.fasta file with the assembled genome. From the .report file it was seen that Canu found 2 contigs, of size 2600663 and 50869. This file was checked with MUMmer plot as per [this](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/run_assemblyQC.sh) run file. As seen in the plot below the assembly lines up with the reference quite well. The reason it is split into two lines is due to the circularity, and therefore one line ends at the same position on the x or y axis (genome position) as the next line starts.![Assembly MUMmer](https://github.com/AndraAlma/GenomeAnalysis_Alma/blob/main/DNA_Assembly/DNAQA.png)
