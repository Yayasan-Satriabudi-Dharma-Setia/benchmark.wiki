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


# Spesifikasi Server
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

# Apply BQSQ Normal Sample
```
docker run --rm --gpus all -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun applybqsr \
--ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-bam /mnt/disksample/sample/test/mutec/normal.bam \
--in-recal-file /mnt/disksample/sample/test/mutec/normal.bqsr.table \
--out-bam /mnt/disksample/sample/test/mutec/normal.abqsr.bam
```

Output :
```
[PB Info 2023-Jun-18 05:25:22] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:25:22] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:25:22] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:25:22] ||                                 applybqsr                                ||
[PB Info 2023-Jun-18 05:25:22] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:25:22] ProgressMeter -  Current-Locus   Elapsed-Minutes

[PB Info 2023-Jun-18 05:25:23] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:25:24] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:25:25] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:25:26] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:25:27] ProgressMeter -  chr1:6210872    0.1
[PB Info 2023-Jun-18 05:25:28] ProgressMeter -  chr1:37943704   0.1
[PB Info 2023-Jun-18 05:25:29] ProgressMeter -  chr1:117950155  0.1
[PB Info 2023-Jun-18 05:25:30] ProgressMeter -  chr1:166166127  0.1
[PB Info 2023-Jun-18 05:25:31] ProgressMeter -  chr1:206868520  0.1
[PB Info 2023-Jun-18 05:25:32] ProgressMeter -  chr2:27098020   0.2
[PB Info 2023-Jun-18 05:25:33] ProgressMeter -  chr2:71434640   0.2
[PB Info 2023-Jun-18 05:25:34] ProgressMeter -  chr2:109347178  0.2
[PB Info 2023-Jun-18 05:25:35] ProgressMeter -  chr2:165949484  0.2
[PB Info 2023-Jun-18 05:25:36] ProgressMeter -  chr2:208031592  0.2
[PB Info 2023-Jun-18 05:25:37] ProgressMeter -  chr3:6673601    0.2
[PB Info 2023-Jun-18 05:25:38] ProgressMeter -  chr3:50279063   0.3
[PB Info 2023-Jun-18 05:25:39] ProgressMeter -  chr3:125385845  0.3
[PB Info 2023-Jun-18 05:25:40] ProgressMeter -  chr3:189207464  0.3
[PB Info 2023-Jun-18 05:25:41] ProgressMeter -  chr4:76213371   0.3
[PB Info 2023-Jun-18 05:25:42] ProgressMeter -  chr5:17593916   0.3
[PB Info 2023-Jun-18 05:25:43] ProgressMeter -  chr5:121852604  0.3
[PB Info 2023-Jun-18 05:25:44] ProgressMeter -  chr5:176654783  0.4
[PB Info 2023-Jun-18 05:25:45] ProgressMeter -  chr6:30690650   0.4
[PB Info 2023-Jun-18 05:25:46] ProgressMeter -  chr6:41035114   0.4
[PB Info 2023-Jun-18 05:25:47] ProgressMeter -  chr6:129157472  0.4
[PB Info 2023-Jun-18 05:25:48] ProgressMeter -  chr7:5607537    0.4
[PB Info 2023-Jun-18 05:25:49] ProgressMeter -  chr7:48007173   0.5
[PB Info 2023-Jun-18 05:25:50] ProgressMeter -  chr7:92577239   0.5
[PB Info 2023-Jun-18 05:25:51] ProgressMeter -  chr7:107998406  0.5
[PB Info 2023-Jun-18 05:25:52] ProgressMeter -  chr7:144129467  0.5
[PB Info 2023-Jun-18 05:25:53] ProgressMeter -  chr8:73092770   0.5
[PB Info 2023-Jun-18 05:25:54] ProgressMeter -  chr9:34241997   0.5
[PB Info 2023-Jun-18 05:25:55] ProgressMeter -  chr9:130835608  0.6
[PB Info 2023-Jun-18 05:25:56] ProgressMeter -  chr10:87060912  0.6
[PB Info 2023-Jun-18 05:25:57] ProgressMeter -  chr11:6611453   0.6
[PB Info 2023-Jun-18 05:25:58] ProgressMeter -  chr11:66744797  0.6
[PB Info 2023-Jun-18 05:25:59] ProgressMeter -  chr12:2979592   0.6
[PB Info 2023-Jun-18 05:26:00] ProgressMeter -  chr12:70430246  0.6
[PB Info 2023-Jun-18 05:26:01] ProgressMeter -  chr13:32257854  0.7
[PB Info 2023-Jun-18 05:26:02] ProgressMeter -  chr14:24334447  0.7
[PB Info 2023-Jun-18 05:26:03] ProgressMeter -  chr15:50945644  0.7
[PB Info 2023-Jun-18 05:26:04] ProgressMeter -  chr16:5091733   0.7
[PB Info 2023-Jun-18 05:26:05] ProgressMeter -  chr16:66948592  0.7
[PB Info 2023-Jun-18 05:26:06] ProgressMeter -  chr17:16138088  0.7
[PB Info 2023-Jun-18 05:26:07] ProgressMeter -  chr17:42850184  0.8
[PB Info 2023-Jun-18 05:26:08] ProgressMeter -  chr17:80429827  0.8
[PB Info 2023-Jun-18 05:26:09] ProgressMeter -  chr19:13889297  0.8
[PB Info 2023-Jun-18 05:26:10] ProgressMeter -  chr19:41410673  0.8
[PB Info 2023-Jun-18 05:26:11] ProgressMeter -  chr19:54312110  0.8
[PB Info 2023-Jun-18 05:26:12] ProgressMeter -  chr20:31477860  0.8
[PB Info 2023-Jun-18 05:26:13] ProgressMeter -  chr20:63735357  0.8
[PB Info 2023-Jun-18 05:26:14] ProgressMeter -  chr22:43833600  0.9
[PB Info 2023-Jun-18 05:26:15] ProgressMeter -  chrX:53085236   0.9
[PB Info 2023-Jun-18 05:26:16] ProgressMeter -  chrX:120950031  0.9
[PB Info 2023-Jun-18 05:26:17] ProgressMeter -  Unmapped:0      0.9
[PB Info 2023-Jun-18 05:26:18] Time 56.147(444.262) seconds
[PB Info 2023-Jun-18 05:26:18] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:26:18] ||        Program:                                         applybqsr        ||
[PB Info 2023-Jun-18 05:26:18] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:26:18] ||        Start Time:                       Sun Jun 18 05:25:22 2023        ||
[PB Info 2023-Jun-18 05:26:18] ||        End Time:                         Sun Jun 18 05:26:18 2023        ||
[PB Info 2023-Jun-18 05:26:18] ||        Total Time:                                     56 seconds        ||
[PB Info 2023-Jun-18 05:26:18] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

# Apply BQSQ Tumor Sample
```
docker run --rm --gpus all -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun applybqsr \
--ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-bam /mnt/disksample/sample/test/mutec/tumor.bam \
--in-recal-file /mnt/disksample/sample/test/mutec/tumor.bqsr.table \
--out-bam /mnt/disksample/sample/test/mutec/tumor.abqsr.bam
```

Output :
```
[PB Info 2023-Jun-18 05:26:29] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:26:29] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:26:29] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:26:29] ||                                 applybqsr                                ||
[PB Info 2023-Jun-18 05:26:29] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:26:29] ProgressMeter -  Current-Locus   Elapsed-Minutes

[PB Info 2023-Jun-18 05:26:30] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:26:31] ProgressMeter -  :0      0.0
[PB Info 2023-Jun-18 05:26:32] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:26:33] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:26:34] ProgressMeter -  :0      0.1
[PB Info 2023-Jun-18 05:26:35] ProgressMeter -  chr1:19081306   0.1
[PB Info 2023-Jun-18 05:26:36] ProgressMeter -  chr1:76868537   0.1
[PB Info 2023-Jun-18 05:26:37] ProgressMeter -  chr1:150950847  0.1
[PB Info 2023-Jun-18 05:26:38] ProgressMeter -  chr1:160087397  0.1
[PB Info 2023-Jun-18 05:26:39] ProgressMeter -  chr1:178466056  0.2
[PB Info 2023-Jun-18 05:26:40] ProgressMeter -  chr1:211369490  0.2
[PB Info 2023-Jun-18 05:26:41] ProgressMeter -  chr1:246860907  0.2
[PB Info 2023-Jun-18 05:26:42] ProgressMeter -  chr2:32916443   0.2
[PB Info 2023-Jun-18 05:26:43] ProgressMeter -  chr2:85608974   0.2
[PB Info 2023-Jun-18 05:26:44] ProgressMeter -  chr2:119230972  0.2
[PB Info 2023-Jun-18 05:26:45] ProgressMeter -  chr2:176171471  0.3
[PB Info 2023-Jun-18 05:26:46] ProgressMeter -  chr2:219031384  0.3
[PB Info 2023-Jun-18 05:26:47] ProgressMeter -  chr3:28492018   0.3
[PB Info 2023-Jun-18 05:26:48] ProgressMeter -  chr3:51381517   0.3
[PB Info 2023-Jun-18 05:26:49] ProgressMeter -  chr3:120795892  0.3
[PB Info 2023-Jun-18 05:26:50] ProgressMeter -  chr3:190408108  0.3
[PB Info 2023-Jun-18 05:26:51] ProgressMeter -  chr4:76104083   0.4
[PB Info 2023-Jun-18 05:26:52] ProgressMeter -  chr4:176195661  0.4
[PB Info 2023-Jun-18 05:26:53] ProgressMeter -  chr5:56856542   0.4
[PB Info 2023-Jun-18 05:26:54] ProgressMeter -  chr5:141137121  0.4
[PB Info 2023-Jun-18 05:26:55] ProgressMeter -  chr5:181114350  0.4
[PB Info 2023-Jun-18 05:26:56] ProgressMeter -  chr6:31531114   0.5
[PB Info 2023-Jun-18 05:26:57] ProgressMeter -  chr6:42666153   0.5
[PB Info 2023-Jun-18 05:26:58] ProgressMeter -  chr6:142169610  0.5
[PB Info 2023-Jun-18 05:26:59] ProgressMeter -  chr7:5216674    0.5
[PB Info 2023-Jun-18 05:27:00] ProgressMeter -  chr7:43938378   0.5
[PB Info 2023-Jun-18 05:27:01] ProgressMeter -  chr7:74056545   0.5
[PB Info 2023-Jun-18 05:27:02] ProgressMeter -  chr7:100214003  0.6
[PB Info 2023-Jun-18 05:27:03] ProgressMeter -  chr7:128339111  0.6
[PB Info 2023-Jun-18 05:27:04] ProgressMeter -  chr8:213439     0.6
[PB Info 2023-Jun-18 05:27:05] ProgressMeter -  chr8:138250793  0.6
[PB Info 2023-Jun-18 05:27:06] ProgressMeter -  chr9:65737638   0.6
[PB Info 2023-Jun-18 05:27:07] ProgressMeter -  chr9:127890528  0.6
[PB Info 2023-Jun-18 05:27:08] ProgressMeter -  chr10:34378001  0.7
[PB Info 2023-Jun-18 05:27:09] ProgressMeter -  chr10:133750001 0.7
[PB Info 2023-Jun-18 05:27:10] ProgressMeter -  chr11:72221476  0.7
[PB Info 2023-Jun-18 05:27:11] ProgressMeter -  chr12:6597904   0.7
[PB Info 2023-Jun-18 05:27:12] ProgressMeter -  chr12:57190782  0.7
[PB Info 2023-Jun-18 05:27:13] ProgressMeter -  chr13:24540707  0.7
[PB Info 2023-Jun-18 05:27:14] ProgressMeter -  chr14:61767137  0.8
[PB Info 2023-Jun-18 05:27:15] ProgressMeter -  chr15:40296182  0.8
[PB Info 2023-Jun-18 05:27:16] ProgressMeter -  chr15:85579513  0.8
[PB Info 2023-Jun-18 05:27:17] ProgressMeter -  chr16:21950043  0.8
[PB Info 2023-Jun-18 05:27:18] ProgressMeter -  chr17:1485684   0.8
[PB Info 2023-Jun-18 05:27:19] ProgressMeter -  chr17:37388761  0.8
[PB Info 2023-Jun-18 05:27:20] ProgressMeter -  chr17:64213603  0.8
[PB Info 2023-Jun-18 05:27:21] ProgressMeter -  chr19:746435    0.9
[PB Info 2023-Jun-18 05:27:22] ProgressMeter -  chr19:17517992  0.9
[PB Info 2023-Jun-18 05:27:23] ProgressMeter -  chr19:53882480  0.9
[PB Info 2023-Jun-18 05:27:24] ProgressMeter -  chr20:47622216  0.9
[PB Info 2023-Jun-18 05:27:25] ProgressMeter -  chr22:30607104  0.9
[PB Info 2023-Jun-18 05:27:26] ProgressMeter -  chrX:74742220   0.9
[PB Info 2023-Jun-18 05:27:27] ProgressMeter -  chr6_GL000255v2_alt:2281139     1.0
[PB Info 2023-Jun-18 05:27:28] Time 59.159(468.873) seconds
[PB Info 2023-Jun-18 05:27:28] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:27:28] ||        Program:                                         applybqsr        ||
[PB Info 2023-Jun-18 05:27:28] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:27:28] ||        Start Time:                       Sun Jun 18 05:26:29 2023        ||
[PB Info 2023-Jun-18 05:27:28] ||        End Time:                         Sun Jun 18 05:27:28 2023        ||
[PB Info 2023-Jun-18 05:27:28] ||        Total Time:                                     59 seconds        ||
[PB Info 2023-Jun-18 05:27:28] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

# Rename sample normal name
```
gatk AddOrReplaceReadGroups \
       I=normal.abqsr.bam \
       O=rename.normal.abqsr.bam \
       RGID=4 \
       RGLB=lib1 \
       RGPL=ILLUMINA \
       RGPU=unit1 \
       RGSM=normal
```

Output :
```
Using GATK jar /opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar
Running:
    java -Dsamjdk.use_async_io_read_samtools=false -Dsamjdk.use_async_io_write_samtools=true -Dsamjdk.use_async_io_write_tribble=false -Dsamjdk.compression_level=2 -jar /opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar AddOrReplaceReadGroups I=normal.abqsr.bam O=rename.normal.abqsr.bam RGID=4 RGLB=lib1 RGPL=ILLUMINA RGPU=unit1 RGSM=normal
INFO    2023-06-18 13:27:32     AddOrReplaceReadGroups

********** NOTE: Picard's command line syntax is changing.
**********
********** For more information, please see:
**********
https://github.com/broadinstitute/picard/wiki/Command-Line-Syntax-Transition-For-Users-(Pre-Transition)
**********
********** The command line looks like this in the new syntax:
**********
**********    AddOrReplaceReadGroups -I normal.abqsr.bam -O rename.normal.abqsr.bam -RGID 4 -RGLB lib1 -RGPL ILLUMINA -RGPU unit1 -RGSM normal
**********


13:27:32.077 INFO  NativeLibraryLoader - Loading libgkl_compression.so from jar:file:/opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar!/com/intel/gkl/native/libgkl_compression.so
[Sun Jun 18 13:27:32 CST 2023] AddOrReplaceReadGroups INPUT=normal.abqsr.bam OUTPUT=rename.normal.abqsr.bam RGID=4 RGLB=lib1 RGPL=ILLUMINA RGPU=unit1 RGSM=normal    VERBOSITY=INFO QUIET=false VALIDATION_STRINGENCY=STRICT COMPRESSION_LEVEL=2 MAX_RECORDS_IN_RAM=500000 CREATE_INDEX=false CREATE_MD5_FILE=false GA4GH_CLIENT_SECRETS=client_secrets.json USE_JDK_DEFLATER=false USE_JDK_INFLATER=false
[Sun Jun 18 13:27:32 CST 2023] Executing as root@ecs-e621 on Linux 4.15.0-208-generic amd64; OpenJDK 64-Bit Server VM 17.0.7+7-Ubuntu-0ubuntu118.04; Deflater: Intel; Inflater: Intel; Provider GCS is available; Picard version: 4.3.0.0
INFO    2023-06-18 13:27:32     AddOrReplaceReadGroups  Created read-group ID=4 PL=ILLUMINA LB=lib1 SM=normal

INFO    2023-06-18 13:27:35     AddOrReplaceReadGroups  Processed     1,000,000 records.  Elapsed time: 00:00:03s.  Time for last 1,000,000:    3s.  Last read position: chr1:43,553,580
INFO    2023-06-18 13:27:38     AddOrReplaceReadGroups  Processed     2,000,000 records.  Elapsed time: 00:00:06s.  Time for last 1,000,000:    3s.  Last read position: chr1:153,024,045
INFO    2023-06-18 13:27:41     AddOrReplaceReadGroups  Processed     3,000,000 records.  Elapsed time: 00:00:09s.  Time for last 1,000,000:    3s.  Last read position: chr2:3,767,712
INFO    2023-06-18 13:27:44     AddOrReplaceReadGroups  Processed     4,000,000 records.  Elapsed time: 00:00:12s.  Time for last 1,000,000:    3s.  Last read position: chr2:106,436,459
INFO    2023-06-18 13:27:47     AddOrReplaceReadGroups  Processed     5,000,000 records.  Elapsed time: 00:00:15s.  Time for last 1,000,000:    3s.  Last read position: chr2:219,013,252
INFO    2023-06-18 13:27:50     AddOrReplaceReadGroups  Processed     6,000,000 records.  Elapsed time: 00:00:18s.  Time for last 1,000,000:    3s.  Last read position: chr3:52,401,615
INFO    2023-06-18 13:27:54     AddOrReplaceReadGroups  Processed     7,000,000 records.  Elapsed time: 00:00:21s.  Time for last 1,000,000:    3s.  Last read position: chr3:195,769,114
INFO    2023-06-18 13:27:57     AddOrReplaceReadGroups  Processed     8,000,000 records.  Elapsed time: 00:00:24s.  Time for last 1,000,000:    3s.  Last read position: chr5:17,597,423
INFO    2023-06-18 13:28:00     AddOrReplaceReadGroups  Processed     9,000,000 records.  Elapsed time: 00:00:28s.  Time for last 1,000,000:    3s.  Last read position: chr5:178,982,953
INFO    2023-06-18 13:28:03     AddOrReplaceReadGroups  Processed    10,000,000 records.  Elapsed time: 00:00:31s.  Time for last 1,000,000:    3s.  Last read position: chr6:106,308,386
INFO    2023-06-18 13:28:06     AddOrReplaceReadGroups  Processed    11,000,000 records.  Elapsed time: 00:00:34s.  Time for last 1,000,000:    3s.  Last read position: chr7:50,447,069
INFO    2023-06-18 13:28:09     AddOrReplaceReadGroups  Processed    12,000,000 records.  Elapsed time: 00:00:37s.  Time for last 1,000,000:    3s.  Last read position: chr7:129,456,472
INFO    2023-06-18 13:28:13     AddOrReplaceReadGroups  Processed    13,000,000 records.  Elapsed time: 00:00:40s.  Time for last 1,000,000:    3s.  Last read position: chr8:100,225,234
INFO    2023-06-18 13:28:16     AddOrReplaceReadGroups  Processed    14,000,000 records.  Elapsed time: 00:00:44s.  Time for last 1,000,000:    3s.  Last read position: chr9:95,449,178
INFO    2023-06-18 13:28:19     AddOrReplaceReadGroups  Processed    15,000,000 records.  Elapsed time: 00:00:47s.  Time for last 1,000,000:    3s.  Last read position: chr10:43,556,966
INFO    2023-06-18 13:28:22     AddOrReplaceReadGroups  Processed    16,000,000 records.  Elapsed time: 00:00:50s.  Time for last 1,000,000:    3s.  Last read position: chr11:747,449
INFO    2023-06-18 13:28:25     AddOrReplaceReadGroups  Processed    17,000,000 records.  Elapsed time: 00:00:53s.  Time for last 1,000,000:    3s.  Last read position: chr11:73,084,184
INFO    2023-06-18 13:28:28     AddOrReplaceReadGroups  Processed    18,000,000 records.  Elapsed time: 00:00:56s.  Time for last 1,000,000:    3s.  Last read position: chr12:47,798,166
INFO    2023-06-18 13:28:31     AddOrReplaceReadGroups  Processed    19,000,000 records.  Elapsed time: 00:00:59s.  Time for last 1,000,000:    3s.  Last read position: chr12:123,626,395
INFO    2023-06-18 13:28:34     AddOrReplaceReadGroups  Processed    20,000,000 records.  Elapsed time: 00:01:02s.  Time for last 1,000,000:    3s.  Last read position: chr14:38,210,052
INFO    2023-06-18 13:28:38     AddOrReplaceReadGroups  Processed    21,000,000 records.  Elapsed time: 00:01:05s.  Time for last 1,000,000:    3s.  Last read position: chr15:75,266,444
INFO    2023-06-18 13:28:41     AddOrReplaceReadGroups  Processed    22,000,000 records.  Elapsed time: 00:01:08s.  Time for last 1,000,000:    3s.  Last read position: chr16:29,464,103
INFO    2023-06-18 13:28:44     AddOrReplaceReadGroups  Processed    23,000,000 records.  Elapsed time: 00:01:11s.  Time for last 1,000,000:    3s.  Last read position: chr17:7,382,977
INFO    2023-06-18 13:28:47     AddOrReplaceReadGroups  Processed    24,000,000 records.  Elapsed time: 00:01:15s.  Time for last 1,000,000:    3s.  Last read position: chr17:44,006,552
INFO    2023-06-18 13:28:50     AddOrReplaceReadGroups  Processed    25,000,000 records.  Elapsed time: 00:01:18s.  Time for last 1,000,000:    3s.  Last read position: chr17:81,260,266
INFO    2023-06-18 13:28:53     AddOrReplaceReadGroups  Processed    26,000,000 records.  Elapsed time: 00:01:21s.  Time for last 1,000,000:    3s.  Last read position: chr19:13,115,619
INFO    2023-06-18 13:28:56     AddOrReplaceReadGroups  Processed    27,000,000 records.  Elapsed time: 00:01:24s.  Time for last 1,000,000:    3s.  Last read position: chr19:49,023,005
INFO    2023-06-18 13:28:59     AddOrReplaceReadGroups  Processed    28,000,000 records.  Elapsed time: 00:01:27s.  Time for last 1,000,000:    3s.  Last read position: chr20:32,435,317
INFO    2023-06-18 13:29:02     AddOrReplaceReadGroups  Processed    29,000,000 records.  Elapsed time: 00:01:30s.  Time for last 1,000,000:    2s.  Last read position: chr21:15,777,770
INFO    2023-06-18 13:29:05     AddOrReplaceReadGroups  Processed    30,000,000 records.  Elapsed time: 00:01:33s.  Time for last 1,000,000:    3s.  Last read position: chrX:12,674,777
INFO    2023-06-18 13:29:09     AddOrReplaceReadGroups  Processed    31,000,000 records.  Elapsed time: 00:01:36s.  Time for last 1,000,000:    3s.  Last read position: chrX:72,727,956
INFO    2023-06-18 13:29:11     AddOrReplaceReadGroups  Processed    32,000,000 records.  Elapsed time: 00:01:39s.  Time for last 1,000,000:    2s.  Last read position: chrX:154,338,702
[Sun Jun 18 13:29:13 CST 2023] picard.sam.AddOrReplaceReadGroups done. Elapsed time: 1.69 minutes.
Runtime.totalMemory()=629145600
Tool returned:
0
```

# Rename sample tumor name
```	  
gatk AddOrReplaceReadGroups \
       I=tumor.abqsr.bam \
       O=rename.tumor.abqsr.bam \
       RGID=3 \
       RGLB=lib1 \
       RGPL=ILLUMINA \
       RGPU=unit2 \
       RGSM=tumor
```

Output :
```
Using GATK jar /opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar
Running:
    java -Dsamjdk.use_async_io_read_samtools=false -Dsamjdk.use_async_io_write_samtools=true -Dsamjdk.use_async_io_write_tribble=false -Dsamjdk.compression_level=2 -jar /opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar AddOrReplaceReadGroups I=tumor.abqsr.bam O=rename.tumor.abqsr.bam RGID=3 RGLB=lib1 RGPL=ILLUMINA RGPU=unit2 RGSM=tumor
INFO    2023-06-18 13:29:14     AddOrReplaceReadGroups

********** NOTE: Picard's command line syntax is changing.
**********
********** For more information, please see:
**********
https://github.com/broadinstitute/picard/wiki/Command-Line-Syntax-Transition-For-Users-(Pre-Transition)
**********
********** The command line looks like this in the new syntax:
**********
**********    AddOrReplaceReadGroups -I tumor.abqsr.bam -O rename.tumor.abqsr.bam -RGID 3 -RGLB lib1 -RGPL ILLUMINA -RGPU unit2 -RGSM tumor
**********


13:29:14.844 INFO  NativeLibraryLoader - Loading libgkl_compression.so from jar:file:/opt/gatk-4.3.0.0/gatk-package-4.3.0.0-local.jar!/com/intel/gkl/native/libgkl_compression.so
[Sun Jun 18 13:29:14 CST 2023] AddOrReplaceReadGroups INPUT=tumor.abqsr.bam OUTPUT=rename.tumor.abqsr.bam RGID=3 RGLB=lib1 RGPL=ILLUMINA RGPU=unit2 RGSM=tumor    VERBOSITY=INFO QUIET=false VALIDATION_STRINGENCY=STRICT COMPRESSION_LEVEL=2 MAX_RECORDS_IN_RAM=500000 CREATE_INDEX=false CREATE_MD5_FILE=false GA4GH_CLIENT_SECRETS=client_secrets.json USE_JDK_DEFLATER=false USE_JDK_INFLATER=false
[Sun Jun 18 13:29:14 CST 2023] Executing as root@ecs-e621 on Linux 4.15.0-208-generic amd64; OpenJDK 64-Bit Server VM 17.0.7+7-Ubuntu-0ubuntu118.04; Deflater: Intel; Inflater: Intel; Provider GCS is available; Picard version: 4.3.0.0
INFO    2023-06-18 13:29:14     AddOrReplaceReadGroups  Created read-group ID=3 PL=ILLUMINA LB=lib1 SM=tumor

INFO    2023-06-18 13:29:18     AddOrReplaceReadGroups  Processed     1,000,000 records.  Elapsed time: 00:00:03s.  Time for last 1,000,000:    3s.  Last read position: chr1:51,271,117
INFO    2023-06-18 13:29:21     AddOrReplaceReadGroups  Processed     2,000,000 records.  Elapsed time: 00:00:06s.  Time for last 1,000,000:    3s.  Last read position: chr1:152,215,979
INFO    2023-06-18 13:29:24     AddOrReplaceReadGroups  Processed     3,000,000 records.  Elapsed time: 00:00:09s.  Time for last 1,000,000:    2s.  Last read position: chr1:201,649,252
INFO    2023-06-18 13:29:27     AddOrReplaceReadGroups  Processed     4,000,000 records.  Elapsed time: 00:00:12s.  Time for last 1,000,000:    3s.  Last read position: chr2:25,749,912
INFO    2023-06-18 13:29:30     AddOrReplaceReadGroups  Processed     5,000,000 records.  Elapsed time: 00:00:15s.  Time for last 1,000,000:    3s.  Last read position: chr2:110,536,047
INFO    2023-06-18 13:29:33     AddOrReplaceReadGroups  Processed     6,000,000 records.  Elapsed time: 00:00:18s.  Time for last 1,000,000:    3s.  Last read position: chr2:219,164,170
INFO    2023-06-18 13:29:36     AddOrReplaceReadGroups  Processed     7,000,000 records.  Elapsed time: 00:00:21s.  Time for last 1,000,000:    3s.  Last read position: chr3:49,718,790
INFO    2023-06-18 13:29:39     AddOrReplaceReadGroups  Processed     8,000,000 records.  Elapsed time: 00:00:24s.  Time for last 1,000,000:    3s.  Last read position: chr3:172,802,736
INFO    2023-06-18 13:29:42     AddOrReplaceReadGroups  Processed     9,000,000 records.  Elapsed time: 00:00:28s.  Time for last 1,000,000:    3s.  Last read position: chr4:151,577,544
INFO    2023-06-18 13:29:46     AddOrReplaceReadGroups  Processed    10,000,000 records.  Elapsed time: 00:00:31s.  Time for last 1,000,000:    3s.  Last read position: chr5:134,319,373
INFO    2023-06-18 13:29:49     AddOrReplaceReadGroups  Processed    11,000,000 records.  Elapsed time: 00:00:34s.  Time for last 1,000,000:    3s.  Last read position: chr6:31,645,390
INFO    2023-06-18 13:29:52     AddOrReplaceReadGroups  Processed    12,000,000 records.  Elapsed time: 00:00:37s.  Time for last 1,000,000:    3s.  Last read position: chr6:142,772,379
INFO    2023-06-18 13:29:55     AddOrReplaceReadGroups  Processed    13,000,000 records.  Elapsed time: 00:00:40s.  Time for last 1,000,000:    3s.  Last read position: chr7:63,349,413
INFO    2023-06-18 13:29:58     AddOrReplaceReadGroups  Processed    14,000,000 records.  Elapsed time: 00:00:43s.  Time for last 1,000,000:    3s.  Last read position: chr7:130,733,435
INFO    2023-06-18 13:30:01     AddOrReplaceReadGroups  Processed    15,000,000 records.  Elapsed time: 00:00:46s.  Time for last 1,000,000:    3s.  Last read position: chr8:56,166,308
INFO    2023-06-18 13:30:04     AddOrReplaceReadGroups  Processed    16,000,000 records.  Elapsed time: 00:00:49s.  Time for last 1,000,000:    3s.  Last read position: chr9:62,844,875
INFO    2023-06-18 13:30:07     AddOrReplaceReadGroups  Processed    17,000,000 records.  Elapsed time: 00:00:52s.  Time for last 1,000,000:    3s.  Last read position: chr9:136,378,770
INFO    2023-06-18 13:30:10     AddOrReplaceReadGroups  Processed    18,000,000 records.  Elapsed time: 00:00:55s.  Time for last 1,000,000:    3s.  Last read position: chr10:98,251,095
INFO    2023-06-18 13:30:14     AddOrReplaceReadGroups  Processed    19,000,000 records.  Elapsed time: 00:00:59s.  Time for last 1,000,000:    3s.  Last read position: chr11:49,118,911
INFO    2023-06-18 13:30:17     AddOrReplaceReadGroups  Processed    20,000,000 records.  Elapsed time: 00:01:02s.  Time for last 1,000,000:    3s.  Last read position: chr11:125,908,467
INFO    2023-06-18 13:30:20     AddOrReplaceReadGroups  Processed    21,000,000 records.  Elapsed time: 00:01:05s.  Time for last 1,000,000:    3s.  Last read position: chr12:63,600,213
INFO    2023-06-18 13:30:23     AddOrReplaceReadGroups  Processed    22,000,000 records.  Elapsed time: 00:01:08s.  Time for last 1,000,000:    3s.  Last read position: chr13:96,488,145
INFO    2023-06-18 13:30:26     AddOrReplaceReadGroups  Processed    23,000,000 records.  Elapsed time: 00:01:11s.  Time for last 1,000,000:    3s.  Last read position: chr14:104,986,463
INFO    2023-06-18 13:30:29     AddOrReplaceReadGroups  Processed    24,000,000 records.  Elapsed time: 00:01:14s.  Time for last 1,000,000:    3s.  Last read position: chr15:73,927,414
INFO    2023-06-18 13:30:32     AddOrReplaceReadGroups  Processed    25,000,000 records.  Elapsed time: 00:01:17s.  Time for last 1,000,000:    3s.  Last read position: chr16:19,440,250
INFO    2023-06-18 13:30:35     AddOrReplaceReadGroups  Processed    26,000,000 records.  Elapsed time: 00:01:20s.  Time for last 1,000,000:    3s.  Last read position: chr17:4,434,044
INFO    2023-06-18 13:30:38     AddOrReplaceReadGroups  Processed    27,000,000 records.  Elapsed time: 00:01:23s.  Time for last 1,000,000:    3s.  Last read position: chr17:41,423,792
INFO    2023-06-18 13:30:41     AddOrReplaceReadGroups  Processed    28,000,000 records.  Elapsed time: 00:01:27s.  Time for last 1,000,000:    3s.  Last read position: chr18:2,937,710
INFO    2023-06-18 13:30:45     AddOrReplaceReadGroups  Processed    29,000,000 records.  Elapsed time: 00:01:30s.  Time for last 1,000,000:    3s.  Last read position: chr19:9,213,856
INFO    2023-06-18 13:30:48     AddOrReplaceReadGroups  Processed    30,000,000 records.  Elapsed time: 00:01:33s.  Time for last 1,000,000:    3s.  Last read position: chr19:45,672,746
INFO    2023-06-18 13:30:51     AddOrReplaceReadGroups  Processed    31,000,000 records.  Elapsed time: 00:01:36s.  Time for last 1,000,000:    3s.  Last read position: chr20:37,199,108
INFO    2023-06-18 13:30:54     AddOrReplaceReadGroups  Processed    32,000,000 records.  Elapsed time: 00:01:39s.  Time for last 1,000,000:    3s.  Last read position: chr22:19,221,317
INFO    2023-06-18 13:30:57     AddOrReplaceReadGroups  Processed    33,000,000 records.  Elapsed time: 00:01:42s.  Time for last 1,000,000:    3s.  Last read position: chrX:52,630,304
INFO    2023-06-18 13:31:00     AddOrReplaceReadGroups  Processed    34,000,000 records.  Elapsed time: 00:01:45s.  Time for last 1,000,000:    3s.  Last read position: chrUn_GL000213v1:139,135
[Sun Jun 18 13:31:03 CST 2023] picard.sam.AddOrReplaceReadGroups done. Elapsed time: 1.81 minutes.
Runtime.totalMemory()=629145600
Tool returned:
0
```
	   
# MutectCaller
```
docker run --rm --gpus all -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun mutectcaller \
--ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--tumor-name tumor \
--in-tumor-bam /mnt/disksample/sample/test/mutec/rename.tumor.abqsr.bam \
--in-normal-bam /mnt/disksample/sample/test/mutec/rename.normal.abqsr.bam \
--normal-name normal \
--out-vcf /mnt/disksample/sample/test/mutec/mutec_variants.vcf
```

Output :
```
[PB Info 2023-Jun-18 05:31:12] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:31:12] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-18 05:31:12] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-18 05:31:12] ||                             GPU-GATK4 mutect                             ||
[PB Info 2023-Jun-18 05:31:12] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:31:38] ProgressMeter -  Current-Locus   Elapsed-Minutes Regions-Processed       Regions/Minute
[PB Info 2023-Jun-18 05:31:48] chr1:19003131    0.2     72359   434154
[PB Info 2023-Jun-18 05:31:58] chr1:44150172    0.3     172391  517173
[PB Info 2023-Jun-18 05:32:08] chr1:93273436    0.5     329909  659818
[PB Info 2023-Jun-18 05:32:18] chr1:151742191   0.7     452370  678555
[PB Info 2023-Jun-18 05:32:28] chr1:179275016   0.8     555045  666054
[PB Info 2023-Jun-18 05:32:38] chr1:225388524   1.0     713309  713309
[PB Info 2023-Jun-18 05:32:48] chr2:20846331    1.2     870412  746067
[PB Info 2023-Jun-18 05:32:58] chr2:71687830    1.3     1047353 785515
[PB Info 2023-Jun-18 05:33:08] chr2:117863854   1.5     1189849 793233
[PB Info 2023-Jun-18 05:33:18] chr2:168133483   1.7     1348827 809294
[PB Info 2023-Jun-18 05:33:28] chr2:212895039   1.8     1497448 816790
[PB Info 2023-Jun-18 05:33:38] chr3:12110318    2.0     1642535 821268
[PB Info 2023-Jun-18 05:33:48] chr3:52329534    2.2     1781560 822258
[PB Info 2023-Jun-18 05:33:58] chr3:102119800   2.3     1926639 825702
[PB Info 2023-Jun-18 05:34:08] chr3:158625001   2.5     2106209 842484
[PB Info 2023-Jun-18 05:34:18] chr4:6909200     2.7     2259216 847205
[PB Info 2023-Jun-18 05:34:28] chr4:75768142    2.8     2434011 859063
[PB Info 2023-Jun-18 05:34:38] chr4:133996545   3.0     2600312 866771
[PB Info 2023-Jun-18 05:34:48] chr5:1813165     3.2     2770490 874891
[PB Info 2023-Jun-18 05:34:58] chr5:62990265    3.3     2943679 883104
[PB Info 2023-Jun-18 05:35:08] chr5:126551956   3.5     3121490 891854
[PB Info 2023-Jun-18 05:35:18] chr5:173961001   3.7     3275281 893258
[PB Info 2023-Jun-18 05:35:28] chr6:31401400    3.8     3414946 890855
[PB Info 2023-Jun-18 05:35:38] chr6:64124920    4.0     3521208 880302
[PB Info 2023-Jun-18 05:35:48] chr6:132105567   4.2     3705127 889230
[PB Info 2023-Jun-18 05:35:58] chr7:5467121     4.3     3859900 890746
[PB Info 2023-Jun-18 05:36:08] chr7:45878222    4.5     4005387 890086
[PB Info 2023-Jun-18 05:36:18] chr7:93134102    4.7     4160290 891491
[PB Info 2023-Jun-18 05:36:28] chr7:134255869   4.8     4305783 890852
[PB Info 2023-Jun-18 05:36:38] chr8:18177359    5.0     4457374 891475
[PB Info 2023-Jun-18 05:36:48] chr8:99561586    5.2     4705611 910763
[PB Info 2023-Jun-18 05:36:58] chr9:30034980    5.3     4944995 927186
[PB Info 2023-Jun-18 05:37:08] chr9:114004506   5.5     5161475 938450
[PB Info 2023-Jun-18 05:37:18] chr10:20563056   5.7     5329570 940512
[PB Info 2023-Jun-18 05:37:28] chr10:97612795   5.8     5582806 957052
[PB Info 2023-Jun-18 05:37:38] chr11:18006447   6.0     5770926 961821
[PB Info 2023-Jun-18 05:37:48] chr11:85554901   6.2     5979731 969686
[PB Info 2023-Jun-18 05:37:58] chr12:7281348    6.3     6163431 973173
[PB Info 2023-Jun-18 05:38:08] chr12:67698601   6.5     6356909 977986
[PB Info 2023-Jun-18 05:38:18] chr13:20509588   6.7     6591120 988668
[PB Info 2023-Jun-18 05:38:28] chr13:101347178  6.8     6837535 1.00061e+06
[PB Info 2023-Jun-18 05:38:38] chr14:80358931   7.0     7070056 1.01001e+06
[PB Info 2023-Jun-18 05:38:48] chr15:48868472   7.2     7252027 1.01191e+06
[PB Info 2023-Jun-18 05:38:58] chr15:93834516   7.3     7418874 1.01166e+06
[PB Info 2023-Jun-18 05:39:08] chr16:50529377   7.5     7589820 1.01198e+06
[PB Info 2023-Jun-18 05:39:18] chr17:10675020   7.7     7769769 1.01345e+06
[PB Info 2023-Jun-18 05:39:28] chr17:51436654   7.8     7918768 1.01091e+06
[PB Info 2023-Jun-18 05:39:38] chr18:9410794    8.0     8072760 1.0091e+06
[PB Info 2023-Jun-18 05:39:48] chr19:3998327    8.2     8281097 1.01401e+06
[PB Info 2023-Jun-18 05:39:58] chr19:41942131   8.3     8425823 1.0111e+06
[PB Info 2023-Jun-18 05:40:08] chr20:21891337   8.5     8577364 1.0091e+06
[PB Info 2023-Jun-18 05:40:18] chr21:13244120   8.7     8742391 1.00874e+06
[PB Info 2023-Jun-18 05:40:28] chr22:30513384   8.8     8912589 1.00897e+06
[PB Info 2023-Jun-18 05:40:38] chrX:38644545    9.0     9119423 1.01327e+06
[PB Info 2023-Jun-18 05:40:48] chrX:114110329   9.2     9344433 1.01939e+06
[PB Info 2023-Jun-18 05:40:58] chrUn_KI270742v1:110392  9.3     9505054 1.0184e+06
[PB Info 2023-Jun-18 05:41:08] Total time taken: 570.665228
[PB Info 2023-Jun-18 05:41:09] ------------------------------------------------------------------------------
[PB Info 2023-Jun-18 05:41:09] ||        Program:                                  GPU-GATK4 mutect        ||
[PB Info 2023-Jun-18 05:41:09] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-18 05:41:09] ||        Start Time:                       Sun Jun 18 05:31:12 2023        ||
[PB Info 2023-Jun-18 05:41:09] ||        End Time:                         Sun Jun 18 05:41:09 2023        ||
[PB Info 2023-Jun-18 05:41:09] ||        Total Time:                           9 minutes 57 seconds        ||
[PB Info 2023-Jun-18 05:41:09] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```