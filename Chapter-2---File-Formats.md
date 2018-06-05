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

Phred Scores
➢	Likelihood probabilities (p) are real small decimal numbers, e.g p = 10-20
➢	Common practice to show them in logarithmic scale
