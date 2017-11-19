Here we explain how to prepare mapped reads. 

## Split reads by barcode

Use `extractTag.py` to split the reads according to barcode

```
python extractTag.py example/SJV085_raw.fastq.gz example/splitted_FASTQ/
```

You expect to see FASTQ files in the splitted_FASTQ directory. This is example of the filename of split FASTQ file
`SJV085_raw_AAGC.fastq`. The number of created FASTQ files are equal to number of barcodes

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

