### 1.0 Quality Checking and Preprocessing

***


### 1.1 FastQC – quality control tool for high-through put sequencing data

Fastqc can summarize data coming from high-throughput sequencers.

- Can analyze many types of input files. Ex: BAMs, FastQs
- It supports several high-throughput sequencers' data outputs. Ex:  Illumina, PacBio and 454
- Provides summaries, tables, and plots so, problematic areas can be identified before further analysis of the data

More: [[https://www.bioinformatics.babraham.ac.uk/projects/fastqc/]]

### 1.2 MultiQC – Aggregate and visualize outputs from numerous other tools (FastQC, HTSeq, Tophat)

- Can go through the log files and summarize results generate through several pipelines

More: [[http://multiqc.info]]

### 1.3 BBduk (Decontamination Using Khmers) - this tool filters and trims reads for adapters and contaminants

- BBduk can do data-quality-related trimming, filtering, and masking operations
- All in one tool
- Multithreaded

More: [[https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/]]

### 1.4 Reformat - converts sequence files between different formats


More: [[https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/reformat-guide/]]

***

### 2.0 Aligners/Mappers

* Next-generation aligners are mappers NOT aligners
* Selection criteria of an aligner
  - Platform (Illumina, PacBio, Oxford Nanopore, 454)
  - The software has been updated and maintained
  - What types of reads are supported? PE or SE or both
  - Gapped/ungapped alignment
  - Handling of unmapped reads and multiple hits

More:

[[http://evomics.org/2014/01/alignment-methods/]]
[[https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4695832/]]

### 2.1 Short Read Aligners
Algorithm-Based Classification of Multiple Aligners 
- Multiple algorithms have been used

- Algorithms can be classified into two
  - Has table-base – seed and extend
  - BWT (Burrows Wheeler Transform)-based - 

### 2.2 Long Read Aligners

- Application-Specific Features of the Multiple Aligners
  - PacBio
  - Minion
  - [Meta-aligner](https://www.biorxiv.org/content/biorxiv/early/2016/06/21/060129.full.pdf)

More: [[https://www.hindawi.com/journals/bmri/2014/309650/]]

***

### 3.0 Assemblers

Assembly refers to aligning and merging longer DNA fragments to get original sequence.

* De novo Assembler
* Reference guided Assembler
* Hybrid Assembler
* Genome Assembler
* EST Assembler
* Short Read Assemblers
* Long Read Assemblers

**Quality matrix of an Assembly**

* N50: length for which the collection of all contigs of that length or longer covers at least 50% of assembly length 
* L50: The minimum number X such that X longest contigs cover at least 50% of the assembly
* NG50: where length of the reference genome is being covered
* NA50 and NGA50: where aligned blocks instead of contigs are taken
* Number of N’s per 100 kbp and GC %
* missassemblies: misassembled and unaligned contigs or contigs bases
* genes covered

**Software**
- Quast (Quality ASesment Tool)
