### 1.0 Quality Checking and Preprocessing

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
