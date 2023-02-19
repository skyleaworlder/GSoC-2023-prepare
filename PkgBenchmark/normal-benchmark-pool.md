# Benchmark Report for */home/lijg/FluxML/Flux.jl*

## Job Properties
* Time of benchmark: 18 Feb 2023 - 11:31
* Package commit: dirty
* Julia commit: 0434de
* Julia command flags: None
* Environment variables: None

## Results
Below is a table of this job's results, obtained by running the benchmarks.
The values listed in the `ID` column have the structure `[parent_group, child_group, ..., key]`, and can be used to
index into the BaseBenchmarks suite to retrieve the corresponding benchmarks.
The percentages accompanying time and memory values in the below table are noise tolerances. The "true"
time/memory value for a given benchmark is expected to fall within this percentage of the reported value.
An empty cell means that the value was zero.

| ID                     | time           | GC time | memory         | allocations |
|------------------------|---------------:|--------:|---------------:|------------:|
| `["pool", "maxpool"]`  | 17.425 μs (5%) |         | 24.23 KiB (1%) |          14 |
| `["pool", "meanpool"]` | 17.554 μs (5%) |         | 24.23 KiB (1%) |          14 |

## Benchmark Group List
Here's a list of all the benchmark groups executed by this job:

- `["pool"]`

## Julia versioninfo
```
Julia Version 1.8.3
Commit 0434deb161e (2022-11-14 20:14 UTC)
Platform Info:
  OS: Linux (x86_64-linux-gnu)
      Ubuntu 22.04.1 LTS
  uname: Linux 5.15.0-47-generic #51-Ubuntu SMP Thu Aug 11 07:51:15 UTC 2022 x86_64 x86_64
  CPU: Intel(R) Xeon(R) Silver 4216 CPU @ 2.10GHz: 
                 speed         user         nice          sys         idle          irq
       #1-64  2100 MHz   19996930 s      25094 s    2300654 s  8331519664 s          0 s
  Memory: 125.51469421386719 GB (121587.375 MB free)
  Uptime: 1.305515528e7 sec
  Load Avg:  0.34  0.09  0.03
  WORD_SIZE: 64
  LIBM: libopenlibm
  LLVM: libLLVM-13.0.1 (ORCJIT, cascadelake)
  Threads: 1 on 64 virtual cores
```