# Quick Start


UMI-Reducer is a method for processing and differentiating PCR duplicates from biological duplicates and bias-free estimation of mRNA abundance in the sample.


Download UMI-Reducer using

```
git clone https://github.com/smangul1/UMI-Reducer.git
```

Install UMI-Reducer from the base directory

```
cd UMI-Reducer
./install.sh 
```

Run UMI-Reducer analysis by a single command for the BAM file with mapped reads. BAM file needs to be indexed (.bai file). The format of read names is described [here](https://github.com/smangul1/UMI-Reducer/wiki/Format-of-the-read-name) 

```
./umi.reducer.sh example/toyExample.bam 
```

Find UMI-Reducer analysis in _toyExample_ directory. Learn more [here](https://github.com/smangul1/UMI-Reducer/wiki/UMI-Reducer-Output)

We also provide scripts and instructions how to prepare mapped reads. Learn more [here](https://github.com/smangul1/UMI-Reducer/wiki/Prepare-mapped-reads)