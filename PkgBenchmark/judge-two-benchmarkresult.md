# Benchmark Report for */home/lijg/FluxML/Flux.jl*

## Job Properties
* Time of benchmarks:
    - Target: 18 Feb 2023 - 11:50
    - Baseline: 18 Feb 2023 - 11:31
* Package commits:
    - Target: 64b6fb
    - Baseline: dirty
* Julia commits:
    - Target: 0434de
    - Baseline: 0434de
* Julia command flags:
    - Target: None
    - Baseline: None
* Environment variables:
    - Target: None
    - Baseline: None

## Results
A ratio greater than `1.0` denotes a possible regression (marked with :x:), while a ratio less
than `1.0` denotes a possible improvement (marked with :white_check_mark:). Only significant results - results
that indicate possible regressions or improvements - are shown below (thus, an empty table means that all
benchmark results remained invariant between builds).

| ID                     | time ratio    | memory ratio |
|------------------------|---------------|--------------|
| `["pool", "maxpool"]`  | 1.12 (5%) :x: |   1.00 (1%)  |

## Benchmark Group List
Here's a list of all the benchmark groups executed by this job:

- `["pool"]`

## Julia versioninfo

### Target
```
Julia Version 1.8.3
Commit 0434deb161e (2022-11-14 20:14 UTC)
Platform Info:
  OS: Linux (x86_64-linux-gnu)
      Ubuntu 22.04.1 LTS
  uname: Linux 5.15.0-47-generic #51-Ubuntu SMP Thu Aug 11 07:51:15 UTC 2022 x86_64 x86_64
  CPU: Intel(R) Xeon(R) Silver 4216 CPU @ 2.10GHz: 
                 speed         user         nice          sys         idle          irq
       #1-64  2100 MHz   19997781 s      25114 s    2301234 s  8332246070 s          0 s
  Memory: 125.51469421386719 GB (121584.4453125 MB free)
  Uptime: 1.305629282e7 sec
  Load Avg:  0.57  0.23  0.08
  WORD_SIZE: 64
  LIBM: libopenlibm
  LLVM: libLLVM-13.0.1 (ORCJIT, cascadelake)
  Threads: 1 on 64 virtual cores
```

### Baseline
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