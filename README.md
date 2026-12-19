# The Impact of CPU Core Count on Parallel Program Performance (Amdahl)

An experimental study of how 7-Zip CPU benchmark ratings scale with the number of benchmark threads and P-cores on a single hybrid Intel processor, and how that rating-based scaling compares with the fixed-workload predictions of Amdahl's Law.

Course project for **Parallel Computing (1400002084)**, Project No. 1, Group 5
Department of Software Engineering, Faculty of Engineering and Natural Sciences, Istanbul Atlas University
2026–2027 Fall Term · Instructor / Project Supervisor: Dr. Seyed-Sajad Ahmadpour

> **Note on terminology.** 7-Zip benchmark configurations process different amounts of data, so the ratios reported here are **rating ratios** and **rating-based efficiency**, not fixed-workload execution-time speedup or conventional parallel efficiency. See [Limitations](#limitations).

---

## Contents

| Folder / file | What it holds |
|---|---|
| [`report/`](report/) | Revised research report (PDF). **Authoritative source for this README.** |
| [`presentation/`](presentation/) | Original course presentation (PowerPoint), kept exactly as submitted. |
| [`benchmark-results/`](benchmark-results/) | The 12 original 7-Zip benchmark screenshots, one folder per thread count. |
| [`data/`](data/) | `benchmark_runs.csv` (all 12 runs) and `summary.csv` (medians and derived metrics). |
| [`figures/`](figures/) | Total Rating and scaling comparison graphs. |

### Report and presentation

The **presentation** is the group's original course submission and is preserved without changes. The **report** is a later revision that incorporates subsequent academic feedback. Where the two differ, the report is authoritative. In particular, the revised report:

- uses "rating ratio" and "rating-based efficiency" instead of "speedup" and "efficiency";
- uses a single illustrative serial fraction (s = 0.10) for the Amdahl comparison and does not fit a serial fraction from the benchmark ratings;
- adds a workload comparison showing that the 1-thread and 6-thread runs processed different data volumes.

The report in this repository differs from the submitted file in two ways only: student ID numbers were removed from the cover page, and the CPU usage for 4 threads, run 3 in Table A.1 was corrected from 385% to 387% to match the original screenshot (`benchmark-results/4-threads/cpu4_test3.png`). No Total Rating or derived value is affected.

## Research question

How does increasing the number of benchmark threads and available performance-core (P-core) resources affect 7-Zip benchmark performance on a hybrid multicore processor, and how does the observed rating-based scaling compare with the theoretical predictions of Amdahl's Law?

## Background

Amdahl's Law bounds the execution-time speedup of a **fixed** workload when a fraction *s* of single-processor time is inherently serial:

$$S_A(N) = \frac{1}{s + \frac{1-s}{N}}, \qquad \lim_{N\to\infty} S_A(N) = \frac{1}{s}$$

Gustafson's scaled-workload model offers a complementary view in which more processors complete more work in roughly the same time. In this study Amdahl's Law is an illustrative reference curve, and Gustafson's model explains why changes in processed data volume matter. Neither is directly validated by the benchmark ratings.

## Methodology

- **Design:** controlled benchmark experiment on one laptop. Benchmark thread count and process affinity were varied together across 1, 2, 4 and 6 threads, so their individual effects are not isolated.
- **Benchmark:** built-in 7-Zip 26.06 (x64) CPU benchmark (LZMA compression and decompression). Primary measurement: **Total Rating (GIPS)**. Supplementary: session elapsed time and reported CPU usage.
- **Fixed settings:** 32 MB dictionary, 10 passes for every run.
- **Core selection:** Windows Task Manager → Details → Set affinity, one logical processor per intended P-core, E-cores excluded. Topology examined with Microsoft Sysinternals Coreinfo v4.02.

| Benchmark threads (N) | Allowed logical processors | Intended P-cores |
|---|---|---|
| 1 | CPU 0 | 1 |
| 2 | CPU 0, 2 | 2 |
| 4 | CPU 0, 2, 4, 6 | 4 |
| 6 | CPU 0, 2, 4, 6, 8, 10 | 6 |

The even-numbered IDs assume adjacent logical IDs are sibling threads of the same P-core. This pairing was **not independently verified**.

- **Procedure:** three runs per configuration (12 in total), in ascending thread-count order, with a one-minute rest between runs. Affinity and thread count were checked before each run.
- **Analysis:** median Total Rating per configuration; relative spread D(N) = (R<sub>max</sub> − R<sub>min</sub>) / R(N) × 100; rating ratio Q(N) = R(N) / R(1); rating-based efficiency E<sub>R</sub>(N) = 100 × Q(N) / N.

## Experimental setup

| Item | Specification |
|---|---|
| Laptop | ASUS ROG Strix G614JV |
| Processor | Intel Core i7-13650HX (6 P-cores + 8 E-cores, 20 logical processors, 24 MB L3) |
| Memory | 16 GB RAM |
| Operating system | Microsoft Windows 11 Home, build 26300 |
| Benchmark | 7-Zip 26.06 (x64), built-in CPU benchmark |
| Topology tool | Microsoft Sysinternals Coreinfo v4.02 |
| Affinity control | Windows Task Manager, Set affinity |
| Analysis | Microsoft Excel |
| Conditions | 22 November 2026; AC adapter connected; Turbo mode; ambient about 24 °C; CPU-intensive background apps closed. CPU temperature and clock frequency were not recorded. |

## Results

### Total Rating

| Threads (N) | Run 1 | Run 2 | Run 3 | Median (GIPS) | Spread (%) |
|---|---|---|---|---|---|
| 1 | 7.679 | 7.665 | 7.609 | **7.665** | 0.91 |
| 2 | 17.939 | 19.018 | 18.607 | **18.607** | 5.80 |
| 4 | 31.739 | 31.853 | 32.140 | **31.853** | 1.26 |
| 6 | 39.147 | 41.935 | 42.449 | **41.935** | 7.87 |

![Median Total Rating by thread count](figures/total_rating.png)

### Rating ratio and rating-based efficiency

| Threads (N) | Rating ratio Q(N) | Rating-based efficiency (%) |
|---|---|---|
| 1 | 1.00 | 100.00 |
| 2 | 2.43 | 121.38 |
| 4 | 4.16 | 103.89 |
| 6 | 5.47 | 91.18 |

The rating ratio rose with every added thread. Two and four threads grew more than proportionally relative to the one-thread baseline (efficiency above 100%), while six threads grew less than proportionally (91.18%). Because these are benchmark ratings, they do not demonstrate superlinear execution-time speedup.

### Comparison with an illustrative Amdahl reference (s = 0.10)

| N | Measured Q(N) | Ideal (N) | Amdahl S<sub>A</sub>(N) | Difference (%) |
|---|---|---|---|---|
| 1 | 1.00 | 1.00 | 1.00 | 0.00 |
| 2 | 2.43 | 2.00 | 1.82 | 33.51 |
| 4 | 4.16 | 4.00 | 3.08 | 35.06 |
| 6 | 5.47 | 6.00 | 4.00 | 36.77 |

s = 0.10 is a hypothetical reference, not an estimate of the benchmark's serial fraction. The differences are numerical gaps between different metrics, not prediction errors, and they do not contradict Amdahl's Law.

![Rating ratio vs. ideal scaling and Amdahl reference](figures/scaling_comparison.png)

### Workload varied between configurations

| Parameter (first run) | 1 thread | 6 threads |
|---|---|---|
| Compression resulting size (MB) | 320 | 961 |
| Decompression resulting size (MB) | 1,603 | 9,618 |
| Session elapsed time (s) | 76.265 | 54.750 |
| Total Rating (GIPS) | 7.679 | 39.147 |

Despite a fixed dictionary size and pass count, the six-thread run processed about three times as much compression data. A 5.47× rating ratio therefore cannot be read as a 5.47× reduction in the time to finish a fixed task. Median session times were 76.265, 39.250, 45.360 and 51.235 s for 1, 2, 4 and 6 threads; two threads had the shortest session while six threads had the highest rating.

## Discussion

Six threads gave the highest median Total Rating. From four to six threads the rating rose by about 31.65% while the thread count rose by 50%, which is why rating-based efficiency fell. Plausible causes include synchronization costs, contention for shared cache and memory, and lower effective clock frequency under heavier load, but none of these were measured.

Excluding the E-core group was intended to avoid mixing core types on the hybrid processor. Dynamic frequency scaling, power management and OS scheduling may still have affected the ratings.

## Limitations

- One laptop, one benchmark, three runs per configuration.
- Thread count and affinity changed together; physical-core sibling pairings were not independently verified.
- Fixed test order may introduce order-dependent effects despite the rest interval.
- CPU temperature, clock frequency and resource counters were not recorded.
- **Processed data volume differs between configurations**, so the study does not measure fixed-workload execution-time speedup or provide an empirical serial fraction.

## Conclusion

On the tested laptop, the median 7-Zip Total Rating rose from 7.665 GIPS with one thread to 41.935 GIPS with six threads, a rating ratio of 5.47× and a rating-based efficiency of 91.18%. The ratios exceeded the illustrative Amdahl predictions for s = 0.10, but this comparison neither validates nor invalidates the model. A follow-up should run an identical fixed input with 1, 2, 4 and 6 threads, using a verified Coreinfo physical-core map, repeated elapsed-time measurements, and recorded CPU temperature and frequency.

## Data

- [`data/benchmark_runs.csv`](data/benchmark_runs.csv): all 12 runs, with thread count, affinity, elapsed time, CPU usage, Total Rating and the source screenshot for each.
- [`data/summary.csv`](data/summary.csv): per-configuration median, min, max, relative spread, median elapsed time, rating ratio, rating-based efficiency, ideal reference and Amdahl reference (s = 0.10).

Every value in the CSV files was checked against the original screenshots in [`benchmark-results/`](benchmark-results/).

## Team contributions

| Member | Contributions |
|---|---|
| Esra Rüzgar | Benchmark testing, report writing, presentation design |
| Belinay Biçen | Research and literature review, report writing |
| İrem Nur Buldur | Research and literature review, report writing |
| Ecem Karadaş | Data analysis, report writing |
| Taha Muhammed Karakuş | Data analysis, report writing |

We thank our instructor, Dr. Seyed-Sajad Ahmadpour, for his guidance throughout this project.

## References

1. C. A. Mack, "Fifty years of Moore's law," *IEEE Trans. Semiconductor Manufacturing*, vol. 24, no. 2, pp. 202–207, 2011.
2. T. Mitra, "Heterogeneous multi-core architectures," *Information and Media Technologies*, vol. 10, no. 3, pp. 383–394, 2015.
3. G. M. Amdahl, "Validity of the single processor approach to achieving large scale computing capabilities," *Proc. AFIPS Spring Joint Computer Conference*, 1967, pp. 483–485.
4. M. D. Hill and M. R. Marty, "Amdahl's law in the multicore era," *Computer*, vol. 41, no. 7, pp. 33–38, 2008.
5. D. Żytko and M. Badurowicz, "Analysis of performance and energy efficiency of processors with hybrid architecture," *Journal of Computer Sciences Institute*, vol. 34, pp. 54–59, 2025.
6. J. L. Gustafson, "Reevaluating Amdahl's law," *Communications of the ACM*, vol. 31, no. 5, pp. 532–533, 1988.
7. T. Hoefler and R. Belli, "Scientific benchmarking of parallel computing systems," *Proc. SC '15*, art. 73, 2015.
8. A. H. Karp and H. P. Flatt, "Measuring parallel processor performance," *Communications of the ACM*, vol. 33, no. 5, pp. 539–543, 1990.

The full reference list is in the [report](report/cpu-core-scaling-report.pdf).

## Copyright and usage

Copyright © 2026 Esra Rüzgar, Belinay Biçen, İrem Nur Buldur, Ecem Karadaş and Taha Muhammed Karakuş. **All rights reserved.**

This repository is shared for academic reference and portfolio purposes only. No license is granted to copy, modify, redistribute or reuse the report, presentation, data, figures or screenshots, in whole or in part, without prior written permission from the authors. Brief quotation with proper citation is welcome.

7-Zip, Intel, ASUS, Windows and other product names are trademarks of their respective owners.
