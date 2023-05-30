# Bioinformatics Pipeline Homepage
This page contains info on:
* [Sequencing Pipeline Overview](https://github.com/DOH-HNH0303/wadoh-seq-pipes/wiki#sequencing-pipeline-overview)
* [File Types](https://github.com/DOH-HNH0303/wadoh-seq-pipes/wiki#file-types)

###### For help please contact [Holly Halstead](mailto:holly.halstead@doh.wa.gov)

<br>

## <u>Sequencing Pipeline Overview</u>

### The Sequence Analysis Pipelines Currently Available at the Washingtons State Department of Health include:
* [SARS‑CoV‑2 WGS](https://github.com/DOH-HNH0303/wadoh-seq-pipes/wiki/SARS-CoV-2-WGS)
* [SARS‑CoV‑2 Wastewater](https://github.com/DOH-HNH0303/wadoh-seq-pipes/wiki/SARS%E2%80%91CoV%E2%80%912-Wastewater)

### Pipelines in Development include:
* Corynebacterium diphtheriae WGS -Holly
* Legionella WGS - Holly
* Mycobacterium tuberculosis (TB) WGS - Kristen
* Bacterial Hospital Acquired Infections (HAI) WGS - Drew

<br>

## <u>File Types</u>
###### Disclaimer: The following example data has been scrubbed clean of all human DNA and other sequencing artifacts. Only the first few lines of a given file are shown. To view a complete file, please click on the appropriate link to be taken to the full used file.

### Fastq


Fastq files contain raw sequence data that comes directly off sequencing technology such as the Illumina machines at the PHL. As described by [Wikipedia](https://en.wikipedia.org/wiki/FASTQ_format):

 > A FASTQ file has four line-separated fields per sequence:
 > * Field 1 begins with a '@' character and is followed by a sequence identifier and an optional description (like a [FASTA](https://en.wikipedia.org/wiki/FASTA_format) title line).
 > * Field 2 is the raw sequence letters.
 > * Field 3 begins with a '+' character and is optionally followed by the same sequence identifier (and any description) again.
 > * Field 4 encodes the quality values for the sequence in Field 2, and must contain the same number of symbols as letters in the sequence.

<br>

What the first few lines of paired forward and reverse fastq files look like:

[WA0868782-CoV138-VH00453-221230_L1_**1**.clean.fastq](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1_1.clean.fastq.gz)
```
@VH00453:69:AACGMYVM5:1:1101:49816:16638 1:N:0:GAGAATGGTT+TTGCTGCCGA
GTACCATACCTCTATTTAGGTTGTTTAATCCTTTAATAAAGTATAAATACTTCACTTTAGGACCTTTAGGTGTGT
+
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC;CCCCCCCCCCCCCCCCCCCCC
@VH00453:69:AACGMYVM5:1:1101:53224:16638 1:N:0:GAGAATGGTT+TTGCTGCCGA
CACTGGTACTGGTCAGGCAATAACAGTTACACCGGAAGCCAATATGGATCAAGAATCCTTTGGTGGTGCATCGTGT
+
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
```


[WA0868782-CoV138-VH00453-221230_L1_**2**.clean.fastq](https://github.com/DOH-HNH0303/wadoh-seq-pipes/blob/main/sars-cov-2-wgs/example_files/WA0868782-CoV138-VH00453-221230_L1_2.clean.fastq.gz)
```
@VH00453:69:AACGMYVM5:1:1101:49816:16638 2:N:0:GAGAATGGTT+TTGCTGCCGA
ATACAGAACTGGAACCACCTTGTAGGTTTGTTACAGACACACCTAAAGGTCCTAAAGTGAAGTATTTATACTTTAT
+
CCCCCCCCCCCCCCCCCCCCCC;CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC;CCCCCCCCCCCCCCCCCCCC
@VH00453:69:AACGMYVM5:1:1101:53224:16638 2:N:0:GAGAATGGTT+TTGCTGCCGA
GTTTTTAAGTGTAAAACCCACAGGGTCATTAGCACAAGTTGTAGGTATTTGTACATACTTACCTTTTAAGTCACAA
+
CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC;CCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCCC
```