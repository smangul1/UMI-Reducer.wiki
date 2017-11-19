
# Read length distribution 

Histograms (saved as png files) showing length distribution of the mapped reads before and after collapsing duplicates. For ribosome profiling, read length is expected to be about 30-40nt. 

Read length distribution before collapsing PCR duplicates

![Read length distribution before collapsing PCR duplicates ](https://github.com/smangul1/UMI-Reducer/blob/master/figures/toyExample_PCRduplicates_removed.readLengthBeforePCRduplicates.png)

Read length distribution after collapsing PCR duplicates

![](https://github.com/smangul1/UMI-Reducer/blob/master/figures/toyExample_PCRduplicates_removed.readLengthPCRDuplicatesCollapsed.png)

Note: In general case, those 2 figures should be different

# The number of reads surviving each filtering point of UMI-Reducer

The file with the extension .number_of_reads_stat is a text file that tallies the number of reads surviving each filtering point of UMI-Reducer. 

```
sample,Number of mapped reads,Number of reads mapped to unique location (UNIQUE reads),Number of reads after collapsing PCR dublicated (each read is present once) 
example/toyExample_PCRduplicates_removed.bam,374,255,374
```

# Reads with removed PCR duplicates 
Reads with removed PCR duplicates as saved in BAM `toyExample_PCRduplicates_removed.sort.bam`. The file with the extension .bam (and it's companion .bam.bai) are the result files that can be exported to the IGV browser for viewing mapped reads on the genome (use mm9 version of the mouse genome and download both the .bam and the .bam.bai files).