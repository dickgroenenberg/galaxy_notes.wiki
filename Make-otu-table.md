The purpose of this tool is to group reads in OTUs and count the number of reads\
within each OTU. Most of the time this will be amplicon data (e.g. eDNA metabarcoding)\
that has been sequenced on an NGS platform (Illumina, IonTorrent, etc). Before the\
**"Make otu table"** tool can be used reads should at least be merged (assuming\
paired-end data) and preferably trimmed.\
\
\*.fastq.gz pairs need to be in the format "*filename*.**R1**.fastq.gz" and "*filename*.**R2**.gz"\
\
**"Merge reads"** will only accept zip files. Use **"Manage ZIP"** to zip the fastq.gz pairs.\
***
Temporary files created by 'Make otu table' are stored in /media/GalaxyData/database/files/\
\- these are only visible if "rm -rf $outlocation" in make-otu-table.sh (last line) is turned off (comment).\
By default only **galaxy** has full permissions on these temporary files. This is inconvenient when\
trying to access these files as **ubuntu** (/media is not inside the galaxy home folder) with _sshfs_.\
Change permissions to access these files from the ubuntu-mount:\
\
`sudo chmod -R 777 /media/GalaxyData/database/files/`