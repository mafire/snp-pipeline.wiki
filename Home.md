Welcome to the snp-pipeline wiki!
After 28 trials of testing SAMtools/BCFtools/VCFtools filters on Nanopore direct RNA-seq data, the following filters were deemed the best based on Ti/Tv ratios and concordance with known SNPs. One data sample was used for this study, so more research is needed to verify these results:

Base quality filter = 9
Map quality filter = 0
Variant quality filter = 30
Depth filter = 0

Reasons for the choices above:
The base quality filter of 8 and 9 have the Ti/Tv value closest to the reference of 3, and 9 is chosen for the higher quality filter and more SNPs found.
These filters also have a high recall (above 75%).
Depth has little influence on the Ti/Tv, and is thus unreliable for SNP calling.
Map Quality scores limit the data significantly and vary unpredictably.
