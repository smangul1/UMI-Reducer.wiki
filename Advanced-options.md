
# collapse PCRduplicates

```
usage: collapsePCRduplicates.py [-h] [--MAPQ MAPQ] [--u] [--chr CHR]
                                inbam outbam
```

# Additional scripts
By default, we extract reads with length 30-50bp 

You can customize the minimum and maximum length of the extracted tag by using `-min` and `-max` options.

For example to extract tags reads in range 27-50bp, use the following command

```
python extractTag.py -min 27 input outDir
```