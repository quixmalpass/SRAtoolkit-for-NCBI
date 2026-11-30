# SRAtoolkit-for-NCBI
## Download and installation:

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


## Alternative way: 
* Download SRA toolkit for MacOS arm64 binary from github

`curl --output sratoolkit.tar.gz https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-mac64.tar.gz`
