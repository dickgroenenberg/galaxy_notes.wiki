## Download genbank_full (nt) blast database directly
Unlike the subsets (CO1, 12S, rbcl, matK, etc.) that are created with\
the Snakefile (galaxy-tool-BLAST/utilities/genbank/Snakefile), the\
blast database for genbank itself (which is called by blastn.xml)\
is downloaded directly from NCBI. This can be done using:

`wget ftp://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz`

notice there are different files; nt.gz is the nucleotide database\
and nr.gz is the non-redundant version thereof.\

Be aware that on 2020-02-02 nt.gz already is 91 Gb and that\
just md5sum or unzipping this file can take a significant amount\
of time.
