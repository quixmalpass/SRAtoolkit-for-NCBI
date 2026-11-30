# SRAtoolkit-for-NCBI
## Download and installation of SRAtoolkit for MacOS (using computer terminal on Mac):

* Download SRA toolkit for MacOS arm64 binary from github

`cd Desktop/sratoolkit.3.4.1-mac-arm64/bin`

`./vdb-config -i`

* may need to run the following line prior to './vdb-config -i' if computer is killing download: 

`xattr -cr ~/Desktop/sratoolkit.3.4.1-mac-arm64`

* vdb-config opens a blue screen, **follow these steps to ensure correct settings:**
  * make sure that "Prefer SRA Lite files with simplified base quality scores" (Main) and "local file-caching" (Cache) are enabled
  * set "Location of user-repository" (Cache) to an empty directory (named "empty")

* run the following line to ensure the software is working:

`./fastq-dump --stdout -X 2 SRR390728`

* this should put out a result of "Read 2 spots for SRR390728 Written 2 spots for SRR390728" followed by reads and read info

## Download and installation of SRAtoolkit for Linux (when using HPC): 
* run this in the hpc:

`URL="https""://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-alma_linux64.tar.gz"
wget -O sratoolkit-linux64.tar.gz "$URL"
tar -xzf sratoolkit-linux64.tar.gz`

## Download data from NCBI using HPC and SRAtoolkit: 
* add toolkit to path

`export PATH="$PWD/$(ls -d sratoolkit.*-alma_linux64)/bin:$PATH"
which prefetch`

* set default configuration:

`vdb-config --restore-defaults`

* get SRR Accession number text file:
  * on NCBI site showing all SRA experiments within a project go to "Send to" in right hand corner
  * under "Send to" select "Run Selector" and click "Go"
  * this will open the "Run selector" page: you will see a table listing all 6 Passiflora species along with their SRR numbers
  * click the "Accession List" button under the "Select" section to download a text file named "SRR_Acc_List.txt" containing the SRR numbers for each sample

* download SRA files:

`prefetch --option-file SRR_Acc_List.txt`

* convert them to paired-end fastq files:

`cat SRR_Acc_List.txt | xargs -n 1 fasterq-dump --split-files`
