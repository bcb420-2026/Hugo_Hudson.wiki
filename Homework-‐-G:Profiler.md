1. What is the top term returned in each data source? \
\
The top term for each of the three data sources differed slightly. For GO biological process the lowest adjusted p-value term (top term) is immune system process and for Reactome it is immune system which is consistent. Although when looking at WikiPathways the top term is allograft rejection.

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term) \
\
For GO:BP the immune system process term has 2871 genes in this geneset, where 429 genes were queried for the process, resulting in 292 genes being present in the query and term. For Reactome there were fewer query genes at 338 out of the term's 2085 which led to an overlap of term and query of 220. The top term allograft rejection in WikiPathways is more granular with 88 genes and our query of 302 leading to a small overlap of 32 genes.
3. How many genes from our query are found in the above genesets?
Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results? \
\
The genesets overlap for GO:BP, Reactome, and WikiPathways are 292, 220 and 32. If we restrict the geneset size of a term to between 5 and 200 it will definitely change the results. Since we have the GO:BP and Reactome returning query term overlap exceeding 200 the terms will have to change to meet this criteria. Now GO:BP has top term antigen processing and presentation, whereas Reactome has Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell. As expected WikiPathways was the only top term to remain consistent after this constraint.
4. Which of the 4 ovarian cancer expression subtypes do you think this list represents? \
\
Most likely the immunoreactive expression subtype due to the presence of top terms denoting immune system processes. With the geneset restriction the term Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell appears which is highly suggestive of this subtype as there is a biological emphasis on the immune cells having upregulated interactions with other cell types. In this case it could be the cells from the ovarian cancer tumor.

Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?