# Sample 
* [SRR24801293](https://www.ncbi.nlm.nih.gov/sra/?term=SRR24801293)
* [SRR24801295](https://www.ncbi.nlm.nih.gov/sra/?term=SRR24801295)

Download Sample :
```
prefetch SRR24801293 -X 100G
fasterq-dump SRR24801293 --split-files

prefetch SRR24801295 -X 100G
fasterq-dump SRR24801295 --split-files
```

# [Referensi](https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/001/405/GCA_000001405.15_GRCh38/seqs_for_alignment_pipelines.ucsc_ids/)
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


# Minimum 
## Spesifikasi Server
```
GPU-accelerated p3s | p3s.2xlarge.8 | 8 vCPUs | 64 GiB | Intel Cascade Lake 3.0GHz | 4 / 10 Gbit/s | 1,000,000 PPS | GPU: 1 * NVIDIA A100 40GB P
```

# Alignment Normal Sample
```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun fq2bam --ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna --in-fq /mnt/disksample/sample/test/mutec/SRR24927863_1.fastq /mnt/disksample/sample/test/mutec/SRR24927863_2.fastq --out-bam /mnt/disksample/sample/test/mutec/normal.bam
```

Output :
```
[Parabricks Options Mesg]: Checking argument compatibility
[Parabricks Options Mesg]: Automatically generating ID prefix
[Parabricks Options Mesg]: Read group created for /mnt/disksample/sample/test/mutec/SRR24927863_1.fastq and
/mnt/disksample/sample/test/mutec/SRR24927863_2.fastq
[Parabricks Options Mesg]: @RG\tID:SRR24927863.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24927863.1.1
[PB Info 2023-Jun-18 05:03:10] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:03:10] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:03:10] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:03:10] ||                       GPU-BWA mem, Sorting Phase-I                       ||
[PB Info 2023-Jun-18 05:03:10] ------------------------------------------------------------------------------
[M::bwa_idx_load_from_disk] read 261 ALT contigs
[PB Warning 2023-Jun-18 05:03:50][ParaBricks/src/pbOpts.cu:316]

WARNING
The system has 62 GB, however recommended RAM with 1 GPU is 64 GB.
The run might not finish or might have less than expected performance.

[PB Warning 2023-Jun-18 05:03:50][ParaBricks/src/pbOpts.cu:325]

WARNING
The system has 8 threads, however recommended number of threads with 1 GPU is 16.
The run might not finish or might have less than expected performance.

[PB Info 2023-Jun-18 05:03:50] GPU-BWA mem
[PB Info 2023-Jun-18 05:03:50] ProgressMeter    Reads           Base Pairs Aligned
[PB Info 2023-Jun-18 05:04:43] 5052920          720000000
[PB Info 2023-Jun-18 05:05:31] 10101516 1440000000
[PB Info 2023-Jun-18 05:06:19] 15152184 2160000000
[PB Info 2023-Jun-18 05:07:11] 20189716 2880000000
[PB Info 2023-Jun-18 05:08:00] 25224502 3600000000
[PB Info 2023-Jun-18 05:08:49] 30260766 4320000000
[PB Info 2023-Jun-18 05:09:15]
GPU-BWA Mem time: 324.940994 seconds
[PB Info 2023-Jun-18 05:09:15] GPU-BWA Mem is finished.
[main] CMD: /usr/local/parabricks/binaries//bin/bwa mem -Z ./pbOpts.txt /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna /mnt/disksample/sample/test/mutec/SRR24927863_1.fastq /mnt/disksample/sample/test/mutec/SRR24927863_2.fastq @RG\tID:SRR24927863.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24927863.1.1
[main] Real time: 364.102 sec; CPU: 2596.325 sec
[PB Info 2023-Jun-18 05:09:15] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:15] ||        Program:                      GPU-BWA mem, Sorting Phase-I        ||
[PB Info 2023-Jun-18 05:09:15] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:09:15] ||        Start Time:                       Sun Jun 18 05:03:10 2023        ||
[PB Info 2023-Jun-18 05:09:15] ||        End Time:                         Sun Jun 18 05:09:15 2023        ||
[PB Info 2023-Jun-18 05:09:15] ||        Total Time:                            6 minutes 5 seconds        ||
[PB Info 2023-Jun-18 05:09:15] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:16] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:09:16] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:09:16] ||                             Sorting Phase-II                             ||
[PB Info 2023-Jun-18 05:09:16] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:16] progressMeter - Percentage
[PB Info 2023-Jun-18 05:09:16] 0.0       0.00 GB
[PB Info 2023-Jun-18 05:09:26] Sorting and Marking: 10.000 seconds
[PB Info 2023-Jun-18 05:09:26] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:26] ||        Program:                                  Sorting Phase-II        ||
[PB Info 2023-Jun-18 05:09:26] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:09:26] ||        Start Time:                       Sun Jun 18 05:09:16 2023        ||
[PB Info 2023-Jun-18 05:09:26] ||        End Time:                         Sun Jun 18 05:09:26 2023        ||
[PB Info 2023-Jun-18 05:09:26] ||        Total Time:                                     10 seconds        ||
[PB Info 2023-Jun-18 05:09:26] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:26] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:26] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:09:26] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:09:26] ||                         Marking Duplicates, BQSR                         ||
[PB Info 2023-Jun-18 05:09:26] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:09:26] progressMeter -  Percentage
[PB Info 2023-Jun-18 05:09:36] 5.9       12.18 GB
[PB Info 2023-Jun-18 05:09:46] 15.2      11.02 GB
[PB Info 2023-Jun-18 05:09:56] 29.0      9.86 GB
[PB Info 2023-Jun-18 05:10:06] 39.1      8.70 GB
[PB Info 2023-Jun-18 05:10:16] 49.3      7.54 GB
[PB Info 2023-Jun-18 05:10:26] 57.3      6.39 GB
[PB Info 2023-Jun-18 05:10:36] 66.2      5.22 GB
[PB Info 2023-Jun-18 05:10:46] 75.2      4.11 GB
[PB Info 2023-Jun-18 05:10:56] 79.1      2.93 GB
[PB Info 2023-Jun-18 05:11:06] 84.1      1.81 GB
[PB Info 2023-Jun-18 05:11:16] 90.4      0.60 GB
[PB Info 2023-Jun-18 05:11:26] 100.0     0.00 GB
[PB Info 2023-Jun-18 05:11:26] BQSR and writing final BAM:  120.032 seconds
[PB Info 2023-Jun-18 05:11:26] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:11:26] ||        Program:                          Marking Duplicates, BQSR        ||
[PB Info 2023-Jun-18 05:11:26] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:11:26] ||        Start Time:                       Sun Jun 18 05:09:26 2023        ||
[PB Info 2023-Jun-18 05:11:26] ||        End Time:                         Sun Jun 18 05:11:26 2023        ||
[PB Info 2023-Jun-18 05:11:26] ||        Total Time:                            2 minutes 0 seconds        ||
[PB Info 2023-Jun-18 05:11:26] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

# Alignment Tumor Sample
```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun fq2bam --ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna --in-fq /mnt/disksample/sample/test/mutec/SRR24927865_1.fastq /mnt/disksample/sample/test/mutec/SRR24927865_2.fastq --out-bam /mnt/disksample/sample/test/mutec/tumor.bam
```

Output :
```
[Parabricks Options Mesg]: Checking argument compatibility
[Parabricks Options Mesg]: Automatically generating ID prefix
[Parabricks Options Mesg]: Read group created for /mnt/disksample/sample/test/mutec/SRR24927865_1.fastq and
/mnt/disksample/sample/test/mutec/SRR24927865_2.fastq
[Parabricks Options Mesg]: @RG\tID:SRR24927865.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24927865.1.1
[PB Info 2023-Jun-18 05:11:37] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:11:37] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:11:37] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:11:37] ||                       GPU-BWA mem, Sorting Phase-I                       ||
[PB Info 2023-Jun-18 05:11:37] ------------------------------------------------------------------------------
[M::bwa_idx_load_from_disk] read 261 ALT contigs
[PB Warning 2023-Jun-18 05:11:43][ParaBricks/src/pbOpts.cu:316]

WARNING
The system has 62 GB, however recommended RAM with 1 GPU is 64 GB.
The run might not finish or might have less than expected performance.

[PB Warning 2023-Jun-18 05:11:43][ParaBricks/src/pbOpts.cu:325]

WARNING
The system has 8 threads, however recommended number of threads with 1 GPU is 16.
The run might not finish or might have less than expected performance.

[PB Info 2023-Jun-18 05:11:43] GPU-BWA mem
[PB Info 2023-Jun-18 05:11:43] ProgressMeter    Reads           Base Pairs Aligned
[PB Info 2023-Jun-18 05:12:36] 5038806          720000000
[PB Info 2023-Jun-18 05:13:24] 10073666 1440000000
[PB Info 2023-Jun-18 05:14:13] 15109254 2160000000
[PB Info 2023-Jun-18 05:15:04] 20139204 2880000000
[PB Info 2023-Jun-18 05:15:54] 25159666 3600000000
[PB Info 2023-Jun-18 05:16:43] 30182050 4320000000
[PB Info 2023-Jun-18 05:17:27]
GPU-BWA Mem time: 343.662496 seconds
[PB Info 2023-Jun-18 05:17:27] GPU-BWA Mem is finished.


[main] CMD: /usr/local/parabricks/binaries//bin/bwa mem -Z ./pbOpts.txt /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna /mnt/disksample/sample/test/mutec/SRR24927865_1.fastq /mnt/disksample/sample/test/mutec/SRR24927865_2.fastq @RG\tID:SRR24927865.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24927865.1.1
[main] Real time: 350.119 sec; CPU: 2750.040 sec
[PB Info 2023-Jun-18 05:17:27] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:27] ||        Program:                      GPU-BWA mem, Sorting Phase-I        ||
[PB Info 2023-Jun-18 05:17:27] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:17:27] ||        Start Time:                       Sun Jun 18 05:11:37 2023        ||
[PB Info 2023-Jun-18 05:17:27] ||        End Time:                         Sun Jun 18 05:17:27 2023        ||
[PB Info 2023-Jun-18 05:17:27] ||        Total Time:                           5 minutes 50 seconds        ||
[PB Info 2023-Jun-18 05:17:27] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:29] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:29] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:17:29] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:17:29] ||                             Sorting Phase-II                             ||
[PB Info 2023-Jun-18 05:17:29] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:29] progressMeter - Percentage
[PB Info 2023-Jun-18 05:17:29] 0.0       0.00 GB
[PB Info 2023-Jun-18 05:17:39] Sorting and Marking: 10.000 seconds
[PB Info 2023-Jun-18 05:17:39] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:39] ||        Program:                                  Sorting Phase-II        ||
[PB Info 2023-Jun-18 05:17:39] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:17:39] ||        Start Time:                       Sun Jun 18 05:17:29 2023        ||
[PB Info 2023-Jun-18 05:17:39] ||        End Time:                         Sun Jun 18 05:17:39 2023        ||
[PB Info 2023-Jun-18 05:17:39] ||        Total Time:                                     10 seconds        ||
[PB Info 2023-Jun-18 05:17:39] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:39] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:39] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:17:39] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:17:39] ||                         Marking Duplicates, BQSR                         ||
[PB Info 2023-Jun-18 05:17:39] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:17:39] progressMeter -  Percentage
[PB Info 2023-Jun-18 05:17:49] 5.0       12.89 GB
[PB Info 2023-Jun-18 05:17:59] 12.9      11.72 GB
[PB Info 2023-Jun-18 05:18:09] 22.7      10.53 GB
[PB Info 2023-Jun-18 05:18:19] 33.5      9.35 GB
[PB Info 2023-Jun-18 05:18:29] 42.1      8.17 GB
[PB Info 2023-Jun-18 05:18:39] 51.2      7.02 GB
[PB Info 2023-Jun-18 05:18:49] 59.4      5.79 GB
[PB Info 2023-Jun-18 05:18:59] 70.3      4.62 GB
[PB Info 2023-Jun-18 05:19:09] 76.1      3.43 GB
[PB Info 2023-Jun-18 05:19:19] 81.3      2.32 GB
[PB Info 2023-Jun-18 05:19:29] 85.8      1.08 GB
[PB Info 2023-Jun-18 05:19:39] 100.0     0.00 GB
[PB Info 2023-Jun-18 05:19:39] BQSR and writing final BAM:  120.033 seconds
[PB Info 2023-Jun-18 05:19:39] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:19:39] ||        Program:                          Marking Duplicates, BQSR        ||
[PB Info 2023-Jun-18 05:19:39] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:19:39] ||        Start Time:                       Sun Jun 18 05:17:39 2023        ||
[PB Info 2023-Jun-18 05:19:39] ||        End Time:                         Sun Jun 18 05:19:39 2023        ||
[PB Info 2023-Jun-18 05:19:39] ||        Total Time:                            2 minutes 0 seconds        ||
[PB Info 2023-Jun-18 05:19:39] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

# Base Quality Score Recalibration with Known Site - Normal Sample
```
docker run --rm --gpus all -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun bqsr \
--ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-bam /mnt/disksample/sample/test/mutec/normal.bam \
--knownSites /mnt/disksample/sample/rename-00-common_all.vcf.gz \
--out-recal-file /mnt/disksample/sample/test/mutec/normal.bqsr.table
```

Output:
```
[PB Info 2023-Jun-18 05:19:50] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:19:50] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:19:50] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:19:50] ||                                   bqsr                                   ||
[PB Info 2023-Jun-18 05:19:50] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:20:17] ProgressMeter -  Current-Locus   Elapsed-Minutes
[PB Info 2023-Jun-18 05:20:18] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:20:19] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:20:20] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:21] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:22] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:23] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:24] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:25] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:26] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:20:27] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:28] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:29] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:30] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:31] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:32] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:20:33] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:34] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:35] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:36] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:37] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:38] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:20:39] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:20:40] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:20:41] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:20:42] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:20:43] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:20:44] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:45] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:46] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:47] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:48] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:49] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:20:50] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:51] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:52] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:53] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:54] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:55] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:20:56] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:20:57] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:20:58] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:20:59] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:21:00] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:21:01] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:21:02] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:03] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:04] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:05] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:06] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:07] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:08] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:21:09] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:10] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:11] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:12] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:13] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:14] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:21:15] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:21:16] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:21:17] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:21:18] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:21:19] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:21:20] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:21] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:22] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:23] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:24] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:25] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:26] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:21:27] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:21:28] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:21:29] ProgressMeter -  chr1:43553579   1.2
[PB Info 2023-Jun-18 05:21:30] ProgressMeter -  chr1:43553579   1.2
[PB Info 2023-Jun-18 05:21:31] ProgressMeter -  chr1:43553579   1.2
[PB Info 2023-Jun-18 05:21:32] ProgressMeter -  chr1:46346872   1.2
[PB Info 2023-Jun-18 05:21:33] ProgressMeter -  chr1:152353165  1.3
[PB Info 2023-Jun-18 05:21:34] ProgressMeter -  chr2:3784988    1.3
[PB Info 2023-Jun-18 05:21:35] ProgressMeter -  chr2:96761679   1.3
[PB Info 2023-Jun-18 05:21:36] ProgressMeter -  chr2:200926660  1.3
[PB Info 2023-Jun-18 05:21:37] ProgressMeter -  chr3:44447753   1.3
[PB Info 2023-Jun-18 05:21:38] ProgressMeter -  chr3:126767137  1.4
[PB Info 2023-Jun-18 05:21:39] ProgressMeter -  chr4:55954302   1.4
[PB Info 2023-Jun-18 05:21:40] ProgressMeter -  chr5:77582546   1.4
[PB Info 2023-Jun-18 05:21:41] ProgressMeter -  chr6:24502321   1.4
[PB Info 2023-Jun-18 05:21:42] ProgressMeter -  chr6:116898363  1.4
[PB Info 2023-Jun-18 05:21:43] ProgressMeter -  chr7:44116738   1.4
[PB Info 2023-Jun-18 05:21:44] ProgressMeter -  chr7:103596584  1.4
[PB Info 2023-Jun-18 05:21:45] ProgressMeter -  chr8:30564336   1.5
[PB Info 2023-Jun-18 05:21:46] ProgressMeter -  chr9:39150036   1.5
[PB Info 2023-Jun-18 05:21:47] ProgressMeter -  chr10:879847    1.5
[PB Info 2023-Jun-18 05:21:48] ProgressMeter -  chr10:119043972 1.5
[PB Info 2023-Jun-18 05:21:49] ProgressMeter -  chr11:65536528  1.5
[PB Info 2023-Jun-18 05:21:50] ProgressMeter -  chr12:26665867  1.6
[PB Info 2023-Jun-18 05:21:51] ProgressMeter -  chr12:116964657 1.6
[PB Info 2023-Jun-18 05:21:52] ProgressMeter -  chr13:102636394 1.6
[PB Info 2023-Jun-18 05:21:53] ProgressMeter -  chr15:43632776  1.6
[PB Info 2023-Jun-18 05:21:54] ProgressMeter -  chr16:19718003  1.6
[PB Info 2023-Jun-18 05:21:55] ProgressMeter -  chr16:89279677  1.6
[PB Info 2023-Jun-18 05:21:56] ProgressMeter -  chr17:42109285  1.6
[PB Info 2023-Jun-18 05:21:57] ProgressMeter -  chr17:80213859  1.7
[PB Info 2023-Jun-18 05:21:58] ProgressMeter -  chr19:12813176  1.7
[PB Info 2023-Jun-18 05:21:59] ProgressMeter -  chr19:48991322  1.7
[PB Info 2023-Jun-18 05:22:00] ProgressMeter -  chr20:31866836  1.7
[PB Info 2023-Jun-18 05:22:01] ProgressMeter -  chr20:64083169  1.7
[PB Info 2023-Jun-18 05:22:02] ProgressMeter -  chrX:1427797    1.8
[PB Info 2023-Jun-18 05:22:03] ProgressMeter -  chrX:71458224   1.8
[PB Info 2023-Jun-18 05:22:04] ProgressMeter -  chrX:154354338  1.8
[PB Info 2023-Jun-18 05:22:05] ProgressMeter -  chrEBV:36416    1.8
[PB Info 2023-Jun-18 05:22:05] 3394601 reads are filtered
[PB Info 2023-Jun-18 05:22:06] Time 136.380(535.669) seconds

[PB Info 2023-Jun-18 05:22:06] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:22:06] ||        Program:                                              bqsr        ||
[PB Info 2023-Jun-18 05:22:06] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:22:06] ||        Start Time:                       Sun Jun 18 05:19:50 2023        ||
[PB Info 2023-Jun-18 05:22:06] ||        End Time:                         Sun Jun 18 05:22:06 2023        ||
[PB Info 2023-Jun-18 05:22:06] ||        Total Time:                           2 minutes 16 seconds        ||
[PB Info 2023-Jun-18 05:22:06] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

# Base Quality Score Recalibration with Known Site - Tumor Sample
```
docker run --rm --gpus all -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun bqsr \
--ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-bam /mnt/disksample/sample/test/mutec/tumor.bam \
--knownSites /mnt/disksample/sample/rename-00-common_all.vcf.gz \
--out-recal-file /mnt/disksample/sample/test/mutec/tumor.bqsr.table
```

Output :
```
[PB Info 2023-Jun-18 05:22:17] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:22:17] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:22:17] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:22:17] ||                                   bqsr                                   ||
[PB Info 2023-Jun-18 05:22:17] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:22:36] ProgressMeter -  Current-Locus   Elapsed-Minutes
[PB Info 2023-Jun-18 05:22:37] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:22:38] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:22:39] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:40] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:41] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:42] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:43] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:44] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:45] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:22:46] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:47] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:48] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:49] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:50] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:51] ProgressMeter -  :0      0.2
[PB Info 2023-Jun-18 05:22:52] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:53] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:54] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:55] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:56] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:57] ProgressMeter -  :0      0.3
[PB Info 2023-Jun-18 05:22:58] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:22:59] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:23:00] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:23:01] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:23:02] ProgressMeter -  :0      0.4
[PB Info 2023-Jun-18 05:23:03] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:04] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:05] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:06] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:07] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:08] ProgressMeter -  :0      0.5
[PB Info 2023-Jun-18 05:23:09] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:10] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:11] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:12] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:13] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:14] ProgressMeter -  :0      0.6
[PB Info 2023-Jun-18 05:23:15] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:16] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:17] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:18] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:19] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:20] ProgressMeter -  :0      0.7
[PB Info 2023-Jun-18 05:23:21] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:22] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:23] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:24] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:25] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:26] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:27] ProgressMeter -  :0      0.8
[PB Info 2023-Jun-18 05:23:28] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:29] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:30] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:31] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:32] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:33] ProgressMeter -  :0      0.9
[PB Info 2023-Jun-18 05:23:34] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:23:35] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:23:36] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:23:37] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:23:38] ProgressMeter -  :0      1.0
[PB Info 2023-Jun-18 05:23:39] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:40] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:41] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:42] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:43] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:44] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:45] ProgressMeter -  :0      1.1
[PB Info 2023-Jun-18 05:23:46] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:47] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:48] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:49] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:50] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:51] ProgressMeter -  :0      1.2
[PB Info 2023-Jun-18 05:23:52] ProgressMeter -  :0      1.3
[PB Info 2023-Jun-18 05:23:53] ProgressMeter -  :0      1.3
[PB Info 2023-Jun-18 05:23:54] ProgressMeter -  :0      1.3
[PB Info 2023-Jun-18 05:23:55] ProgressMeter -  :0      1.3
[PB Info 2023-Jun-18 05:23:56] ProgressMeter -  :0      1.3
[PB Info 2023-Jun-18 05:23:57] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:23:58] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:23:59] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:24:00] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:24:01] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:24:02] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:24:03] ProgressMeter -  :0      1.4
[PB Info 2023-Jun-18 05:24:04] ProgressMeter -  :0      1.5
[PB Info 2023-Jun-18 05:24:05] ProgressMeter -  :0      1.5
[PB Info 2023-Jun-18 05:24:06] ProgressMeter -  :0      1.5
[PB Info 2023-Jun-18 05:24:07] ProgressMeter -  :0      1.5
[PB Info 2023-Jun-18 05:24:08] ProgressMeter -  :0      1.5
[PB Info 2023-Jun-18 05:24:09] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:10] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:11] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:12] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:13] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:14] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:15] ProgressMeter -  :0      1.6
[PB Info 2023-Jun-18 05:24:16] ProgressMeter -  :0      1.7
[PB Info 2023-Jun-18 05:24:17] ProgressMeter -  :0      1.7
[PB Info 2023-Jun-18 05:24:18] ProgressMeter -  :0      1.7
[PB Info 2023-Jun-18 05:24:19] ProgressMeter -  :0      1.7
[PB Info 2023-Jun-18 05:24:20] ProgressMeter -  :0      1.7
[PB Info 2023-Jun-18 05:24:21] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:22] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:23] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:24] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:25] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:26] ProgressMeter -  :0      1.8
[PB Info 2023-Jun-18 05:24:27] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:28] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:29] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:30] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:31] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:32] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:33] ProgressMeter -  :0      1.9
[PB Info 2023-Jun-18 05:24:34] ProgressMeter -  :0      2.0
[PB Info 2023-Jun-18 05:24:35] ProgressMeter -  chr1:51271118   2.0
[PB Info 2023-Jun-18 05:24:36] ProgressMeter -  chr1:51271118   2.0
[PB Info 2023-Jun-18 05:24:37] ProgressMeter -  chr1:51271118   2.0
[PB Info 2023-Jun-18 05:24:38] ProgressMeter -  chr1:89713296   2.0
[PB Info 2023-Jun-18 05:24:39] ProgressMeter -  chr1:156844742  2.0
[PB Info 2023-Jun-18 05:24:40] ProgressMeter -  chr1:228250019  2.1
[PB Info 2023-Jun-18 05:24:41] ProgressMeter -  chr2:71423868   2.1
[PB Info 2023-Jun-18 05:24:42] ProgressMeter -  chr2:177618180  2.1
[PB Info 2023-Jun-18 05:24:43] ProgressMeter -  chr3:38009616   2.1
[PB Info 2023-Jun-18 05:24:44] ProgressMeter -  chr3:113959185  2.1
[PB Info 2023-Jun-18 05:24:45] ProgressMeter -  chr4:72312304   2.1
[PB Info 2023-Jun-18 05:24:46] ProgressMeter -  chr5:51384621   2.2
[PB Info 2023-Jun-18 05:24:47] ProgressMeter -  chr6:3225561    2.2
[PB Info 2023-Jun-18 05:24:48] ProgressMeter -  chr6:57147932   2.2
[PB Info 2023-Jun-18 05:24:49] ProgressMeter -  chr7:21511163   2.2
[PB Info 2023-Jun-18 05:24:50] ProgressMeter -  chr7:100991757  2.2
[PB Info 2023-Jun-18 05:24:51] ProgressMeter -  chr8:17642685   2.2
[PB Info 2023-Jun-18 05:24:52] ProgressMeter -  chr9:19064994   2.3
[PB Info 2023-Jun-18 05:24:53] ProgressMeter -  chr9:129001432  2.3
[PB Info 2023-Jun-18 05:24:54] ProgressMeter -  chr10:87076557  2.3
[PB Info 2023-Jun-18 05:24:55] ProgressMeter -  chr11:43492223  2.3
[PB Info 2023-Jun-18 05:24:56] ProgressMeter -  chr11:124105391 2.3
[PB Info 2023-Jun-18 05:24:57] ProgressMeter -  chr12:62575058  2.4
[PB Info 2023-Jun-18 05:24:58] ProgressMeter -  chr13:100262654 2.4
[PB Info 2023-Jun-18 05:24:59] ProgressMeter -  chr14:102015790 2.4
[PB Info 2023-Jun-18 05:25:00] ProgressMeter -  chr15:68714601  2.4
[PB Info 2023-Jun-18 05:25:01] ProgressMeter -  chr16:21687440  2.4
[PB Info 2023-Jun-18 05:25:02] ProgressMeter -  chr17:7833411   2.4
[PB Info 2023-Jun-18 05:25:03] ProgressMeter -  chr17:46330455  2.5
[PB Info 2023-Jun-18 05:25:04] ProgressMeter -  chr18:47023665  2.5
[PB Info 2023-Jun-18 05:25:05] ProgressMeter -  chr19:17338657  2.5
[PB Info 2023-Jun-18 05:25:06] ProgressMeter -  chr19:54099593  2.5
[PB Info 2023-Jun-18 05:25:07] ProgressMeter -  chr20:61416146  2.5
[PB Info 2023-Jun-18 05:25:08] ProgressMeter -  chr22:36421309  2.5
[PB Info 2023-Jun-18 05:25:09] ProgressMeter -  chrX:102318218  2.5
[PB Info 2023-Jun-18 05:25:10] ProgressMeter -  chrEBV:36413    2.6
[PB Info 2023-Jun-18 05:25:11] 3625667 reads are filtered
[PB Info 2023-Jun-18 05:25:11] Time 174.218(768.254) seconds

[PB Info 2023-Jun-18 05:25:11] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:25:11] ||        Program:                                              bqsr        ||
[PB Info 2023-Jun-18 05:25:11] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:25:11] ||        Start Time:                       Sun Jun 18 05:22:17 2023        ||
[PB Info 2023-Jun-18 05:25:11] ||        End Time:                         Sun Jun 18 05:25:11 2023        ||
[PB Info 2023-Jun-18 05:25:11] ||        Total Time:                           2 minutes 54 seconds        ||
[PB Info 2023-Jun-18 05:25:11] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```