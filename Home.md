Welcome to the CyDotian wiki!

CyDotian was developed to identify repetitive sequences within sequences based on a dynamic programming algorithm.

In our past studies, we performed an identification and preliminary analysis of internal repeats of C4 genes, disease resistance genes (NBS-LRR) and PME genes, among others.

In the study of C4 gene [1], Dotter software [2] was used to draw the sequence alignment dotplot of C4 gene, including self-alignment and alignment of two different genes. A long internal repeat fragment was found.

![image](https://user-images.githubusercontent.com/77657266/172122950-88bf2c04-933d-4e5b-819f-43b3953dcca6.png)

As a result, the mechanism of transposition, fusion, and evolution of some C4 genes was deciphered.

![image](https://user-images.githubusercontent.com/77657266/172126040-815d48b8-6622-401d-a837-2d6a5aad9943.png)

In the study of resistance genes [3], LRR domain was found to have a lot of short repeat fragments, suggesting that LRR domain has more mutations and faster evolution speed, which also reflects the evidence of DNA conversion.

![image](https://user-images.githubusercontent.com/77657266/172135461-6de3c717-77e0-4343-888c-58886b0e8c83.png)

In the study of PME genes [4], Type-1 PME genes of foxtail millet were found that the coding sequence of the pro-region has more internal repeats than the coding sequence of the PME domain, and that this internal feature of the gene may be one of the reasons for the faster evolution of the pro-region than the PME domain.

![image](https://user-images.githubusercontent.com/77657266/182612395-dbde6cd8-6c87-40b3-bc0f-6721c96ec59b.png)

However, tools such as Dotter and Dotlet [5] are visualisation tools for sequence alignment based on the traditional principle of sliding window de-noising, which gives an overall picture of the internal alignment of a sequence, but does not allow the exact location and number of internal repeats to be determined, so it is not possible to evaluate the internal repeats of a sequence statistically. Currently, the repeat-match tool in the MUMmer software [6] can meet this need. Unfortunately, the repeat-match tool is based on a suffix tree data structure by simply finding identical substrings. As a result, the internal repeat fragments identified are exact matches, with no mismatches in between. Clearly, this is not consistent with the variable nature of biological sequences in nature. In theory, the software should allow for character mismatches (base mutations) between repetitive sequences so that the repetitive fragments reflect the true repetition within the sequence. Therefore, based on this background of lack of algorithms and tools, we have developed this research project to focus on implementing an algorithm and tool that can identify the location and number of all repetitive sequences within biological sequences that may have base mutations.

References

_[1] Wang X, Gowik U, Tang H, et al. Comparative genomic analysis of C4 photosynthetic pathway evolution in grasses[J]. Genome Biology, 2009. [https://doi.org/10.1186/gb-2009-10-6-r68](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2009-10-6-r68)_

_[2] Sonnhammer E L, Durbin R. A dot-matrix program with dynamic threshold control suited for genomic DNA and protein sequence analysis[J]. Gene, 1995. [https://doi.org/10.1016/0378-1119(95)00714-8](https://www.sciencedirect.com/science/article/abs/pii/0378111995007148)_

_[3] Ratnaparkhe M B, Wang X, Li J, et al. Comparative analysis of peanut NBS‐LRR gene clusters suggests evolutionary innovation among duplicated domains and erosion of gene microsynteny[J]. New Phytologist, 2011. [https://doi.org/10.1111/j.1469-8137.2011.03800.x](https://nph.onlinelibrary.wiley.com/doi/full/10.1111/j.1469-8137.2011.03800.x)_

_[4] Ge W, Chen H, Zhang Y, et al. Integrative genomics analysis of the ever-shrinking pectin methylesterase (PME) gene family in foxtail millet (Setaria italica)[J]. Functional Plant Biology, 2022. [https://doi.org/10.1071/FP21319](https://www.publish.csiro.au/fp/FP21319)_

_[5] Junier T, Pagni M. Dotlet: diagonal plots in a web browser[J]. Bioinformatics, 2000. [https://doi.org/10.1093/bioinformatics/16.2.178](https://academic.oup.com/bioinformatics/article/16/2/178/232113?login=false)_

_[6] Kurtz, S., Phillippy, A., Delcher, A.L. et al. Versatile and open software for comparing large genomes[J]. Genome Biology, 2004. [https://doi.org/10.1186/gb-2004-5-2-r12](https://genomebiology.biomedcentral.com/articles/10.1186/gb-2004-5-2-r12)_
