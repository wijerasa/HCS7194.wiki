### Go to the place where your Raw data is deposited 
- Illumina basespace
- [SRA-Sequence Read Archive](https://github.com/wijerasa/HCS7194/wiki/Chapter-1:---Raw-read-Archives-and-Cloud-Services)
- ENA -European Nucleotide Archive
- DDBJ-DNA Databank of Japan

### To Download FastQ files
Go to SRA: https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP049724

![](https://github.com/wijerasa/HCS7194/blob/master/Images/PRJEB5348.png)

Download the TEXT file by  clicking on the link

```bash
# Create a folder for metadata
mkdir $wd/RNASeq_Gene_Expression_Analysis/Metadata

# Move the PRJEB5348.txt to Metadata folder
mv ~/Downloads/PRJEB5348.txt $wd/RNASeq_Gene_Expression_Analysis/Metadata

# Change the directory to Metadata
cd $wd/RNASeq_Gene_Expression_Analysis/Metadata

# URLs for the samples are stored in 11th column
cut -f11 PRJEB5348.txt > sample_urls.txt

```

### Tutorial Experimental Design

|RunAccession|	Lane|	Sample|	BiolRep|
|-----------|-----------|-----------|-----------|
|ERR458493|	1|	WT|	1|
|ERR458494|	2|	WT|	1|
|ERR458495|	3|	WT|	1|
|ERR458500|	1|	SNF2|	1|
|ERR458501|	2|	SNF2|	1|
|ERR458502|	3|	SNF2|	1|

Create a table called 'experimental_desing' from the table above

```bash
# open a emptyfile using nano editor
nano experimental_desing

#Paste the content you copied
# The CTRL+X and hit "enter" to confirm the changes to the file

# Remove headers and create a new file with sample names
sed 1d experimental_desing | cut -f1 >  sample_names.txt
```