# Quick Start


UMI-Reducer is a computational tool for processing and differentiating PCR duplicates from biological duplicates. UMI-Reducer uses Unique Molecular Identifiers (UMIs) and the mapping position of the read to identify and collapse reads that are technical duplicates. Remaining true biological reads are further used for bias-free estimate of mRNA. 

Download UMI-Reducer using

```
git clone https://github.com/smangul1/UMI-Reducer.git
```

Install UMI-Reducer from the base directory

```
cd UMI-Reducer
./install.sh 
```

Run UMI-Reducer analysis by a single command for the BAM file with mapped reads. BAM file needs to be indexed (.bai file). 

```
./UMI-Reducer.sh example/toyExample.bam 
```

Find UMI-Reducer analysis in _toyExample_ directory. Learn more here

Need to split reads by barcodes, we got you covered. Learn more here

# UMI-Reducer  Tutorial

Use the sidebar to the right to navigate UMI-Reducer tutorial. Get started with a toy example of 568 mapped RNA-Seq reads (example/toyExample.bam) distributed with UMI-Reducer package


# What is UMI-Reducer

UMI-Reducer is a method for processing and differentiating PCR duplicates from biological duplicates. UMI-Reducer uses UMIs and the mapping position of the read to identify and collapse reads that are technical duplicates. Remaining true biological reads are further used for bias-free estimate of mRNA abundance in the original lysate. This strategy is of particular use for libraries made from low amounts of starting material, which typically requires additional cycles of PCR and therefore is most prone to PCR duplicate bias.


# Preprint

Mangul, Serghei, et al.  [UMI-Reducer: Collapsing duplicate sequencing reads via Unique Molecular Identifiers](https://www.biorxiv.org/content/early/2017/01/25/103267)bioRxiv (2017): 103267.

# Presentations

# Contact

This software was developed by Serghei Mangul. Please do not hesitate to contact me (smangul@ucla.edu) if you have any comments, suggestions, or clarification requests regarding the tutorial or if you would like to contribute to this resource.






