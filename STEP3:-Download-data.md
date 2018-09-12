### Go to the place where your Raw data is deposited 
- Illumina basespace
- [SRA-Sequence Read Archive](https://github.com/wijerasa/HCS7194/wiki/Chapter-1:---Raw-read-Archives-and-Cloud-Services)
- ENA -European Nucleotide Archive
- DDBJ-DNA Databank of Japan

### To Download FastQ files
Go to ENA: https://www.ebi.ac.uk/ena/data/view/PRJEB5348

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