Here we explain how to prepare mapped reads. 

## Split reads by barcode

Use `extractTag.py` to split the reads according to barcode

```
python extractTag.py example/toyExample_raw.fastq.gz example/splitted_FASTQ/
```

We assume the following autonomy of the read. 


You expect to see FASTQ files in the splitted_FASTQ directory. This is example of the filename of split FASTQ file
`SJV085_raw_AAGC.fastq`. The number of created FASTQ files are equal to number of barcodes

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
python extractTag.py example/toyExample_raw.fastq.gz example/splitted_FASTQ/ -min 10
```

## Map reads to the genome

Use `run.hisat2.tuned.SE.mouse.sh` to map reads to the genome

To use the script change those 2 lines:

```
toolPath="/u/home/h/harryyan/project-eeskin/utilities/hisat2-2.1.0/hisat2"
index="/u/home/s/serghei/project/umi-reducer_NCBIM37/genome"
```

* `toolPath` is the directory where HISAT2 is installed on your cluster 
* `index` is the directory with the genome index. You can download it from [here](ftp://ftp.ccb.jhu.edu/pub/infphilo/hisat2/data)

We have used the setting determined to produce the best mapping by this study [doi:10.1038/nmeth.4106](https://www.nature.com/articles/nmeth.4106). 

Map the reads using this command 

```
./run.hisat2.tuned.SE.mouse.sh example/toyExample.fastq  example/toyExample_HISAT2/
```

Mapped reads will be saved in `hisat2.tuned_toyExample.sort.bam`

Other files in `example/toyExample_HISAT2/`

```
hisat2.tuned_toyExample.sort.bam      
report_toyExample_hisat2.tuned.log
hisat2.tuned_toyExample.sort.bam.bai
```


You should see this message on the screen 

```
/u/home/s/serghei/collab/code/UMI-Reducer/example/toyExample_HISAT2/report_toyExample_hisat2.tuned.log

Time loading forward index: 00:00:14


Time loading reference: 00:00:03
Multiseed full-index search: 00:00:00
405 reads; of these:
  405 (100.00%) were unpaired; of these:
    31 (7.65%) aligned 0 times
    255 (62.96%) aligned exactly 1 time
    119 (29.38%) aligned >1 times
92.35% overall alignment rate
Time searching: 00:00:04
Overall time: 00:00:18
```