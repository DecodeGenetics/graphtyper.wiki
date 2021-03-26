## Overview
The graphtyper output VCFs comply with the variant-call format (VCF) specifications (v4.2). The output VCF files include a simple filter, specified in the FILTER field of the VCF. For a more strict filtering threshold, it is possible to additionally filter based on the INFO/LOGF field, a pre-trained logistic regression classifier based on the GIAB truth sets. The scores of the classifier are between 0 and 1, higher value indicates higher variant quality. We suggest a threshold of 0.5 for applications such as a burden test, but the threshold might be adjusted for different applications.

### INFO fields

The output includes several other metrics which may be used for further filtering or to develop new classifiers, these include:
* **ABHet**: Heterozygous allele balance. Calculated as read count of c2/(c1+c2) where the called genotype is c1/c2 and c1 != c2. The value is -1 if there are no heterozygous calls.
* **ABHom**: Homozygous allele balance. Calculated as read count of c1/(c1+O) where c1 is the called allele and O is the total depth supporting all other alleles. The value is -1 if there are no homozygous calls.
* **CR**: Total number of clipped reads in graph alignment.
* **QD**: Variant quality by depth.
* **SB**: read strand bias. Calculated as SB=F/(F+R) where F and R and forward and reverse oriented reads, respectively.
* **SBAlt**: read strand bias of reads supporting one of the alternative alleles. Calculated the same as SB (but using only alternative supporting reads). 
* **MQ**: root-mean square mapping quality of reads supporting at least one allele.

Then there are several other metrics are defined in the VCF header.

### FORMAT fields

* **GT**: Genotype call as specified in the VCF specifications. All graphtyper genotypes are unphased. If a site has a zero depth, the output genotype will be "./.". Otherwise, the called genotype is the genotype with the PL value "0" (see PL). In case there are more than one genotype with PL==0, the first genotyping the list of PL values is given as the genotype call. These ambigous calls can be filtered on the GQ field. 
* **AD**: Allele depth. AD is a list of value of length equal to the number of alleles (REF+ALTs). Number of reads given in the AD field specify how many reads graphtyper considers to uniquely support the allele. 
* **MD**: Multiple allele depth. A single number indicating how many reads supported more than one allele. These reads do not affect AD counts but will affect the called genotype.
* **DP**: Depth. Total number of reads that support at least one allele. DP=sum(AD)+MD. Different from some other variant callers, all reads overlapping the site affect the genotype likelihoods, however, they have different weights in the model depending on their quality metrics.
* **GQ**: Conditional genotype quality as specified in the VCF specifications. −10log10 p(genotype call is wrong, conditioned on the site’s being variant). This is the approximated in graphtyper to be the second lowest PL value. If more than one PL value is zero, then GQ=0.
* **PL**: Phred scaled normalized genotype likelihoods rounded to the closest integer. If A is the allele in REF and B,C,... are the alleles as ordered in ALT, the ordering of genotypes for the likelihoods is given by: F(j/k) = (k*(k+1)/2)+j.
