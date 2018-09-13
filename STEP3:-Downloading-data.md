### Go to the place where your Raw data is deposited 
- Illumina basespace
- [SRA-Sequence Read Archive](https://github.com/wijerasa/HCS7194/wiki/Chapter-1:---Raw-read-Archives-and-Cloud-Services)
- ENA -European Nucleotide Archive
- DDBJ-DNA Databank of Japan

### To Download FastQ files

Data for this tutorial were deposited to SRA.

- Manuscript: https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4245787/
- Go to SRA: https://www.ncbi.nlm.nih.gov/Traces/study/?acc=SRP049724

![](https://github.com/wijerasa/HCS7194/blob/master/Images/SRP049724.png)

Download the RunInfoTable and Accession List  by  clicking on the buttons

```bash
# Create a folder for metadata
mkdir $wd/RNASeq_Gene_Expression_Analysis/Metadata

# Move the SRR_Acc_List.txt  and to Metadata folder
mv ~/Downloads/SRR_Acc_List.txt $wd/RNASeq_Gene_Expression_Analysis/Metadata
mv ~/Downloads/SraRunTable.txt $wd/RNASeq_Gene_Expression_Analysis/Metadata

# Change the directory to Metadata
cd $wd/RNASeq_Gene_Expression_Analysis/Metadata

```

### Tutorial Experimental Design

|Run|	Sample name|	dev stage|	treatment|
|-----------|-----------|-----------|-----------|
|SRR1649142|	U_24_r3|	24 h after flower opening|	Unpollinated|
|SRR1649141|	U_24_r2|	24 h after flower opening|	Unpollinated|
|SRR1649140|	U_24_r1|	24 h after flower opening|	Unpollinated|
|SRR1649133|	P_24_r3|	24 h after pollination	|Pollinated|
|SRR1649132|	P_24_r2	|24 h after pollination	|Pollinated|
|SRR1649131|	P_24_r1|	24 h after pollination|	Pollination|


Create a table called 'experimental_desing' from the table above

```bash
# open an empty file using the nano editor
nano experimental_design

#Paste the content you copied
# The CTRL+X and hit "enter" to confirm the changes to the file

# Remove headers and create a new file with sample names
sed 1d experimental_design | cut -f1 >  SRA_accession_tutorial.txt

# Download each FastQ file using sratoolkit
for acn in $(cat SRA_accession_tutorial.txt)
do
fastq-dump --outdir ../RAW_Reads/ --split-files --gzip $acn
done
```