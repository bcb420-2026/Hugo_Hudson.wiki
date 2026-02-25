## AGORA
https://agora.adknowledgeportal.org/
___
1. What sort of data is it? What sort of information does it offer us? \
Agora is a database for investigating associations with Alzheimer's Disease. It contains multi-omic information that validates the risk status for the queried gene. Specifically it provides target, genetic and multi-omic risk scores detailing the association with AD. Another feature is it provides a biological domain mapping which are 19 AD relevant processes that then map to multi GO terms. 

2. When and where was it published? Was it published? \
Yes, it was published in Alzheimer's & Dementia The journal of the Alzheimer's association.

3. Is this annotation set updated regularly or is it a static source? \
It is updated regularly for the newest version of ensemble identifiers, beyond that it is updated irregularly based on when new multi-omic (genomic, proteomic or multi) evidence is experimentally acquired.

4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found) \
The data is from the cohorts within AMP-AD: \
MayoRNAseq (https://repo-prod.prod.sagebase.org/repo/v1/doi/locate?portalId=1001&id=%7B%22__type%22%3A%22STUDY%22%2C%22Study%22%3A%22syn5550404%22%7D&type=PORTAL_RESOURCE), \
 MSBB (https://repo-prod.prod.sagebase.org/repo/v1/doi/locate?portalId=1001&id=%7B%22__type%22%3A%22STUDY%22%2C%22Study%22%3A%22syn3159438%22%7D&type=PORTAL_RESOURCE) \
and ROSMAP (https://repo-prod.prod.sagebase.org/repo/v1/doi/locate?portalId=1001&id=%7B%22__type%22%3A%22STUDY%22%2C%22Study%22%3A%22syn3219045%22%7D&type=PORTAL_RESOURCE).

5. How is the data formatted and released? Does it exist in some sort of standard file format? \
The data across all three cohorts was standardized in a later publication which has gene counts matrices per sample but is not immediately open access. It requires a data-access request, but the use as a database through Agora does not require any additional application for data privacy.

6. What identifiers are associated with these annotations? \
There are three main identifiers associated with the identifiers, HGNC and Ensembl as genes can be queried using either of these conventions for identifying a gene. Then each gene has provided information about the AD process label and this maps to GO terms which indicates that Gene Ontology is also associated with the annotations.