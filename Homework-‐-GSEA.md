1. Explain the reasons for using each of the above parameters. \
\
The maximum and minimum gene set sizes were specified to first ensure that there is a level of granularity in the identified term as the more genes incorporated the more broad or overarching the term / process label will be. As for the minimum, it is set to 15 to stop a label being retrieved by accidental false positives from the data, so it requires 15 genes to be considered valid signal in this analysis. Gene permutations were set to 2000 as recommended by Bioinformatics Canada to reinitialize the model to get accurate results from approaching the correct model as sample number increases. \

2. What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions: \
\
For Mesenchymal: \
The top gene set returned is EXTRACELLULAR STRUCTURE ORGANIZATION%GOBP%GO:0043062 and this can be identified by looking for the positive score phenotype enrichment scores. 
a. What is its pvalue, ES, NES and FDR associated with it. \
Its ES is 0.84, NES 2.50, FDR 0.0 and p-value 0.0.
b. How many genes in its leading edge? \
There are 76 genes that are core enriched, so there are 76 genes present in its leading edge.
c. What is the top gene associated with this geneset. \
The top gene is COL5A1 with a rank metric score of 31.178.
\
For Immunoreactive: \
The top gene set is MITOCHONDRIAL TRANSLATION%GOBP%GO:0032543.
a. What is its pvalue, ES, NES and FDR associated with it. \
It has a p-value of 0.0, an enrichment (ES) score of -0.73 and NES of -2.58 as well as an FDR of 0.0.
b. How many genes in its leading edge? \
There are 66 genes in the leading edge.
c. What is the top gene associated with this geneset. \
The top gene for this set is MRPL14 which is the highest enrichment score and lowest rank metric score out of all genes in the set with 0.0036 (ES) and -10.273 (RMS). 

