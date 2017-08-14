# Input Data Requirement:
Each sample you want to evaluate the quality using these part of code should have 7 columns with the header line:

**SNP.Name      Chr      Position        BAF     LRR     G1      G2**

1. **SNP.Name**: this is the SNP name being used as an identifier, it should be unique.
2. **Chr**: the chromosome numbers.
3. **Position**: the genomic location of the SNP.
4. **BAF**: The B Allele Frequency value, range from 0 to 1.
5. **LRR**: The Log R Ratio value, could be negative or positive.
6. **G1**:  The genotype call of Allele 1.
7. **G2**:  The genotype call of Allele 2.

The file should be a tab-delimited text file. And we need to confirm what is the label being used to represent the missing value in the sample file (Each type of array data could have different missing value symbol). Note that it could be "NaN", "?", or "-" etc. 

When we evaluate the data quality, we do not actually need the position-ordered genotype data file. But it is good to preprocess the data in a sorted way based on chromosomes and positions.

# Single Sample Assessment:
The python script to calculate several data quality scores are located at myLib.py. (You can find it here at the repository, or on our Haps machines, under my username, ~/CNVanalysis/CNV-pythonlib/myLib.py). 

# List of Samples Assessment: