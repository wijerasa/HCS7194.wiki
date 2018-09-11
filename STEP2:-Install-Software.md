### Download and configure your software

#### Fastqc

URL: https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

```bash
# Move into Software folder
cd RNASeq_Gene_Expression_Analysis/Software

# Download the Fastqc to this folder using wget
wget https://www.bioinformatics.babraham.ac.uk/projects/fastqc/fastqc_v0.11.7.zip

# Decompress the folder
unzip  fastqc_v0.11.7.zip

# Change the directory to Fastqc
cd FastQC

# Change the executable permission of fastqc file
chmod a+x ./fastqc

# Check the software

./fastqc -h
```

### BBduk

URL: https://jgi.doe.gov/data-and-tools/bbtools/bb-tools-user-guide/bbduk-guide/

```bash
# Move into Software folder, assuming you are inside FastQC folder
cd ../

# Download the BBduk to this folder using wget
wget https://sourceforge.net/projects/bbmap/files/BBMap_38.23.tar.gz

# Extract files
tar -xvzf BBMap_38.23.tar.gz

# Change the directory to bbmap
cd bbmap

# Check the software
./bbduk.sh
