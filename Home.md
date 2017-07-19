Welcome to the denovoDups wiki!

This is the thesis project of Yihua Liu. 
For now, this is a record for some of the necessary steps to run through our software to infer the haplotype composition of de novo copy number duplication. We used SNP array trio data, the future plan is to extend our model to WGS data platform.

---------

# Input data requirements:
## The basic requirements for the input information include:
1). The phasing results from both parents --- haplotype info from the father and the mother; 

2). The BAF data from the offspring; 

3). The start and the end positions/markers for the detected _de novo_ duplications. 

Note: make sure that the markers list given to the CNV calling algorithm is a match to the markers list given in both phasing algorithm and the BAF data.
## Dealing with a list of _de novo_ duplications:

