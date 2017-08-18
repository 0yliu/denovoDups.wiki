# Quick Start Guide:
We create a set of functions to calculate the quality measurements for array samples and CNV calls. For now, we have only applied to array data (including both Illumina and Affy array). As an overview, we list all the quality measurements as well as the brief description for each one we can calculate in this section. And we illustrate the functions in several examples.



# Input Data Requirement:
Each sample you want to evaluate the quality using these part of code should have 7 columns with the header line:

|SNP.Name  |   Chr   |   Position  |      BAF  |   LRR   |  G1   |   G2  |
|------  |  ------  |  ------  |  ------  |  ------  |  ------  |  ------ |
|rs12255619  | 10  | 88481 | 0.0015 | -0.0789 |  A   |    A |
|rs11591988  | 10  | 116070 | 0.9999 | 0.2305 | G   |    G |
|rs4508132  |  10  | 121636 | 0.4545 | -0.0168 | - | - |

1. **SNP.Name**: this is the SNP name being used as an identifier, it should be unique.
2. **Chr**: the chromosome numbers.
3. **Position**: the genomic location of the SNP.
4. **BAF**: The B Allele Frequency value, range from 0 to 1.
5. **LRR**: The Log R Ratio value, could be negative or positive.
6. **G1**:  The genotype call of Allele 1.
7. **G2**:  The genotype call of Allele 2.

The file should be a tab-delimited text file. And we need to confirm what is the label being used to represent the missing value in the sample file (Each type of array data could have different missing value symbol). Note that it could be "NaN", "?", or "-" etc (for example in the previous example file, the missing values are marked as "-").

When we evaluate the data quality, we do not actually need the position-ordered genotype data file. But it is good to preprocess the data in a sorted way based on chromosomes and positions.

# Single Sample Assessment:
The python script to calculate several data quality scores are located at myLib.py. (You can find it here at the repository, or on our Haps machines, under my username, ~/CNVanalysis/CNV-pythonlib/myLib.py). 

1. **[hetBAF_mean, hetBAF_median, hetBAF_std] = myLib.calBAF_stat(filename, missingLabel)**:

Function **myLib.calBAF_stat** output three statistics of the BAF values of all the heterozygous markers in sample (filename). Here, the input format of **filename** should follow the input requirement as above. **missingLabel** is the label being used to represent the missing value in the input data **filename**, for example "-".

2. **[LRR_mean, LRR_median, LRR_std] = myLib.calLRR_stat(filename,missingLabel)**:

Function **myLib.calLRR_stat** output three statistics of the LRR values of all the markers in sample (filename). Here, the input format of **filename** should follow the input requirement as above. **missingLabel** is the label being used to represent the missing value in the input data **filename**, for example "-".

3. **missingCallRate = myLib.calMissingCallRate(filename, missingLabel)**:

Function **myLib.calMissingCallRate** output the sample level missing genotype call rate of sample (filename). Here, the input format of **filename** should follow the input requirement as above. **missingLabel** is the label being used to represent the missing value in the input data **filename**, for example "-".

# List of Samples Assessment:
To run a list of sample files and output a list of filenames along with their data quality scores, we can use the code: **~/CNVanalysis/CNV-pythonlib/get_STD_list.py** and **~/CNVanalysis/CNV-pythonlib/get_CR_list.py**.

## The input format:
The input files for **get_STD_list.py** and **get_CR_list.py** are:

1. **fileListName**: a list of full path filenames of all the samples we want to evaluate. 
2. **missingLabel**: 
3. **outputFilename**: The filename contains the output results.

An example of code is shown here:
```
./get_STD_list.py \
  test_fullpath.txt \
  - \
  test_STD_results.txt
```

## Genomic region evaluation:
1. **PC = myLib.getPhaseConcordanceScore(hapLOH_Dir,sampleID,markerFilename,startSNP,endSNP)**:

Function **myLib.getPhaseConcordanceScore** calculate the phase concordance score for the given genomic region. It requires the input of:
+ **hapLOH_Dir**: The directory where contains all the hapLOH output (*.informative, and *.switch_enumeration).
+ **sampleID**: The sampleID corresponding to each filename in the hapLOH output.
+ **markerFilename**: An position-ordered SNP Names ID list.
+ **startSNP**: The SNP name of the first marker in the evaluating genomic region.
+ **endSNP**: The SNP name of the last marker in the evaluating genomic region.