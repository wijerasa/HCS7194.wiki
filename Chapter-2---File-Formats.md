### FASTA 

Simple file format for DNA or peptide sequences.

![](https://github.com/wijerasa/HCS7194/blob/master/Images/FASTA.png)

#### Different Header Formats

[[https://en.wikipedia.org/wiki/FASTA_format]]

| Database | Format |
|:------------------------------------:|:--------------------------:|
GenBank|	gb\|accession\|locus
EMBL Data Library|	emb\|accession\|locus
DDBJ, DNA Database of Japan|	dbj\|accession\|locus
NBRF PIR|	pir\|\|entry
Protein Research Foundation|	prf\|\|name
SWISS-PROT|	sp\|accession\|entry name
Brookhaven Protein Data Bank|	pdb\|entry\|chain
Patents|	pat\|country\|number
GenInfo Backbone Id|	bbs\|number
General database identifier|	gnl\|database\|identifier
NCBI Reference Sequence|	ref\|accession\|locus
Local Sequence identifier|	lcl\|identifier


#### Filename extensions

[[https://en.wikipedia.org/wiki/FASTA_format]]



| Extension | Meaning |Notes |
|:------------------------------------:|:--------------------------:|:--------------------------------------------:|
| fasta|	generic fasta|	Any generic fasta file. Other extensions can be fas, fa, seq, fsa|
|fna|	fasta nucleic acid|	Used generically to specify nucleic acids|
|ffn|	FASTA nucleotide of gene regions|	Contains coding regions for a genome|
|faa|	fasta amino acid|	Contains amino acids. A multiple protein fasta file can have the more specific extension mpfa|
|frn|	FASTA non-coding RNA|	Contains non-coding RNA regions for a genome, in DNA alphabet e.g. tRNA, rRNA|

<hr>

### FASTQ

A text-based format for storing both a biological sequence (usually nucleotide sequence) and its corresponding quality scores.

![](https://github.com/wijerasa/HCS7194/blob/master/Images/FASTQ.png)

#### Phred Scores

- Likelihood probabilities (p) are real small decimal numbers, **e.g p = 10<sup>-20</sup>**
- A common practice to show them in logarithmic scale


![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph1.png)


- **Phred-Scaling** is an integer mapping


![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph2.png)

![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph3.png)


- **Phred Quality Score (Q)**

![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph4.png)

#### Base Quality

- A base-quality value represents the probability of that the corresponding base call is incorrect
- Base qualities are ASCII (American Standard Code for Information Interchange) encoded Phred scores
- Two variations have been in use
   - Sanger, Illumina Casava >1.8 variant

     ![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph5.png)

   - Solexa pipeline variant –Software delivered with Illumina Genome Analyzer (GA) Illumina Casava > 1.3 and < 1.8

      ![](https://github.com/wijerasa/HCS7194/blob/master/Images/ph6.png)

#### Phred Quality and Error

| Phred Score | P<sub>Error</sub> |
|:------------------------------------:|:--------------------------:|
3|	~ 50 %
10|	10%
15|	3.16%
20|	1%
30|	0.1%


[[https://en.wikipedia.org/wiki/FASTQ_format]]

![](https://github.com/wijerasa/HCS7194/blob/master/Images/Phred.png)