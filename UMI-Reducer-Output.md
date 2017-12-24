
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

# mRNA abundances

Per  gene number of reads of each category is available in `perGeneSummary` directory. Genes are split by chromoseomes

```
toyExample_PCRduplicates_removed.sort.1.perGeneSummary
toyExample_PCRduplicates_removed.sort.10.perGeneSummary
toyExample_PCRduplicates_removed.sort.11.perGeneSummary
toyExample_PCRduplicates_removed.sort.12.perGeneSummary
toyExample_PCRduplicates_removed.sort.13.perGeneSummary
toyExample_PCRduplicates_removed.sort.14.perGeneSummary
toyExample_PCRduplicates_removed.sort.15.perGeneSummary
toyExample_PCRduplicates_removed.sort.16.perGeneSummary
toyExample_PCRduplicates_removed.sort.17.perGeneSummary
toyExample_PCRduplicates_removed.sort.18.perGeneSummary
toyExample_PCRduplicates_removed.sort.19.perGeneSummary
toyExample_PCRduplicates_removed.sort.2.perGeneSummary
toyExample_PCRduplicates_removed.sort.3.perGeneSummary
toyExample_PCRduplicates_removed.sort.4.perGeneSummary
toyExample_PCRduplicates_removed.sort.5.perGeneSummary
toyExample_PCRduplicates_removed.sort.6.perGeneSummary
toyExample_PCRduplicates_removed.sort.7.perGeneSummary
toyExample_PCRduplicates_removed.sort.8.perGeneSummary
toyExample_PCRduplicates_removed.sort.9.perGeneSummary
toyExample_PCRduplicates_removed.sort.MT.perGeneSummary
toyExample_PCRduplicates_removed.sort.X.perGeneSummary
toyExample_PCRduplicates_removed.sort.Y.perGeneSummary
```



```
toyExample_PCRduplicates_removed.sort.10.genomicFeature
toyExample_PCRduplicates_removed.sort.10.genomicFeature2
toyExample_PCRduplicates_removed.sort.11.genomicFeature
toyExample_PCRduplicates_removed.sort.11.genomicFeature2
toyExample_PCRduplicates_removed.sort.12.genomicFeature
toyExample_PCRduplicates_removed.sort.12.genomicFeature2
toyExample_PCRduplicates_removed.sort.13.genomicFeature
toyExample_PCRduplicates_removed.sort.13.genomicFeature2
toyExample_PCRduplicates_removed.sort.14.genomicFeature
toyExample_PCRduplicates_removed.sort.14.genomicFeature2
toyExample_PCRduplicates_removed.sort.15.genomicFeature
toyExample_PCRduplicates_removed.sort.15.genomicFeature2
toyExample_PCRduplicates_removed.sort.16.genomicFeature
toyExample_PCRduplicates_removed.sort.16.genomicFeature2
toyExample_PCRduplicates_removed.sort.17.genomicFeature
toyExample_PCRduplicates_removed.sort.17.genomicFeature2
toyExample_PCRduplicates_removed.sort.18.genomicFeature
toyExample_PCRduplicates_removed.sort.18.genomicFeature2
toyExample_PCRduplicates_removed.sort.19.genomicFeature
toyExample_PCRduplicates_removed.sort.19.genomicFeature2
toyExample_PCRduplicates_removed.sort.1.genomicFeature
toyExample_PCRduplicates_removed.sort.1.genomicFeature2
toyExample_PCRduplicates_removed.sort.2.genomicFeature
toyExample_PCRduplicates_removed.sort.2.genomicFeature2
toyExample_PCRduplicates_removed.sort.3.genomicFeature
toyExample_PCRduplicates_removed.sort.3.genomicFeature2
toyExample_PCRduplicates_removed.sort.4.genomicFeature
toyExample_PCRduplicates_removed.sort.4.genomicFeature2
toyExample_PCRduplicates_removed.sort.5.genomicFeature
toyExample_PCRduplicates_removed.sort.5.genomicFeature2
toyExample_PCRduplicates_removed.sort.6.genomicFeature
toyExample_PCRduplicates_removed.sort.6.genomicFeature2
toyExample_PCRduplicates_removed.sort.7.genomicFeature
toyExample_PCRduplicates_removed.sort.7.genomicFeature2
toyExample_PCRduplicates_removed.sort.8.genomicFeature
toyExample_PCRduplicates_removed.sort.8.genomicFeature2
toyExample_PCRduplicates_removed.sort.9.genomicFeature
toyExample_PCRduplicates_removed.sort.9.genomicFeature2
toyExample_PCRduplicates_removed.sort.MT.genomicFeature
toyExample_PCRduplicates_removed.sort.MT.genomicFeature2
toyExample_PCRduplicates_removed.sort.X.genomicFeature
toyExample_PCRduplicates_removed.sort.X.genomicFeature2
toyExample_PCRduplicates_removed.sort.Y.genomicFeature
toyExample_PCRduplicates_removed.sort.Y.genomicFeature2
```