## Spesifikasi Server
```
GPU-accelerated p3s | p3s.4xlarge.8 | 16 vCPUs | 128 GiB | Intel Cascade Lake 3.0GHz | 8 / 15 Gbit/s | 2,000,000 PPS | GPU: 2 * NVIDIA A100 40GB P
```

## Sample
* [SRR24751367](https://trace.ncbi.nlm.nih.gov/Traces/?view=run_browser&acc=SRR24751367&display=metadata)
* [Referensi](https://www.ncbi.nlm.nih.gov/nuccore/NC_000006.12)

Download Sample :
```
prefetch SRR24751367 -X 100G
fasterq-dump SRR24751367.sra
```

## [Referensi](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/)
1. [GCA_000001405.15_GRCh38_full_analysis_set.fna.bwa_index.tar.gz](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_full_analysis_set.fna.bwa_index.tar.gz)
2. [GCA_000001405.15_GRCh38_full_analysis_set.fna.fai](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_full_analysis_set.fna.fai)
3. [GCA_000001405.15_GRCh38_full_analysis_set.fna.gz](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/GCA_000001405.15_GRCh38_full_analysis_set.fna.gz)

Extract Files
```
tar -xvf GCA_000001405.15_GRCh38_full_analysis_set.fna.bwa_index.tar.gz
gunzip GCA_000001405.15_GRCh38_full_analysis_set.fna.gz
```

Create Dictionary
```
gatk CreateSequenceDictionary GCA_000001405.15_GRCh38_full_analysis_set.fna
```
Struktur Referensi :
```
GCA_000001405.15_GRCh38_full_analysis_set.dict
GCA_000001405.15_GRCh38_full_analysis_set.fna
GCA_000001405.15_GRCh38_full_analysis_set.fna.alt
GCA_000001405.15_GRCh38_full_analysis_set.fna.amb
GCA_000001405.15_GRCh38_full_analysis_set.fna.ann
GCA_000001405.15_GRCh38_full_analysis_set.fna.bwt
GCA_000001405.15_GRCh38_full_analysis_set.fna.fai
GCA_000001405.15_GRCh38_full_analysis_set.fna.pac
GCA_000001405.15_GRCh38_full_analysis_set.fna.sa
```

# FQ2BAM

```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun fq2bam --ref /mnt/disksample/sample/grch38.fna.gz --in-fq /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq /mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq --out-bam /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam
```

Output :
```
[Parabricks Options Mesg]: Checking argument compatibility
[Parabricks Options Mesg]: Automatically generating ID prefix
[Parabricks Options Mesg]: Read group created for /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq and
/mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq
[Parabricks Options Mesg]: @RG\tID:SRR24751367.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24751367.1.1
[PB Info 2023-Jun-06 01:07:52] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:07:52] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 01:07:52] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 01:07:52] ||                       GPU-BWA mem, Sorting Phase-I                       ||
[PB Info 2023-Jun-06 01:07:52] ------------------------------------------------------------------------------
[M::bwa_idx_load_from_disk] read 0 ALT contigs
[PB Warning 2023-Jun-06 01:08:33][ParaBricks/src/pbOpts.cu:325]

WARNING
The system has 16 threads, however recommended number of threads with 2 GPU is 24.
The run might not finish or might have less than expected performance.

[PB Info 2023-Jun-06 01:08:33] GPU-BWA mem
[PB Info 2023-Jun-06 01:08:33] ProgressMeter    Reads           Base Pairs Aligned
[PB Info 2023-Jun-06 01:08:53] 5000000          510000000
[PB Info 2023-Jun-06 01:09:06] 10000000 990000000
[PB Info 2023-Jun-06 01:09:19] 15000000 1500000000
[PB Info 2023-Jun-06 01:09:31] 20000000 1990000000
[PB Info 2023-Jun-06 01:09:44] 25000000 2510000000
[PB Info 2023-Jun-06 01:09:58] 30000000 3000000000
[PB Info 2023-Jun-06 01:10:11] 35000000 3500000000
[PB Info 2023-Jun-06 01:10:24] 40000000 4000000000
[PB Info 2023-Jun-06 01:10:37] 45000000 4510000000
[PB Info 2023-Jun-06 01:10:50] 50000000 5010000000
[PB Info 2023-Jun-06 01:11:03] 55000000 5500000000
[PB Info 2023-Jun-06 01:11:16] 60000000 6000000000
[PB Info 2023-Jun-06 01:11:29] 65000000 6500000000
[PB Info 2023-Jun-06 01:11:42] 70000000 7000000000
[PB Info 2023-Jun-06 01:11:56] 75000000 7500000000
[PB Info 2023-Jun-06 01:12:09] 80000000 8000000000
[PB Info 2023-Jun-06 01:12:22] 85000000 8500000000
[PB Info 2023-Jun-06 01:12:36] 90000000 9010000000
[PB Info 2023-Jun-06 01:12:49] 95000000 9500000000
[PB Info 2023-Jun-06 01:13:02] 100000000        10000000000
[PB Info 2023-Jun-06 01:13:15] 105000000        10500000000
[PB Info 2023-Jun-06 01:13:28] 110000000        11000000000
[PB Info 2023-Jun-06 01:13:41] 115000000        11490000000
[PB Info 2023-Jun-06 01:13:54] 120000000        12000000000
[PB Info 2023-Jun-06 01:14:07] 125000000        12510000000
[PB Info 2023-Jun-06 01:14:21] 130000000        13000000000
[PB Info 2023-Jun-06 01:14:34] 135000000        13500000000
[PB Info 2023-Jun-06 01:14:47] 140000000        14000000000
[PB Info 2023-Jun-06 01:15:00] 145000000        14490000000
[PB Info 2023-Jun-06 01:15:14] 150000000        15000000000
[PB Info 2023-Jun-06 01:15:27] 155000000        15510000000
[PB Info 2023-Jun-06 01:15:42]
GPU-BWA Mem time: 429.111008 seconds
[PB Info 2023-Jun-06 01:15:42] GPU-BWA Mem is finished.

[main] CMD: /usr/local/parabricks/binaries//bin/bwa mem -Z ./pbOpts.txt /mnt/disksample/sample/grch38.fna.gz /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq /mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq @RG\tID:SRR24751367.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24751367.1.1
[main] Real time: 469.996 sec; CPU: 6791.484 sec
[PB Info 2023-Jun-06 01:15:42] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:15:42] ||        Program:                      GPU-BWA mem, Sorting Phase-I        ||
[PB Info 2023-Jun-06 01:15:42] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 01:15:42] ||        Start Time:                       Tue Jun  6 01:07:52 2023        ||
[PB Info 2023-Jun-06 01:15:42] ||        End Time:                         Tue Jun  6 01:15:42 2023        ||
[PB Info 2023-Jun-06 01:15:42] ||        Total Time:                           7 minutes 50 seconds        ||
[PB Info 2023-Jun-06 01:15:42] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:15:46] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:15:46] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 01:15:46] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 01:15:46] ||                             Sorting Phase-II                             ||
[PB Info 2023-Jun-06 01:15:46] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:15:46] progressMeter - Percentage
[PB Info 2023-Jun-06 01:15:46] 0.0       0.00 GB
[PB Info 2023-Jun-06 01:15:56] 45.5      0.00 GB
[PB Info 2023-Jun-06 01:16:06] 79.5      0.00 GB
[PB Info 2023-Jun-06 01:16:16] Sorting and Marking: 30.001 seconds
[PB Info 2023-Jun-06 01:16:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:16:16] ||        Program:                                  Sorting Phase-II        ||
[PB Info 2023-Jun-06 01:16:16] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 01:16:16] ||        Start Time:                       Tue Jun  6 01:15:46 2023        ||
[PB Info 2023-Jun-06 01:16:16] ||        End Time:                         Tue Jun  6 01:16:16 2023        ||
[PB Info 2023-Jun-06 01:16:16] ||        Total Time:                                     30 seconds        ||
[PB Info 2023-Jun-06 01:16:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:16:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:16:16] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 01:16:16] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 01:16:16] ||                         Marking Duplicates, BQSR                         ||
[PB Info 2023-Jun-06 01:16:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:16:16] progressMeter -  Percentage
[PB Info 2023-Jun-06 01:16:26] 5.6       22.45 GB
[PB Info 2023-Jun-06 01:16:36] 13.4      43.16 GB
[PB Info 2023-Jun-06 01:16:46] 22.2      38.80 GB
[PB Info 2023-Jun-06 01:16:56] 33.4      34.45 GB
[PB Info 2023-Jun-06 01:17:06] 42.6      29.99 GB
[PB Info 2023-Jun-06 01:17:16] 52.6      25.60 GB
[PB Info 2023-Jun-06 01:17:26] 59.7      21.17 GB
[PB Info 2023-Jun-06 01:17:36] 70.2      16.59 GB
[PB Info 2023-Jun-06 01:17:46] 76.8      12.17 GB
[PB Info 2023-Jun-06 01:17:56] 82.6      7.75 GB
[PB Info 2023-Jun-06 01:18:06] 91.2      3.31 GB
[PB Info 2023-Jun-06 01:18:16] 100.0     0.00 GB
[PB Info 2023-Jun-06 01:18:16] BQSR and writing final BAM:  120.036 seconds
[PB Info 2023-Jun-06 01:18:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 01:18:16] ||        Program:                          Marking Duplicates, BQSR        ||
[PB Info 2023-Jun-06 01:18:16] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 01:18:16] ||        Start Time:                       Tue Jun  6 01:16:16 2023        ||
[PB Info 2023-Jun-06 01:18:16] ||        End Time:                         Tue Jun  6 01:18:16 2023        ||
[PB Info 2023-Jun-06 01:18:16] ||        Total Time:                            2 minutes 0 seconds        ||
[PB Info 2023-Jun-06 01:18:16] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun haplotypecaller --ref /mnt/disksample/sample/grch38.fna.gz --in-bam /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam --out-variants /mnt/disksample/sample/test/wholeexome/SRR24751367_variants.vcf
```

Outoput : 


