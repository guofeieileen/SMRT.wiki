# Progressive Approach for SNP Calling and Haplotype Assembly Using SMRT Data


### About

We develop a progressive approach for SNP calling and haplotype assembly that works very well for SMRT data. 

Our method takes a set of pre-aligned reads, the reference sequence, dbSNP and chromosome ID (1-22) as its input. The output contains two files, named info.snp and group.mtx.

Our method can handle more than 200 million non-N bases on Chromosome 1 with 4 million reads, more than 100 blocks, each of which contains 2 million bases and more than 3000 SNP sites on average.


### Software

To run our program, put following files under the same directory: run.class, block.sam, Homo_sapiens_assembly19.fasta, 00-All.vcf, where run.class is the executible file, block.sam the pre-aligned reads in a block, Homo_sapiens_assembly19.fasta the reference sequence, 00-ALL.vcf the dbSNP.

1. Download software package: [run.class](https://github.com/guofeieileen/SMRT/blob/master/run.class)

2. Download small example: [block.sam](https://github.com/guofeieileen/SMRT/blob/master/block.sam)

3. Download reference sequence: [Homo_sapiens_assembly19.fasta](ftp://ftp.broadinstitute.org/pub/seq/references/Homo_sapiens_assembly19.fasta)

and 
4. Download dbSNP: [00-All.vcf](ftp://ftp.ncbi.nlm.nih.gov/snp/organisms/human_9606/VCF/00-All.vcf.gz)



To run the software, try command: `java -Xmx5G run block.sam Homo_sapiens_assembly19.fasta 00-All.vcf p4 p5`

  * p1: pre-aligned reads in a block

  * p2: [reference sequence (also required by our program)](ftp://ftp.broadinstitute.org/pub/seq/references/Homo_sapiens_assembly19.fasta)

  * p3: [dbSNP](ftp://ftp.ncbi.nlm.nih.gov/snp/organisms/human_9606/VCF/00-All.vcf.gz)

  * p4: chromosome ID (1-22)

  * p5: result path

4. Output

  * SNP calling: [info.snp](https://github.com/guofeieileen/SMRT/blob/master/info.snp)

  * Haplotype assembly: [group.mtx](https://github.com/guofeieileen/SMRT/blob/master/group.mtx)

5. Environment

  * Red Hat Linux

  * Intel Xeon CPU

  * 32GB RAM


### Data

* PacBio sequencing data on NA12878 (Accession: SRX638310): [here](ftp://ftp.ncbi.nlm.nih.gov/1000genomes/ftp/phase3/integrated_sv_map/supporting/NA12878/pacbio/)

* NIST Human data on NA24385 (Ashkenazim Trio Son: HG002): [here](ftp://ftp-trace.ncbi.nih.gov/giab/ftp/data/AshkenazimTrio/HG002_NA24385_son/PacBio_MtSinai_NIST/)


### Result

* Simulation data: [chromosome 1](https://github.com/guofeieileen/SMRT/blob/master/simulate.zip)

* Real data: [chromosome 1](https://github.com/guofeieileen/SMRT/blob/master/real.zip)

> We use six servers (72 CPU, 1536GB RAM) to complete the experiment.
