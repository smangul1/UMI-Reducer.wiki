Those are the steps implemented in UMI-Reducer

# Optional steps

We provide scripts to help the user to split reads into individual FASTQ files based on the barcode and map reads to the genome. More details are available here


# Step1. Collapse PCR duplicates

Every sequencing library contains duplicate reads. While many duplicates arise during PCR, some of these duplicates derive from multiple identical fragments of mRNA present in the original lysate (termed "biological duplicates"). Because PCR duplication is biased, the best estimate of mRNA abundance in the original lysate is obtained by collapsing PCR duplicates while keeping biological duplicates. In order differentiate PCR duplicates from biological duplicates, primers contain 7mer degenerate sequences called Unique Molecular Identifiers (UMIs), such that each primer is in fact 16,384 uniquely identifiable primers. (Note that the UMI is not the same as the barcode, which is a fixed 4 letter sequence adjacent to the UMI that identifies the parent primer.) Thus, any two mRNA fragments present in the original lysate are highly likely to be associated with unique UMIs.

# Step2. Categorize reads into genomic categories 

We annotate each read to genomic region (eg coding sequence, 5'UTR, 3'UTR, intron, intergenic, etc) and outputs this information on two levels: the number of reads annotated to each region across the entire sample, and the number of reads annotated to each region for each gene. (Note that a single representative metatranscript is used for each gene, consisting of all annotated exons.) Finally, this tool also outputs annotation for each individual read in the sample (it does not report mapping coordinates for each read, but this information is present in the .bam file).

# Step3. Estimate gene abundances based on uniquely mapped reads

# Step4. Probabilistic assignment of multi-mapped reads based on gene abundances

