### Prepare OSC Environment
```bash
# Make a soft link of your scratch folder to your desktop
# Replace <osu8405> with your folder name
ln -s /fs/scratch/PAS1407/<osu8405>/ ~/Desktop/HCS7194

```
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
```

### HISAT2

URL: https://ccb.jhu.edu/software/hisat2/index.shtml

```bash
# Move into Software folder, assuming you are inside bbmap folder
cd ../

# Download the HISAT2 to this folder using git clone
git clone https://github.com/infphilo/hisat2.git

# Change the directory to hisat2
cd hisat2

# Create binaries
make

# Check the software
./hisat2
```

### STAR

URL: https://ccb.jhu.edu/software/hisat2/index.shtml

```bash
# Move into Software folder, assuming you are inside bbmap folder
cd ../

# Download the HISAT2 to this folder using git clone
git clone https://github.com/infphilo/hisat2.git

# Change the directory to hisat2
cd hisat2

# Create binaries
make

# Check the software
./hisat2
```

### featureCounts

URL: http://subread.sourceforge.net

```bash
# Move into Software folder, assuming you are inside hisat2 folder
cd ../

# Download the Subread to this folder using wget, but save it as subread-1.6.2.tar.gz
wget https://sourceforge.net/projects/subread/files/subread-1.6.2/subread-1.6.2-Linux-x86_64.tar.gz -O subread-1.6.2.tar.gz

# Extract files
tar -xvf subread-1.6.2.tar.gz 

# Change the directory to the extracted folder
cd subread-1.6.2-Linux-x86_64

# Check the software
./subread-1.6.2-Linux-x86_64/bin/featureCounts
```