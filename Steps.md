# 1. Split 

Use extractTag.py to split the reads according to barcode 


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

One can specify min and max length of the tag (the read sequence itself, without UMI, barcodes or any other supplementary parts)

```
python extractTag.py example/SJV085_raw.fastq.gz example/splitted_FASTQ/ -min 10
```


# Map reads


```
./run.hisat2.tuned.SE.mouse.sh example/splitted_FASTQ/SJV085_raw_TAGC.fastq example/SJV085_raw_TAGC
```


# Collapse PCR duplicates



```
python ../../collapsePCRduplicates.py --m hisat2.tuned_SJV085_raw_TAGC.sort.bam hisat2.tuned_SJV085_raw_TAGC.out.bam
```
The following files are expected to be created



```
hisat2.number_of_reads_stat
hisat2.readLengthBeforePCRduplicates.png
hisat2.readLengthPCRDuplicatesCollapsed.png
hisat2.tuned_SJV085_raw_TAGC.out.bam
```

hisat2.number_of_reads_stat contains statistics about the number of reads

```
sample,Number of mapped reads,Number of reads mapped to unique location (UNIQUE reads),Number of reads after collapsing PCR dublicated (each read is present once) 
hisat2,374,255,374
```

# Gprofiler

```
python ../../gprofiler.py --perCategory --mouse --multi /u/home/s/serghei/collab/code/UMI-Reducer/example/SJV085_raw_TAGC/hisat2.tuned_SJV085_raw_TAGC.out.sort.bam test
```

