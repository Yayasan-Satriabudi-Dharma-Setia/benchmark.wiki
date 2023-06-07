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

# Allignment

```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun fq2bam --ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna --in-fq /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq /mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq --out-bam /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam
```

Output :
```
[Parabricks Options Mesg]: Checking argument compatibility
[Parabricks Options Mesg]: Automatically generating ID prefix
[Parabricks Options Mesg]: Read group created for /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq and
/mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq
[Parabricks Options Mesg]: @RG\tID:SRR24751367.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24751367.1.1
[PB Info 2023-Jun-06 06:20:31] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:20:31] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 06:20:31] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 06:20:31] ||                       GPU-BWA mem, Sorting Phase-I                       ||
[PB Info 2023-Jun-06 06:20:31] ------------------------------------------------------------------------------
[M::bwa_idx_load_from_disk] read 261 ALT contigs
[PB Info 2023-Jun-06 06:21:10] GPU-BWA mem
[PB Info 2023-Jun-06 06:21:10] ProgressMeter    Reads           Base Pairs Aligned
[PB Info 2023-Jun-06 06:21:38] 5000000          500000000
[PB Info 2023-Jun-06 06:22:02] 10000000 1000000000
[PB Info 2023-Jun-06 06:22:26] 15000000 1500000000
[PB Info 2023-Jun-06 06:22:50] 20000000 2000000000
[PB Info 2023-Jun-06 06:23:13] 25000000 2500000000
[PB Info 2023-Jun-06 06:23:38] 30000000 3000000000
[PB Info 2023-Jun-06 06:24:02] 35000000 3500000000
[PB Info 2023-Jun-06 06:24:26] 40000000 4000000000
[PB Info 2023-Jun-06 06:24:50] 45000000 4500000000
[PB Info 2023-Jun-06 06:25:13] 50000000 5000000000
[PB Info 2023-Jun-06 06:25:37] 55000000 5500000000
[PB Info 2023-Jun-06 06:26:01] 60000000 6000000000
[PB Info 2023-Jun-06 06:26:25] 65000000 6500000000
[PB Info 2023-Jun-06 06:26:49] 70000000 7000000000
[PB Info 2023-Jun-06 06:27:12] 75000000 7500000000
[PB Info 2023-Jun-06 06:27:37] 80000000 8000000000
[PB Info 2023-Jun-06 06:28:01] 85000000 8500000000
[PB Info 2023-Jun-06 06:28:26] 90000000 9000000000
[PB Info 2023-Jun-06 06:28:50] 95000000 9500000000
[PB Info 2023-Jun-06 06:29:13] 100000000        10000000000
[PB Info 2023-Jun-06 06:29:38] 105000000        10500000000
[PB Info 2023-Jun-06 06:30:02] 110000000        11000000000
[PB Info 2023-Jun-06 06:30:26] 115000000        11500000000
[PB Info 2023-Jun-06 06:30:51] 120000000        12000000000
[PB Info 2023-Jun-06 06:31:14] 125000000        12500000000
[PB Info 2023-Jun-06 06:31:38] 130000000        13000000000
[PB Info 2023-Jun-06 06:32:02] 135000000        13500000000
[PB Info 2023-Jun-06 06:32:26] 140000000        14000000000
[PB Info 2023-Jun-06 06:32:51] 145000000        14500000000
[PB Info 2023-Jun-06 06:33:15] 150000000        15000000000
[PB Info 2023-Jun-06 06:33:39] 155000000        15500000000
[PB Info 2023-Jun-06 06:33:57]
GPU-BWA Mem time: 767.301701 seconds
[PB Info 2023-Jun-06 06:33:57] GPU-BWA Mem is finished.


[main] CMD: /usr/local/parabricks/binaries//bin/bwa mem -Z ./pbOpts.txt /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna /mnt/disksample/sample/test/wholeexome/SRR24751367_1.fastq /mnt/disksample/sample/test/wholeexome/SRR24751367_2.fastq @RG\tID:SRR24751367.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR24751367.1.1
[main] Real time: 806.370 sec; CPU: 12206.731 sec
[PB Info 2023-Jun-06 06:33:57] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:33:57] ||        Program:                      GPU-BWA mem, Sorting Phase-I        ||
[PB Info 2023-Jun-06 06:33:57] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 06:33:57] ||        Start Time:                       Tue Jun  6 06:20:31 2023        ||
[PB Info 2023-Jun-06 06:33:57] ||        End Time:                         Tue Jun  6 06:33:57 2023        ||
[PB Info 2023-Jun-06 06:33:57] ||        Total Time:                          13 minutes 26 seconds        ||
[PB Info 2023-Jun-06 06:33:57] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:00] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:00] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 06:34:00] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 06:34:00] ||                             Sorting Phase-II                             ||
[PB Info 2023-Jun-06 06:34:00] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:00] progressMeter - Percentage
[PB Info 2023-Jun-06 06:34:00] 0.0       0.00 GB
[PB Info 2023-Jun-06 06:34:10] 42.6      0.00 GB
[PB Info 2023-Jun-06 06:34:20] 80.9      0.00 GB
[PB Info 2023-Jun-06 06:34:30] Sorting and Marking: 30.003 seconds
[PB Info 2023-Jun-06 06:34:30] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:30] ||        Program:                                  Sorting Phase-II        ||
[PB Info 2023-Jun-06 06:34:30] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 06:34:30] ||        Start Time:                       Tue Jun  6 06:34:00 2023        ||
[PB Info 2023-Jun-06 06:34:30] ||        End Time:                         Tue Jun  6 06:34:30 2023        ||
[PB Info 2023-Jun-06 06:34:30] ||        Total Time:                                     30 seconds        ||
[PB Info 2023-Jun-06 06:34:30] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:30] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:30] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 06:34:30] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 06:34:30] ||                         Marking Duplicates, BQSR                         ||
[PB Info 2023-Jun-06 06:34:30] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:34:30] progressMeter -  Percentage
[PB Info 2023-Jun-06 06:34:40] 7.0       19.74 GB
[PB Info 2023-Jun-06 06:34:50] 16.4      38.39 GB
[PB Info 2023-Jun-06 06:35:00] 29.2      37.23 GB
[PB Info 2023-Jun-06 06:35:10] 40.5      31.60 GB
[PB Info 2023-Jun-06 06:35:20] 51.6      26.00 GB
[PB Info 2023-Jun-06 06:35:30] 60.9      20.43 GB
[PB Info 2023-Jun-06 06:35:40] 72.8      14.88 GB
[PB Info 2023-Jun-06 06:35:50] 78.8      9.34 GB
[PB Info 2023-Jun-06 06:36:00] 87.2      3.81 GB
[PB Info 2023-Jun-06 06:36:10] 100.0     0.00 GB
[PB Info 2023-Jun-06 06:36:11] BQSR and writing final BAM:  100.035 seconds
[PB Info 2023-Jun-06 06:36:11] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:36:11] ||        Program:                          Marking Duplicates, BQSR        ||
[PB Info 2023-Jun-06 06:36:11] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 06:36:11] ||        Start Time:                       Tue Jun  6 06:34:30 2023        ||
[PB Info 2023-Jun-06 06:36:11] ||        End Time:                         Tue Jun  6 06:36:11 2023        ||
[PB Info 2023-Jun-06 06:36:11] ||        Total Time:                            1 minute 41 seconds        ||
[PB Info 2023-Jun-06 06:36:11] ------------------------------------------------------------------------------

Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```


# Variant Calling
```
docker run --gpus all --rm -v /mnt/disksample:/mnt/disksample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun haplotypecaller --ref /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna --in-bam /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam --out-variants /mnt/disksample/sample/test/wholeexome/SRR24751367_variants.vcf
```

Outoput : 
```
[PB Info 2023-Jun-06 06:38:41] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:38:41] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Jun-06 06:38:41] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Jun-06 06:38:41] ||                         GPU-GATK4 HaplotypeCaller                        ||
[PB Info 2023-Jun-06 06:38:41] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:39:12] 0 /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam/mnt/disksample/sample/test/wholeexome/SRR24751367_variants.vcf
[PB Info 2023-Jun-06 06:39:12] ProgressMeter -  Current-Locus   Elapsed-Minutes Regions-Processed       Regions/Minute
[PB Info 2023-Jun-06 06:39:22] chr1:62260801    0.2     313845  1883070
[PB Info 2023-Jun-06 06:39:32] chr1:181084801   0.3     743413  2230239
[PB Info 2023-Jun-06 06:39:42] chr2:37267201    0.5     1185968 2371936
[PB Info 2023-Jun-06 06:39:52] chr2:152131201   0.7     1671532 2507296
[PB Info 2023-Jun-06 06:40:02] chr3:15494401    0.8     2127584 2553099
[PB Info 2023-Jun-06 06:40:12] chr3:123302401   1.0     2562923 2562923
[PB Info 2023-Jun-06 06:40:22] chr4:38985601    1.2     3035772 2602088
[PB Info 2023-Jun-06 06:40:32] chr4:164875201   1.3     3583066 2687298
[PB Info 2023-Jun-06 06:40:42] chr5:109334401   1.5     4138143 2758761
[PB Info 2023-Jun-06 06:40:52] chr6:31147201    1.7     4551196 2730717
[PB Info 2023-Jun-06 06:41:02] chr6:134966401   1.8     5017893 2737032
[PB Info 2023-Jun-06 06:41:12] chr7:79003201    2.0     5502116 2751057
[PB Info 2023-Jun-06 06:41:22] chr8:16992001    2.2     5901920 2723963
[PB Info 2023-Jun-06 06:41:32] chr9:2817601     2.3     6460279 2768690
[PB Info 2023-Jun-06 06:41:42] chr9:136507201   2.5     6907563 2763025
[PB Info 2023-Jun-06 06:41:52] chr10:105748801  2.7     7399596 2774848
[PB Info 2023-Jun-06 06:42:02] chr11:64876801   2.8     7768003 2741648
[PB Info 2023-Jun-06 06:42:12] chr12:27643201   3.0     8198850 2732949
[PB Info 2023-Jun-06 06:42:22] chr12:128544001  3.2     8629639 2725149
[PB Info 2023-Jun-06 06:42:32] chr14:35745601   3.3     9159527 2747857
[PB Info 2023-Jun-06 06:42:42] chr15:50644801   3.5     9582509 2737859
[PB Info 2023-Jun-06 06:42:52] chr16:46387201   3.7     9962788 2717124
[PB Info 2023-Jun-06 06:43:02] chr17:28852801   3.8     10267596        2678502
[PB Info 2023-Jun-06 06:43:12] chr18:20952001   4.0     10572864        2643215
[PB Info 2023-Jun-06 06:43:22] chr19:36072001   4.2     10980822        2635397
[PB Info 2023-Jun-06 06:43:32] chr20:47640001   4.3     11294924        2606520
[PB Info 2023-Jun-06 06:43:42] chr22:46910401   4.5     11667474        2592772
[PB Info 2023-Jun-06 06:43:52] chrY:26433601    4.7     12277182        2630824
[PB Info 2023-Jun-06 06:44:02] Total time taken: 290.442307
[PB Info 2023-Jun-06 06:44:02] ------------------------------------------------------------------------------
[PB Info 2023-Jun-06 06:44:02] ||        Program:                         GPU-GATK4 HaplotypeCaller        ||
[PB Info 2023-Jun-06 06:44:02] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Jun-06 06:44:02] ||        Start Time:                       Tue Jun  6 06:38:41 2023        ||
[PB Info 2023-Jun-06 06:44:02] ||        End Time:                         Tue Jun  6 06:44:02 2023        ||
[PB Info 2023-Jun-06 06:44:02] ||        Total Time:                           5 minutes 21 seconds        ||
[PB Info 2023-Jun-06 06:44:02] ------------------------------------------------------------------------------
/usr/local/parabricks/binaries//bin/htvc /mnt/disksample/sample/GCA_000001405.15_GRCh38_full_analysis_set.fna /mnt/disksample/sample/test/wholeexome/SRR24751367_fq2bam_output.bam 1 -o /mnt/disksample/sample/test/wholeexome/SRR24751367_variants.vcf -nt 5
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```

## List File
```
total 62G
-rw-r--r-- 1 root root  24G Jun  5 17:57 SRR24751367_1.fastq
-rw-r--r-- 1 root root  24G Jun  5 18:03 SRR24751367_2.fastq
-rw-r--r-- 1 root root  14G Jun  6 14:36 SRR24751367_fq2bam_output.bam
-rw-r--r-- 1 root root 6.4M Jun  6 14:36 SRR24751367_fq2bam_output.bam.bai
-rw-r--r-- 1 root root  11K Jun  6 14:36 SRR24751367_fq2bam_output_chrs.txt
-rw-r--r-- 1 root root  51M Jun  6 14:44 SRR24751367_variants.vcf
```

