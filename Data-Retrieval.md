Download and unzip the sra toolkit.    
    http://www.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?cmd=show&f=software&m=software&s=software

Add the the filepath for the bin directory in the sla toolkit to your bash path.    
    `export PATH=$PATH:/path/to/toolkit/sratoolkit/bin`

Download .sra files and convert them to .fastq format. This has been automated in `getdata.py` (currently only on the data-retrieval branch). Downloading and conversion will probably take hours.  
    `python getdata.py path/to/data/directory/`

In python, .fastq files can be read in using the Bio.SeqIO module. The following code displays the sequences from the .fastq file.

    from Bio import SeqIO  
    for seq_record in SeqIO.parse("examplename.fastq", "fastq"):    
            print(repr(seq_record.seq))
