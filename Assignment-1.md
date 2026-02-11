## Dataset Selection
Since I want to follow the guideline for a human dataset, I want to restrict the samples by organism type which is in the GSM table. This means that GSE and GSM need to be joined. Then I also want to filter for those related to Neuroscience studies, which I did through specifying '%Brain%' in the GSE title. Through looking at GSE title, I curated a list of GSE identifiers that I am interested in pursuing. After filtering for GSE identifiers that have been submitted within the last 10 years as well as containing at least 3 control and 3 intervention samples, I selected GSE110716.

## Data set selection, clean and scoring
Publication: https://pmc.ncbi.nlm.nih.gov/articles/PMC9393922/
GSE: GSE199242
A1 Rmd:https://github.com/bcb420-2026/Hugo_Hudson/blob/main/A1_HudsonHugo.Rmd Html: https://github.com/bcb420-2026/Hugo_Hudson/blob/main/A1_HudsonHugo.html

#### Dataset Change
Whilst I was processing my original dataset I had selected, I ran into an issue with the gene mapping. Specifically, the genes were not in ensembl and were in an incomplete HGNC symbol set, where only genes beginning with the letter A or a numerical value were included. This severely reduced the extent of my downstream analysis, so I changed dataset to get a full set of genes. This ultimately streamlined my processing as the previous dataset was divided into individual files for each samples, whereas the new GSE included all samples within a single csv.

#### Plotting
In the final stages of my analysis I was having difficulty in formatting the plots correctly with proper captioning and labels using a combination of ggplot2 and ComplexHeatmap. I found the package Patchwork to be helpful as it allows for annotation of individuals panels in a figure as well as side-by-side structuring of figures for comparison. Another useful trick was learning about how the chunks are compiled when knitted which allows for caption insertions per chunk which were used for my ComplexHeatmap plots.

