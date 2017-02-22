# Progressive Approach for SNP Calling and Haplotype Assembly Using SMRT Data


### About

We develop a progressive approach for SNP calling and haplotype assembly that works very well for SMRT data. Our method can handle more than 200 million non-N bases on Chromosome 1 with 4 million reads, more than 100 blocks, each of which contains 2 million bases and more than 3000 SNP sites on average.


### Software

1. Download software package: [run.class](https://github.com/guofeieileen/SMRT/blob/master/run.class)

2. Download small example: [block.sam](https://github.com/guofeieileen/SMRT/blob/master/block.sam)

3. To run the software, try command: `java -Xmx5G run p1 p2 p3 p4 p5`

  * p1: read block

  * p2: [reference sequence](ftp://ftp.broadinstitute.org/pub/seq/references/Homo_sapiens_assembly19.fasta)

  * p3: [snp database](ftp://ftp.ncbi.nlm.nih.gov/snp/organisms/human_9606/VCF/00-All.vcf.gz)

  * p4: result path

  * p5: chromosome ID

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

