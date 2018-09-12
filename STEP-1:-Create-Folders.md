### Prepare OSC Environment
```bash
# Make a soft link of your scratch folder onto your desktop
# Replace <osu8405> with your folder name
ln -s /fs/scratch/PAS1407/<osu8405>/ ~/Desktop/HCS7194

```
### Populate your folder structure


```bash
# Go to `~/Desktop/HCS7194`
cd ~/Desktop/HCS7194
```

```bash
# As a good practice, start  folder names with Upper case letters
mkdir RNASeq_Gene_Expression_Analysis

# Create a folder for the software

mkdir RNASeq_Gene_Expression_Analysis/Software

# Create a folder for the Preprocessing

mkdir RNASeq_Gene_Expression_Analysis/Preprocessing

# Create a folder for Read-Alignment

mkdir RNASeq_Gene_Expression_Analysis/Read_Alignment`

# Create a folder for Expression estimation

mkdir RNASeq_Gene_Expression_Analysis/Expression

# Create a folder for Differential expression analysis

mkdir RNASeq_Gene_Expression_Analysis/Differential_Expression_Analysis
```