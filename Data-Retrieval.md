Download data files in .sra format.

Download and unzip the sra toolkit.    
    http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?cmd=show&f=software&m=software&s=software

Add the the filepath for the bin directory in the sla toolkit to your bash path.    
    `PATH=$PATH:/path/to/toolkit/sratoolkit/bin`

Convert the .sra file into a .fasta file using fastaq-dump.   
    `fastaq-dump --fasta <filename>`

In python, fasta files can be read in using the Bio.SeqIO module. The following code prints out every nucleotide sequence from the .fasta file.

    from Bio import SeqIO  
    for seq_record in SeqIO.parse("examplename.fasta", "fasta"):    
            print(repr(seq_record.seq))
