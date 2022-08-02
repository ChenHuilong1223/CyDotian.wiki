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
   $ cd ~/CyDotian/CyDotian-main/
   
   $ mkdir test_DNA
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
mode=0,1 | #0 for direct repeat, 1 for inverted repeat, #2 for reverse complement - only valid for DNA, suitable for inferring reverse complement of RNA.
identityThr=0.85 | #Identity threshold, indicating that only results greater than or equal to this threshold are output - only valid in the case of DNA.
similarityThr=0.85 | #Similarity threshold, indicating that only results greater than or equal to this threshold are output - only valid in the case of amino acid.
repeatLen=6 | #A threshold for repeat or similar fragment length, indicating that only results greater than or equal to this threshold will be output.

<!--EndFragment-->
</body>
</html>

#### Start

##### 1. Check sequences for illegal characters

- Command

```shell
$ python3 1.0_batch_check_sequence.py -f 0 -s test_DNA
```

<html>
<body>
<!--StartFragment--><!DOCTYPE html>

Parameters | Descriptions
-- | --
-f | Input sequence type, 0 for DNA, 1 for amino acid
-s | Input the path to the sequence folder
-h | Show this help message

<!--EndFragment-->
</body>
</html>

###### If you see the following message in the terminal, the sequence can be analysed by CyDotian.

​	Congratulations, your file '*.fasta' can be analyzed by CyDotian!

​	Congratulations, your file '*.fasta' can be analyzed by CyDotian!

​	...

​	Congratulations, the script worked and finished successfully!

​	The program running time: *hour(s) *minute(s) *second(s).

##### 2. Batch run CyDotian

- Command

```shell
$ python3 1.1_batch_run_CyDotian.py -c CyDotian.config -s test_DNA -o test_DNA_result
```

<html>
<body>
<!--StartFragment--><!DOCTYPE html>

Parameters | Descriptions
-- | --
-c | Input the path to the "CyDotian.config" file
-s | Input the path to the sequence folder
-o | Output folder path
-h | Show this help message

<!--EndFragment-->
</body>
</html>

###### If you see an output message like this, it means that your sequence has been successfully analysed. Each fasta format file corresponds to one paragraph of the following output message.

​	...	

​	For 'positions',
​	This fasta file with * sequences has a total of * failures and * successes this time!
​	If a successful ID appears in 'failure_sequences.txt', the number result after deleting the 	position file corresponding to this ID is: 
​	 This fasta file with * sequences has a total of * failures and * successes this time!
​	For 'positions_original',
​	This fasta file with * sequences has a total of * failures and * successes this time!
​	If a successful ID appears in 'failure_sequences.txt', the number result after deleting the 	position file corresponding to this ID is: 
​	 This fasta file with * sequences has a total of * failures and * successes this time!
​	For 'positions' and 'positions_original', the sum of this number of successes and failures is 	correct!
​	For 'positions' and 'positions_original', the sum of this number of successes and failures 	and and the ID is correct!

​	...

​	Congratulations, the script worked and finished successfully!
​	The program running time: *hour(s) *minute(s) *second(s).

**User Notice:** 

For a fasta format file, 

​	The files with the duplicate results removed are placed in the "positions" folder and the 		original result files are placed in the "positions_original" folder. That is, the internal repeat 		position files in the "positons_original" directory can be used to draw symmetrical dotplots, 		depth maps and calculate repetition densities.

​	the names and lengths of the failed sequences are recorded in the "failed_sequences.txt" 		file in the "positions" folder.

​	The reason for the failure of each sequence analysis is logged in the 		"failure_sequences_error_log.txt" file in the "positions" folder.

​	The parameter information and the description of the result file are logged in a "log.txt"

file  in the "positions" folder. 

​	The names of sequences containing repeats greater than the repeatLen threshold length 		are recorded in the "sequence_names_*.txt" file  in the "positions" folder.

​	The names and lengths of all sequences in the fasta format file are recorded in the "all_sequences_length.txt" file in the "positions_original" folder.

​	The position result files are available in two types, direct and inverted repeat.

​	If the sequence is DNA, the result file can include the reverse complement results.

​	The file "name_positions_direct.txt" is the result of the direct repeat of the name sequence.

​	The file "name_positions_inverted.txt" is the result of the inverted repeat of name sequence.

​	The file "name_positions_reverse_complement.txt" is the result of the reverse complement of the name sequence.

* Description of position results

Start1: the starting position of the vertical sequence in the dotplot.

End1: the end position of the vertical sequence in the dotplot.

Start2: the starting position of the horizontal sequence in the dotplot.

End2: the end position of the horizontal sequence in the dotplot.

Length: the length of the repeat fragment.

Identity: identity.

Mismatch: number of mismatches.

Similarity: similarity, which appears only when the input sequence is an amino acid.

Score: comparison score.
