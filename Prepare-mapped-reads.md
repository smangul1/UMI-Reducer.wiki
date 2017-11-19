Here we explain how to prepare mapped reads. 

## Split reads by barcode

Use extractTag.py to split the reads according to barcode

```
python extractTag.py example/SJV085_raw.fastq.gz example/splitted_FASTQ/
```

You expect to see FASTQ files in the splitted_FASTQ directory. This is example of the filename of split FASTQ file
`SJV085_raw_AAGC.fastq`. The number of created FASTQ files are equal to number of barcodes

## Map reads to the genome


