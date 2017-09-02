We provide toy example here 

```
/UMI-Reducer2/UMI-Reducer/example
```


You can use it to test the UMI-Reducer


# Extract reads

```
python extractTag.py example/SJV085_raw.fastq.gz example/splitted_FASTQ/
```

You expect to see those files in the `splitted_FASTQ` directory

```
nReadsStat             SJV085_raw_CAGC.fastq  SJV085_raw_GATC.fastq  SJV085_raw_TAGT.fastq
SJV085_raw_AAGC.fastq  SJV085_raw_CATT.fastq  SJV085_raw_GCAA.fastq  SJV085_raw_TATC.fastq
SJV085_raw_AATC.fastq  SJV085_raw_CGAT.fastq  SJV085_raw_GCTA.fastq  SJV085_raw_TCCC.fastq
SJV085_raw_ACGC.fastq  SJV085_raw_CGTT.fastq  SJV085_raw_GCTT.fastq  SJV085_raw_TCGC.fastq
SJV085_raw_AGCA.fastq  SJV085_raw_CTAG.fastq  SJV085_raw_GGTA.fastq  SJV085_raw_TCGT.fastq
SJV085_raw_AGCT.fastq  SJV085_raw_CTAT.fastq  SJV085_raw_GTAA.fastq  SJV085_raw_TTAC.fastq
SJV085_raw_ATAG.fastq  SJV085_raw_CTTA.fastq  SJV085_raw_GTAG.fastq  SJV085_raw_TTGG.fastq
SJV085_raw_ATCA.fastq  SJV085_raw_GAGC.fastq  SJV085_raw_TACT.fastq  SJV085_raw_TTTA.fastq
SJV085_raw_ATCG.fastq  SJV085_raw_GATA.fastq  SJV085_raw_TAGC.fastq
```

The statistics per barcode is generated 

```
barcode,Total,Good,Bad
GTAC,1,0,1
GTAA,1,1,0
CGAA,1,0,1
GTAG,1,1,0
AAAA,1,0,1
CGAT,340,308,32
AAAC,1,0,1
AGTT,1,0,1
TTAC,1,1,0
TTAA,1,0,1
GAAC,1,0,1
GCTC,1,0,1
GCTA,285,265,20
```

One can specify min and max length of the tag

```
python extractTag.py example/SJV085_raw.fastq.gz example/splitted_FASTQ/ -min 10
```


# Collapse PCR dublicates

```
python ../collapsePCRduplicates.py SJV085_S1_L001_R1_001_GATC.bam SJV085_S1_L001_R1_001_GATC.out.bam
```

The following files are expected to be created


```
SJV085_S1_L001_R1_001_GATC.number_of_reads_stat
SJV085_S1_L001_R1_001_GATC.out.bam
SJV085_S1_L001_R1_001_GATC.readLengthBeforePCRduplicates.png
SJV085_S1_L001_R1_001_GATC.readLengthPCRDuplicatesCollapsed.png
```


SJV085_S1_L001_R1_001_GATC.number_of_reads_stat contains statistics about the number of reads

```
sample,Number of mapped reads,Number of reads mapped to unique location (UNIQUE reads),Number of reads after collapsing PCR dublicated (each read is present once) 
SJV085_S1_L001_R1_001_GATC,1612275,1260207,678201
```

In case you want to save multi-mapped reads use `--m` option

```
python ../collapsePCRduplicates.py --m SJV085_S1_L001_R1_001_GATC.bam SJV085_S1_L001_R1_001_GATC.out.bam
```

# Gprofiler


## Step 1

```
python ../gprofile.py --perCategory --mouse --multi SJV085_S1_L001_R1_001_GATC.out.sort.bam test
```

```
Open bam file SJV085_S1_L001_R1_001_GATC.out.sort.bam
Mouse annotations are used ...
Create  /u/home/s/serghei/code/UMI-Reducer/example/SJV085_S1_L001_R1_001_GATC.out.sort_perCategory/
Directory to save the results   /u/home/s/serghei/code/UMI-Reducer/example/SJV085_S1_L001_R1_001_GATC.out.sort_perCategory/
Load gene annotations ...
Load /u/home/s/serghei/code/UMI-Reducer/gprofile/annotations/mouse/bedPrepared/UTR3_NCBIM37_prepared.bed
Load /u/home/s/serghei/code/UMI-Reducer/gprofile/annotations/mouse/bedPrepared/UTR5_NCBIM37_prepared.bed
Load /u/home/s/serghei/code/UMI-Reducer/gprofile/annotations/mouse/bedPrepared/CDS_NCBIM37_prepared.bed
Load /u/home/s/serghei/code/UMI-Reducer/gprofile/annotations/mouse/bedPrepared/geneCoordinates_NCBIM37.bed
Number of genes in the annotations for chr 1 = 1752
Number of genes in the annotations for chr 2 = 3459
Number of genes in the annotations for chr 3 = 1465
Number of genes in the annotations for chr 4 = 2683
Number of genes in the annotations for chr 5 = 1816
Number of genes in the annotations for chr 6 = 1810
Number of genes in the annotations for chr 7 = 2827
Number of genes in the annotations for chr 8 = 1518
Number of genes in the annotations for chr 9 = 1611
Number of genes in the annotations for chr 10 = 1372
Number of genes in the annotations for chr 11 = 2809
Number of genes in the annotations for chr 12 = 1212
Number of genes in the annotations for chr 13 = 1273
Number of genes in the annotations for chr 14 = 1531
Number of genes in the annotations for chr 15 = 1020
Number of genes in the annotations for chr 16 = 977
Number of genes in the annotations for chr 17 = 1526
Number of genes in the annotations for chr 18 = 711
Number of genes in the annotations for chr 19 = 912
Number of genes in the annotations for chr X = 2410
Number of genes in the annotations for chr Y = 21
Process chr 1
Process chr 2
Process chr 3
Process chr 4
Process chr 5
Process chr 6
Process chr 7
Process chr 8
Process chr 9
Process chr 10
Process chr 11
Process chr 12
Process chr 13
Process chr 14
Process chr 15
Process chr 16
Process chr 17
Process chr 18
Process chr 19
Process chr X
Process chr Y
Total number of multi-mapped reads 4393
```

## Step 2

```
python ../gprofilePlus.py --mouse /u/home/s/serghei/code/UMI-Reducer/example/SJV085_S1_L001_R1_001_GATC.out.sort_perCategory/

```

Summary here SJV085_S1_L001_R1_001_GATC.out.sort_summary_per_feature.csv


```
chr,nJunction,nCDS,nUTR3,nUTR5,nUTR_,nIntron
1,9099,29234,333,435,535,839
2,14517,40194,595,894,2269,816
3,7289,21077,258,473,518,569
4,8703,24095,414,482,1206,2542
5,10052,27625,655,504,977,678
6,8791,21350,324,399,788,847
7,12856,30883,411,829,718,677
8,7460,20780,278,379,913,612
9,9503,24865,362,339,600,3883
10,8364,23323,275,355,386,826
11,17180,41778,773,608,1165,923
12,7957,20449,260,784,243,634
13,4596,14799,160,290,243,688
14,5857,15746,182,260,508,450
15,6606,17268,332,266,299,698
16,5647,14948,265,196,719,397
17,6741,19088,721,288,616,619
18,5731,14741,180,250,178,438
19,4335,12054,186,271,265,338
X,6195,21973,469,382,582,458
Y,0,2,0,0,0,0
Total,167479,456272,7433,8684,13728,17932
```

- 2 files per chromosome.  genomicFeature - multi-mapped reads are present multiple times. genomicFeature2 - assigned

```
SJV085_S1_L001_R1_001_GATC.out.sort.10.genomicFeature
SJV085_S1_L001_R1_001_GATC.out.sort.10.genomicFeature2
```

## Per gene sumarry 

here : perGeneSummary


# Issues

```
[serghei@login1 example]$ grep ENSMUSG00000021782 /u/home/s/serghei/code/UMI-Reducer/example/SJV085_S1_L001_R1_001_GATC.out.sort_perCategory/SJV085_S1_L001_R1_001_GATC.out.sort.13.genomicFeature
1943766_h_0_GCGGATC_GATC,13,CDS,ENSMUSG00000021782,Dlg5,0
2702535_h_0_CTAATGG_GATC,13,CDS,ENSMUSG00000021782,Dlg5,0
[serghei@login1 example]$ grep ENSMUSG00000021782 /u/home/s/serghei/code/UMI-Reducer/example/SJV085_S1_L001_R1_001_GATC.out.sort_perCategory/SJV085_S1_L001_R1_001_GATC.out.sort.14.genomicFeature
11053285_h_0_AAATCTC_GATC,14,CDS,ENSMUSG00000021782,Dlg5,0
3052847_h_0_GCCTTCA_GATC,14,CDS,ENSMUSG00000021782,Dlg5,0
13791551_h_0_TCGCTCT_GATC,14,CDS,ENSMUSG00000021782,Dlg5,0
```

```
14,non-rRNA,ENSMUSG00000021782,Dlg5,24953175,25065142
```
It has been fixed

```
grep ENSMUSG00000021782 *
SJV085_S1_L001_R1_001_GATC.out.sort.14.genomicFeature:11053285_h_0_AAATCTC_GATC,14,CDS,14,ENSMUSG00000021782,0
SJV085_S1_L001_R1_001_GATC.out.sort.14.genomicFeature:3052847_h_0_GCCTTCA_GATC,14,CDS,14,ENSMUSG00000021782,0
SJV085_S1_L001_R1_001_GATC.out.sort.14.genomicFeature:13791551_h_0_TCGCTCT_GATC,14,CDS,14,ENSMUSG00000021782,0
```
