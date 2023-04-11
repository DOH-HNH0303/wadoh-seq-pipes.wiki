# **SARS-CoV-2 WGS Sequence Analysis**
### Overview
This pipeline takes in WGS fastq sequences and outputs consensus genomes as fasta files. 
_Scroll down to see in-line examples, click the links on the side to see in-line examples, or see entire example files [here](https://github.com/DOH-HNH0303/wadoh-seq-pipes/tree/main/sars-cov-2-wgs/example_files)_

![image](https://user-images.githubusercontent.com/88352855/231282252-5509ffa4-b7b8-4bd7-ac1c-7a7867e321b8.png)

<br>

### Contact Us
##### Bioinformatician: [Holly Halstead](mailto:holly.halstead@doh.wa.gov)
##### Molecular Epi:
##### Sequencing lab:
***

<br/><br/>

Input(s) of Interest - please click on link to see example file when applicable:
| Description                                             | File type | Example     |
|---------------------------------------------------------|-----------|-------------|
| Raw sequence of forward strand (of DNA)                 | fastq     | [WA0868782-CoV138-VH00453-221230_L1_1.clean.fastq.gz](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1_1.clean.fastq.gz) |
| Raw sequence of reverse (or complement) strand (of DNA) | fastq     | [WA0868782-CoV138-VH00453-221230_L1_2.clean.fastq.gz](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1_2.clean.fastq.gz) |

<br>

Output(s) of Interest - please click on link to see example file when applicable:
| Description      | File type | Example |
|------------------|-----------|---------|
| Consensus Genome | Fasta     | [WA0868782-CoV138-VH00453-221230_L1.ivar.consensus.fasta](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1.ivar.consensus.fasta)    |

<br>

### QC Pass/Fail Metrics

<br/><br/>
### Sequence Processing Pipeline
##### [TheiaCoV_Illumina_PE](https://public-health-viral-genomics-theiagen.readthedocs.io/en/latest/theiacov_characterization_workflows.html)
![image](https://user-images.githubusercontent.com/88352855/223887552-8a73baee-cc28-40ce-9344-c2b30c337127.png)

### Other Useful Files
| Description      | File type | Example |
|------------------|-----------|---------|
| Variant Calls | tsv       | [WA0868782-CoV138-VH00453-221230_L1.ivar.tsv](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1.ivar.consensus.fasta)    |
