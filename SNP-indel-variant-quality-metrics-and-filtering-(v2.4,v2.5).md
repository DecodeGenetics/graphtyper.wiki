The output VCF files include a simple filter, specified in the FILTER field. For a more strict filtering threshold, it is possible to additionally filter based on the INFO/LOGF field, a pre-trained logistic regression classifier based on the GIAB truth sets. The scores of the classifier are between 0 and 1, higher value indicates higher variant quality. We suggest a threshold of 0.5 for applications such as a burden test, but the threshold might be adjusted for different applications. The output also includes several other metrics which can be used for further filtering or to develop new classifiers, these include:
* ABHet - Heterozygous allele balance.
* ABHom - Homozygous allele balance.
* CR - Clipped reads in graph alignment.
* QD - Variant quality by depth.
* SB - read strand bias.
* SBAlt - read strand bias of reads supporting one of the alternative alleles.
* MQ - root-mean square mapping quality.

These metrics and other metrics are defined in the VCF header.