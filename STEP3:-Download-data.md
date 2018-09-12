### Go to the place where your Raw data is deposited 
- Illumina basespace
- [SRA-Sequence Read Archive](https://github.com/wijerasa/HCS7194/wiki/Chapter-1:---Raw-read-Archives-and-Cloud-Services)
- ENA -European Nucleotide Archive
- DDBJ-DNA Databank of Japan

### To Download FastQ files
Go to ENA: https://www.ebi.ac.uk/ena/data/view/PRJEB5348

![](https://github.com/wijerasa/HCS7194/blob/master/Images/PRJEB5348.png)

``bash
mv ~/Downloads/PRJEB5348.txt $wd/
cut -f11 PRJEB5348

```