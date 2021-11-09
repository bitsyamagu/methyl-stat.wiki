Welcome to the methyl-stat wiki!

# f5_to_fq

f5_to_fq extracts FastQ files from Fast5 files. 

We run guppy basecaller with dna_r9.4.1_450bps_modbases_5mc_hac.cfg on already base-called Fast5 files.
Then guppy outputs another Fast5 files that includes another FastQ data blocks and related
ModBaseProbs data block. 

In these Fast5 files, two FastQ data blocks are hanging under each read entry. The first one is original FastQ block,
and second one is re-base called FastQ with ModBaseProbs. The second FastQ sequence has different bases and length 
from its original.  

Thus guppy inserts another FastQ data block when it invoked on already base-called Fast5 files.
So f5_to_fq extracts only the last FastQ data blocks from Fast5 to match positions and mod base scores later.

f5_to_fq can run in parallel, but when you run this as 60 or more processes, it will requires too much buffer cache(memory allocated by your operating system automatically).