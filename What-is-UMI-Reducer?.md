Those are the steps performed by UMI-Reducer


# Categorize reads into genomic categories 

We annotate each read to genomic region (eg coding sequence, 5'UTR, 3'UTR, intron, intergenic, etc) and outputs this information on two levels: the number of reads annotated to each region across the entire sample, and the number of reads annotated to each region for each gene. (Note that a single representative metatranscript is used for each gene, consisting of all annotated exons.) Finally, this tool also outputs annotation for each individual read in the sample (it does not report mapping coordinates for each read, but this information is present in the .bam file).