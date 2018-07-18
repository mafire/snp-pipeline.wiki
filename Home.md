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


For reference, it is important to know the difference between BQ (SAMtools), MQ (SAMtools), QUAL (VCFtools), and DP (VCFtools). BQ stands for base-quality and is a Phred score showing how confident the sequencer is with that base. MQ stands for map-quality and is a Phred score showing the quality of the alignment of the reads to the reference. QUAL shows the variant quality, or the confidence a SNP exists at that location. Finally, DP stands for depth and shows how many reads with that SNP exist. A Phred score is a log based probability score where a score of 10 is 90% confidence, 20 is 99% confidence, and 30 is 99.9% confidence. 