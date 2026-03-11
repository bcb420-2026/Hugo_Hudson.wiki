## GMT Selection
Initially, I selected the most recent gene-set annotations provided by the Bader Lab in March 2026. After having used the annotations with the GSEA tool I noticed there were duplicate gene-sets that prevented the GSEA 4.4.0 application from running the over-representation analysis. Ultimately, this is why I reverted to the earlier version of the gene-set annotations. Additionally, I began with a stringent filter for gene-set sizes requiring them to be between 100 and 10 genes per set. The enrichment with this subset yielded more dissimilar results to the downregulated processes from the paper, as interferon gamma signaling is a gene set of approximately 130 genes and is the main enriched process in the paper. Based on this, I chose to allow broader process gene-sets and switched to a threshold of between 15 and 150 genes per set.


## GSEA

Prior to using the application I attempted to programmatically run GSEA, but ran into issues with docker incompatibilities. Specifically, requiring different binaries than that of my system, and so I pivoted to the GSEA 4.4.0 application to ensure compilation of my docker.