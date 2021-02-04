## Download genbank_full (nt) blast database directly
Unlike the subsets (CO1, 12S, rbcl, matK, etc.) that are created with\
the Snakefile (galaxy-tool-BLAST/utilities/genbank/Snakefile), the\
blast database for genbank itself (which is called by blastn.xml)\
is downloaded **_directly_** from NCBI. This can be done using:

`wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/nt.*tar.gz`

notice there are different files; **nt.*.tar.gz** is the non-redundant\
_**nucleotide**_ database and **nr.*.tar.gz** is the non-redundant _**protein**_\
database. 

On 20-04-2020 the size of the nt blastdb was 82 Gb, compared to\
80 Gb on 05-03-2020.