
Platinum Genomes
https://hgdownload.soe.ucsc.edu/gbdb/hg38/platinumGenomes/

Sample
https://ftp.ncbi.nlm.nih.gov/1000genomes/ftp/phase3/data/NA12878/sequence_read/SRR622461_1.filt.fastq.gz
https://ftp.ncbi.nlm.nih.gov/1000genomes/ftp/phase3/data/NA12878/sequence_read/SRR622461_2.filt.fastq.gz

# Huawei Server
## CPU Base
### Spesification

## GPU Base
### Spesification
```
GPU-accelerated p3s	p3s.8xlarge.8
32 vCPUs
256 GiB
Intel Cascade Lake 3.0GHz	
15 / 25 Gbit/s	3,500,000 PPS
GPU: 4 * NVIDIA A100 40GB PCIE
```
## Running Test
### Alignment
<details>
  <summary>Script</summary>
  
  ```bash
docker run --gpus all --rm -v /home/sample:/home/sample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun fq2bam \
--ref /home/sample/ref/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-fq /home/sample/SRR622461_1.filt.fastq.gz /home/sample/SRR622461_2.filt.fastq.gz \
--out-bam /home/sample/clara/SRR622461.bam
  ```
</details>

<details>
	<summary>Output</summary>
	
  ```
[Parabricks Options Mesg]: Checking argument compatibility
[Parabricks Options Mesg]: Automatically generating ID prefix
[Parabricks Options Mesg]: Read group created for /home/sample/SRR622461_1.filt.fastq.gz and
/home/sample/SRR622461_2.filt.fastq.gz
[Parabricks Options Mesg]: @RG\tID:SRR622461.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR622461.1.1
[PB Info 2023-Aug-15 13:57:32] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 13:57:32] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Aug-15 13:57:32] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Aug-15 13:57:32] ||                       GPU-BWA mem, Sorting Phase-I                       ||
[PB Info 2023-Aug-15 13:57:32] ------------------------------------------------------------------------------
[M::bwa_idx_load_from_disk] read 261 ALT contigs
[PB Info 2023-Aug-15 14:00:06] GPU-BWA mem
[PB Info 2023-Aug-15 14:00:06] ProgressMeter    Reads           Base Pairs Aligned
[PB Info 2023-Aug-15 14:00:24] 5049510          540000000
[PB Info 2023-Aug-15 14:00:37] 10099020 1070000000
[PB Info 2023-Aug-15 14:00:49] 15148530 1530000000
[PB Info 2023-Aug-15 14:01:01] 20198040 2090000000
[PB Info 2023-Aug-15 14:01:12] 25247550 2530000000
[PB Info 2023-Aug-15 14:01:23] 30297060 3040000000
[PB Info 2023-Aug-15 14:01:35] 35346570 3590000000
[PB Info 2023-Aug-15 14:01:46] 40396080 4100000000
[PB Info 2023-Aug-15 14:01:59] 45445590 4590000000
[PB Info 2023-Aug-15 14:02:11] 50495100 5150000000
[PB Info 2023-Aug-15 14:02:25] 55544610 5590000000
[PB Info 2023-Aug-15 14:02:37] 60594120 6140000000
[PB Info 2023-Aug-15 14:02:51] 65643630 6710000000
[PB Info 2023-Aug-15 14:03:04] 70693140 7140000000
[PB Info 2023-Aug-15 14:03:17] 75742650 7700000000
[PB Info 2023-Aug-15 14:03:29] [M::runCPUThreads] read 99010 sequences (10000010 bp)...
[PB Info 2023-Aug-15 14:03:31] 80792160 8190000000
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (2, 24989, 1, 1)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (361, 386, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (281, 481)
[M::mem_pestat] mean and std.dev: (380.06, 29.79)
[M::mem_pestat] low and high boundaries for proper pairs: (241, 521)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:03:45] [M::mem_process_seqs_cpp] Processed 99010 reads in 526.193 CPU sec, 16.464 real sec
[PB Info 2023-Aug-15 14:03:45] [M::runCPUThreads] read 99010 sequences (20000020 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 43802, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (361, 386, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (281, 481)
[M::mem_pestat] mean and std.dev: (380.11, 29.73)
[M::mem_pestat] low and high boundaries for proper pairs: (241, 521)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:03:48] [M::mem_process_seqs_cpp] Processed 99010 reads in 66.754 CPU sec, 2.085 real sec
[PB Info 2023-Aug-15 14:03:48] [M::runCPUThreads] read 99010 sequences (30000030 bp)...
[PB Info 2023-Aug-15 14:03:50] 85841670 8610000000
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 11527, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 388, 403)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (280, 485)
[M::mem_pestat] mean and std.dev: (381.65, 30.56)
[M::mem_pestat] low and high boundaries for proper pairs: (239, 526)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:04:12] 90891180 9150000000
[PB Info 2023-Aug-15 14:04:16] [M::mem_process_seqs_cpp] Processed 99010 reads in 916.442 CPU sec, 28.659 real sec
[PB Info 2023-Aug-15 14:04:25] 95940690 9690000000
[PB Info 2023-Aug-15 14:04:38] 100990200        10220000000
[PB Info 2023-Aug-15 14:04:52] 106039710        10690000000
[PB Info 2023-Aug-15 14:05:06] 111089220        11130000000
[PB Info 2023-Aug-15 14:05:18] 116138730        11690000000
[PB Info 2023-Aug-15 14:05:29] 121188240        12270000000
[PB Info 2023-Aug-15 14:05:42] 126237750        12730000000
[PB Info 2023-Aug-15 14:05:55] 131287260        13250000000
[PB Info 2023-Aug-15 14:06:10] 136336770        13800000000
[PB Info 2023-Aug-15 14:06:23] 141386280        14310000000
[PB Info 2023-Aug-15 14:06:36] 146435790        14790000000
[PB Info 2023-Aug-15 14:06:49] 151485300        15260000000
[PB Info 2023-Aug-15 14:07:01] 156534810        15760000000
[PB Info 2023-Aug-15 14:07:01] [M::runCPUThreads] read 99010 sequences (40000040 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 0, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] skip orientation FR as there are not enough pairs
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:07:24] 161584320        16320000000
[PB Info 2023-Aug-15 14:07:24] [M::mem_process_seqs_cpp] Processed 99010 reads in 737.627 CPU sec, 23.068 real sec
[PB Info 2023-Aug-15 14:07:24] [M::runCPUThreads] read 99010 sequences (50000050 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (1, 21285, 1, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (360, 385, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (278, 483)
[M::mem_pestat] mean and std.dev: (379.38, 30.46)
[M::mem_pestat] low and high boundaries for proper pairs: (237, 524)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:07:44] [M::mem_process_seqs_cpp] Processed 99010 reads in 639.826 CPU sec, 20.007 real sec
[PB Info 2023-Aug-15 14:07:44] [M::runCPUThreads] read 99010 sequences (60000060 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (2, 20004, 1, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 387, 402)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (282, 482)
[M::mem_pestat] mean and std.dev: (381.03, 29.87)
[M::mem_pestat] low and high boundaries for proper pairs: (242, 522)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:08:03] 166633830        16910000000
[PB Info 2023-Aug-15 14:08:07] [M::mem_process_seqs_cpp] Processed 99010 reads in 730.614 CPU sec, 22.845 real sec
[PB Info 2023-Aug-15 14:08:07] [M::runCPUThreads] read 99010 sequences (70000070 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 2265, 5, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 389, 405)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (276, 491)
[M::mem_pestat] mean and std.dev: (383.57, 31.71)
[M::mem_pestat] low and high boundaries for proper pairs: (233, 534)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:08:38] [M::mem_process_seqs_cpp] Processed 99010 reads in 975.960 CPU sec, 30.512 real sec
[PB Info 2023-Aug-15 14:08:38] [M::runCPUThreads] read 99010 sequences (80000080 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 1694, 4, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 385, 402)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (282, 482)
[M::mem_pestat] mean and std.dev: (380.11, 30.50)
[M::mem_pestat] low and high boundaries for proper pairs: (242, 522)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:08:49] [M::mem_process_seqs_cpp] Processed 99010 reads in 356.903 CPU sec, 11.159 real sec
[PB Info 2023-Aug-15 14:08:49] [M::runCPUThreads] read 99010 sequences (90000090 bp)...
[PB Info 2023-Aug-15 14:08:57] 171683340        17470000000
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 695, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (357, 383, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (269, 489)
[M::mem_pestat] mean and std.dev: (378.46, 33.31)
[M::mem_pestat] low and high boundaries for proper pairs: (225, 533)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:09:17] [M::mem_process_seqs_cpp] Processed 99010 reads in 897.858 CPU sec, 28.066 real sec
[PB Info 2023-Aug-15 14:09:17] [M::runCPUThreads] read 99010 sequences (100000100 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 10348, 10, 1)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 386, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (284, 479)
[M::mem_pestat] mean and std.dev: (380.79, 29.72)
[M::mem_pestat] low and high boundaries for proper pairs: (245, 518)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (140, 610, 1337)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 3731)
[M::mem_pestat] mean and std.dev: (835.40, 875.76)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 4928)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[M::mem_pestat] skip orientation RF
[PB Info 2023-Aug-15 14:09:32] [M::mem_process_seqs_cpp] Processed 99010 reads in 484.290 CPU sec, 15.139 real sec
[PB Info 2023-Aug-15 14:09:32] [M::runCPUThreads] read 99010 sequences (110000110 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 2907, 3, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (363, 387, 403)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (283, 483)
[M::mem_pestat] mean and std.dev: (382.05, 29.94)
[M::mem_pestat] low and high boundaries for proper pairs: (243, 523)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:09:44] [M::mem_process_seqs_cpp] Processed 99010 reads in 386.611 CPU sec, 12.087 real sec
[PB Info 2023-Aug-15 14:09:44] [M::runCPUThreads] read 99010 sequences (120000120 bp)...
[PB Info 2023-Aug-15 14:09:52] 176732850        18010000000
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 0, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] skip orientation FR as there are not enough pairs
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:10:07] [M::mem_process_seqs_cpp] Processed 99010 reads in 717.082 CPU sec, 22.416 real sec
[PB Info 2023-Aug-15 14:10:07] [M::runCPUThreads] read 99010 sequences (130000130 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 0, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] skip orientation FR as there are not enough pairs
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:10:19] [M::mem_process_seqs_cpp] Processed 99010 reads in 376.734 CPU sec, 11.780 real sec
[PB Info 2023-Aug-15 14:10:19] [M::runCPUThreads] read 99010 sequences (140000140 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 2803, 0, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (359, 385, 401)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (275, 485)
[M::mem_pestat] mean and std.dev: (378.95, 30.61)
[M::mem_pestat] low and high boundaries for proper pairs: (233, 527)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:10:36] [M::mem_process_seqs_cpp] Processed 99010 reads in 564.507 CPU sec, 17.649 real sec
[PB Info 2023-Aug-15 14:10:36] [M::runCPUThreads] read 99010 sequences (150000150 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 445, 2, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (360, 387, 404)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (272, 492)
[M::mem_pestat] mean and std.dev: (381.32, 31.50)
[M::mem_pestat] low and high boundaries for proper pairs: (228, 536)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:11:08] [M::mem_process_seqs_cpp] Processed 99010 reads in 1028.230 CPU sec, 32.142 real sec
[PB Info 2023-Aug-15 14:11:08] [M::runCPUThreads] read 99010 sequences (160000160 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 972, 85, 1)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (359, 385, 404)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (269, 494)
[M::mem_pestat] mean and std.dev: (377.01, 30.63)
[M::mem_pestat] low and high boundaries for proper pairs: (224, 539)
[M::mem_pestat] analyzing insert size distribution for orientation RF...
[M::mem_pestat] (25, 50, 75) percentile: (2659, 4418, 4446)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (1, 8020)
[M::mem_pestat] mean and std.dev: (3800.22, 1377.76)
[M::mem_pestat] low and high boundaries for proper pairs: (1, 9807)
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:11:46] [M::mem_process_seqs_cpp] Processed 99010 reads in 1198.603 CPU sec, 37.473 real sec
[PB Info 2023-Aug-15 14:11:46] [M::runCPUThreads] read 99010 sequences (170000170 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 385, 5, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (358, 386, 407)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (260, 505)
[M::mem_pestat] mean and std.dev: (382.82, 34.22)
[M::mem_pestat] low and high boundaries for proper pairs: (211, 554)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:12:11] [M::mem_process_seqs_cpp] Processed 99010 reads in 794.927 CPU sec, 24.852 real sec
[PB Info 2023-Aug-15 14:12:11] [M::runCPUThreads] read 99010 sequences (180000180 bp)...
[M::mem_pestat] # candidate unique pairs for (FF, FR, RF, RR): (0, 420, 3, 0)
[M::mem_pestat] skip orientation FF as there are not enough pairs
[M::mem_pestat] analyzing insert size distribution for orientation FR...
[M::mem_pestat] (25, 50, 75) percentile: (362, 391, 407)
[M::mem_pestat] low and high boundaries for computing mean and std.dev: (272, 497)
[M::mem_pestat] mean and std.dev: (383.90, 33.64)
[M::mem_pestat] low and high boundaries for proper pairs: (227, 542)
[M::mem_pestat] skip orientation RF as there are not enough pairs
[M::mem_pestat] skip orientation RR as there are not enough pairs
[PB Info 2023-Aug-15 14:12:48] [M::mem_process_seqs_cpp] Processed 99010 reads in 1205.433 CPU sec, 37.692 real sec
[PB Info 2023-Aug-15 14:13:19]
GPU-BWA Mem time: 792.200275 seconds
[PB Info 2023-Aug-15 14:13:19] GPU-BWA Mem is finished.

[main] CMD: /usr/local/parabricks/binaries//bin/bwa mem -Z ./pbOpts.txt /home/sample/ref/GCA_000001405.15_GRCh38_full_analysis_set.fna /home/sample/SRR622461_1.filt.fastq.gz /home/sample/SRR622461_2.filt.fastq.gz @RG\tID:SRR622461.1.1\tLB:lib1\tPL:bar\tSM:sample\tPU:SRR622461.1.1
[main] Real time: 946.271 sec; CPU: 24993.664 sec
[PB Info 2023-Aug-15 14:13:19] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:19] ||        Program:                      GPU-BWA mem, Sorting Phase-I        ||
[PB Info 2023-Aug-15 14:13:19] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Aug-15 14:13:19] ||        Start Time:                       Tue Aug 15 13:57:32 2023        ||
[PB Info 2023-Aug-15 14:13:19] ||        End Time:                         Tue Aug 15 14:13:19 2023        ||
[PB Info 2023-Aug-15 14:13:19] ||        Total Time:                          15 minutes 47 seconds        ||
[PB Info 2023-Aug-15 14:13:19] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:23] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:23] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Aug-15 14:13:23] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Aug-15 14:13:23] ||                             Sorting Phase-II                             ||
[PB Info 2023-Aug-15 14:13:23] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:23] progressMeter - Percentage
[PB Info 2023-Aug-15 14:13:23] 0.0       0.00 GB
[PB Info 2023-Aug-15 14:13:33] Sorting and Marking: 10.000 seconds
[PB Info 2023-Aug-15 14:13:33] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:33] ||        Program:                                  Sorting Phase-II        ||
[PB Info 2023-Aug-15 14:13:33] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Aug-15 14:13:33] ||        Start Time:                       Tue Aug 15 14:13:23 2023        ||
[PB Info 2023-Aug-15 14:13:33] ||        End Time:                         Tue Aug 15 14:13:33 2023        ||
[PB Info 2023-Aug-15 14:13:33] ||        Total Time:                                     10 seconds        ||
[PB Info 2023-Aug-15 14:13:33] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:33] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:33] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Aug-15 14:13:33] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Aug-15 14:13:33] ||                         Marking Duplicates, BQSR                         ||
[PB Info 2023-Aug-15 14:13:33] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:13:33] progressMeter -  Percentage
[PB Info 2023-Aug-15 14:13:43] 19.7      21.15 GB
[PB Info 2023-Aug-15 14:13:53] 39.2      35.08 GB
[PB Info 2023-Aug-15 14:14:03] 60.5      21.77 GB
[PB Info 2023-Aug-15 14:14:13] 83.0      8.62 GB
[PB Info 2023-Aug-15 14:14:23] 100.0     0.00 GB
[PB Info 2023-Aug-15 14:14:23] BQSR and writing final BAM:  50.030 seconds
[PB Info 2023-Aug-15 14:14:23] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:14:23] ||        Program:                          Marking Duplicates, BQSR        ||
[PB Info 2023-Aug-15 14:14:23] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Aug-15 14:14:23] ||        Start Time:                       Tue Aug 15 14:13:33 2023        ||
[PB Info 2023-Aug-15 14:14:23] ||        End Time:                         Tue Aug 15 14:14:23 2023        ||
[PB Info 2023-Aug-15 14:14:23] ||        Total Time:                                     50 seconds        ||
[PB Info 2023-Aug-15 14:14:23] ------------------------------------------------------------------------------
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
```
</details>

### Variant Calling
<details>
  <summary>Script</summary>
  
  ```bash
docker run --gpus all --rm -v /home/sample:/home/sample -w / nvcr.io/nvidia/clara/clara-parabricks:4.0.0-1 pbrun haplotypecaller \
--ref /home/sample/ref/GCA_000001405.15_GRCh38_full_analysis_set.fna \
--in-bam /home/sample/clara/SRR622461.bam \
--out-variants /home/sample/clara/SRR622461.vcf
  ```
</details>

<details>
  <summary>Output</summary>
  
  ```bash
[PB Info 2023-Aug-15 14:16:41] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:16:41] ||                 Parabricks accelerated Genomics Pipeline                 ||
[PB Info 2023-Aug-15 14:16:41] ||                              Version 4.0.0-1                             ||
[PB Info 2023-Aug-15 14:16:41] ||                         GPU-GATK4 HaplotypeCaller                        ||
[PB Info 2023-Aug-15 14:16:41] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:18:03] 0 /home/sample/clara/SRR622461.bam/home/sample/clara/SRR622461.vcf
[PB Info 2023-Aug-15 14:18:03] ProgressMeter -  Current-Locus   Elapsed-Minutes Regions-Processed       Regions/Minute
[PB Info 2023-Aug-15 14:18:13] chr1:125179201   0.2     774640  4647840
[PB Info 2023-Aug-15 14:18:23] chr2:44500801    0.3     1617299 4851891
[PB Info 2023-Aug-15 14:18:33] chr2:200673601   0.5     2503940 5007874
[PB Info 2023-Aug-15 14:18:43] chr3:93470401    0.7     3352147 5028220
[PB Info 2023-Aug-15 14:18:53] chr4:48355201    0.8     4188730 5026476
[PB Info 2023-Aug-15 14:19:03] chr4:177998401   1.0     4948907 4948905
[PB Info 2023-Aug-15 14:19:13] chr5:116006401   1.2     5690350 4877442
[PB Info 2023-Aug-15 14:19:23] chr6:65846401    1.3     6456350 4842261
[PB Info 2023-Aug-15 14:19:33] chr7:26817601    1.5     7232006 4821336
[PB Info 2023-Aug-15 14:19:43] chr8:3604801     1.7     8016184 4809710
[PB Info 2023-Aug-15 14:19:53] chr8:137625601   1.8     8795584 4797590
[PB Info 2023-Aug-15 14:20:03] chr9:136987201   2.0     9549690 4774845
[PB Info 2023-Aug-15 14:20:13] chr10:124152001  2.2     10288624        4748594
[PB Info 2023-Aug-15 14:20:23] chr11:117009601  2.3     11036867        4730085
[PB Info 2023-Aug-15 14:20:33] chr12:117168001  2.5     11824038        4729615
[PB Info 2023-Aug-15 14:20:43] chr14:22862401   2.7     12544051        4704018
[PB Info 2023-Aug-15 14:20:53] chr15:69888001   2.8     13332497        4705587
[PB Info 2023-Aug-15 14:21:03] chr16:74851201   3.0     13993677        4664559
[PB Info 2023-Aug-15 14:21:13] chr18:56184001   3.2     14786514        4669424
[PB Info 2023-Aug-15 14:21:23] chr20:38716801   3.3     15498546        4649563
[PB Info 2023-Aug-15 14:21:33] chrX:31204801    3.5     16256729        4644779
[PB Info 2023-Aug-15 14:21:43] chr22_KI270738v1_random:24001    3.7     16957577        4624793
[PB Info 2023-Aug-15 14:21:54] Total time taken: 230.510847
[PB Info 2023-Aug-15 14:21:54] ------------------------------------------------------------------------------
[PB Info 2023-Aug-15 14:21:54] ||        Program:                         GPU-GATK4 HaplotypeCaller        ||
[PB Info 2023-Aug-15 14:21:54] ||        Version:                                           4.0.0-1        ||
[PB Info 2023-Aug-15 14:21:54] ||        Start Time:                       Tue Aug 15 14:16:41 2023        ||
[PB Info 2023-Aug-15 14:21:54] ||        End Time:                         Tue Aug 15 14:21:54 2023        ||
[PB Info 2023-Aug-15 14:21:54] ||        Total Time:                           5 minutes 13 seconds        ||
[PB Info 2023-Aug-15 14:21:54] ------------------------------------------------------------------------------
/usr/local/parabricks/binaries//bin/htvc /home/sample/ref/GCA_000001405.15_GRCh38_full_analysis_set.fna /home/sample/clara/SRR622461.bam 3 -o /home/sample/clara/SRR622461.vcf -nt 5
Please visit https://docs.nvidia.com/clara/#parabricks for detailed documentation
  ```
  
</details>

## Corcodance test

## F1 Score



# Alibaba Server
## CPU Base
### Spesification

## GPU Base
### Spesification

## Corcodance test

## F1 Score



# Google Cloud Server
## CPU Base
### Spesification

## GPU Base
### Spesification

## Corcodance test

## F1 Score



# AWS Server
## CPU Base
### Spesification

## GPU Base
### Spesification

## Corcodance test

## F1 Score



# F1 Score Summary