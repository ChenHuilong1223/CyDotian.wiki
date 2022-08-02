#### Preparation

​	File format: fasta format

```
>name1

sequence1 # Sequences can be displayed on multiple lines or on one line.

>name2

sequence2

...
```

​	If you want to analyse nucleic acid sequences, create a folder for nucleic acid sequences in the directory where the program is now located. If you want to analyse amino acid sequences, create a folder for amino acid sequences in the directory where the program is located.

​	We recommend that you include the word nucleic acid or amino acid in the name of the folder to make it easier to distinguish between sequence types. This is because the CyDotian toolkit does not allow batch analysis with both nucleic acid and amino acid sequences.

​	In the CyDotian toolkit, all file or folder paths can be either absolute or relative, but cannot have the character "/" at the end of the path. For the output folder path, there is no need to create it in advance, CyDotian will create it automatically if the destination folder path does not exist.

Here we use the analysis of DNA sequences as an example:

1. ##### Create a folder in the "CyDotian-main" directory

   ```shell
   cd ~/CyDotian/CyDotian-main/
   
   mkdir test_DNA
   ```

2. ##### Place the DNA sequences to be analysed (in fasta format) into the created folder

​		**User Notice:** 

​			The "test_DNA" folder can contain multiple fasta files, and a fasta file can contain multiple 		sequences.

3. ##### Set the parameters as required via the "CyDotian.config" file

**User Notice:** 

​	When the sequence is a DNA, the valid parameters are DNA_Matrix, mode, identityThr, and repeatLen.

​	When the sequence is an amino acid, the valid parameters are aminoAcidMatrix, mode, similarityThr, and repeatLen.

<html>
<body>
<!--StartFragment--><!DOCTYPE html>

Parameters | Descriptions
-- | --
fileType=0 | #0 for DNA, 1 for amino acid.
DNA_Matrix=0 | #0 for BLAST matrix, 1 for Transition-transversion matrix - only valid for DNA.
aminoAcidMatrix=1 | #0 for BLOSUM45, 1 for BLOSUM62, 2 for BLOSUM80, 3 for BLOSUM90, 4 for PAM30, 5 for PAM70, 6 for PAM250 - only valid for amino acid.
mode=0,1 | #0 for direct repeat, 1 for inverted repeat, 
 | #2 for reverse complement - only valid for DNA, suitable for inferring reverse complement of RNA.
identityThr=0.85 | #Identity threshold, indicating that only results greater than or equal to this threshold are output - only valid in the case of DNA.
similarityThr=0.85 | #Similarity threshold, indicating that only results greater than or equal to this threshold are output - only valid in the case of amino acid.
repeatLen=6 | #A threshold for repeat or similar fragment length, indicating that only results greater than or equal to this threshold will be output.

<!--EndFragment-->
</body>
</html>
