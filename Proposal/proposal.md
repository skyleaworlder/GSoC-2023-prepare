# Proposal draft

## Cover

Benchmark tooling
for common models and operations

Google Summer of Code 2023
NUMFOCUS FluxML Project Proposal

Jiageng Li / skyleaworlder
skyleaworlder@outlook.com

## Project Introduction

FluxML is a deep learning stack written in 100% julia code, which aims to provide high-speed and light-weight abstraction of GPU, auto-differentiation and deep learning model composites.

Due to 100% julia code in all essential repositories (e.g. Flux.jl, NNlib.jl, Zygote.jl, etc.) and good adherence to julia's best-practice and design patterns, FluxML does provide well-designed APIs for julia developers and own enough performance on model training. However, FluxML might have to overcome some difficuties in profiling, which is precisely because of aforementioned "strong" points.

In other deep learning framework, like Pytorch and Tensorflow, written in C++ as core and Python as interface, most of them tend to make full use of object-oriented features and put all of the code into single repository, which makes the profile system access required data more easily, from calculation of the gradient to execution of high-level layers. (Both Pytorch and Tensorflow implement an event list in their own system, which is able to receive events sent from the hook functions corresponding to the locations before and after important operations)

FluxML tends to splits different modules into different repositories, which has benefit on code reuse across Julia ML ecosystem, rather than FluxML only. Without "mono-repo" architecture, the complexity of benchmark system design has increased rapidly.

In python, magic-method mechanism plays an major role in Tensorflow Profiler. Julia also supports some black magics: meta-programming through macro and runtime dynamic instrumentation through LLVM IR, and these technologies have specific useful abstraction and implementation of utilities, like MacroTools.jl and IRTools.jl. However, existing packages still have a long way to go, when it comes to stability and power of functionality.

This project will introduce a FluxML-specific benchmark tool used to adapt current FluxML community requirements, which contains GitHub Actions workflows triggered when PR opened, upload judgement data when related workflow running and comment functionality triggered after benchmark workflow finished. Additionally, This project will also create benchmarks for each essential repository in FluxML.

TODO: ...

## Major Goal from Idea List

To make my proposal clearer, this topic plans to restate the contents of the idea list and extract the core requirements.

"""
Create a benchmarking tool for the FluxML ecosystem that we can invoke on demand from PRs. This project will require previous experience with training machine learning models at a "low-level" (i.e. without the use of tools like PyTorch Lightning).
"""

* Workflows need triggered when contributor opens a PR.
* "Demands" mentioned here perhaps means that a bot account / GitHub app installed in organization is required to act as an interface to maintainers when reviewing. 

"""
FluxML's machine learning stack is distributed across many packages, and each package is designed to function as independently as possible.

This is done to maximize code-reuse across the Julia ML ecosystem.
"""

* This is the most important reason why FluxML cannot embed an event list as Pytorch and Tensorflow.
* And there is a strong connection between julia core and dynamic instrumentation. It's unstable for IRTools.jl & MacroTools.jl to retrieve LLVM IR of a given function and then use meta-programming to define another function singleton but has the same function signature in order to wrap original function.

"""
As a result, it is challenging for us to quantitively determine the performance impact of code changes without manual testing.
"""

* Hence, an automatic tool is needed, which should support judgement in the same environment (provided by GitHub Actions) between any given commits.

"""
The goal of this project is to develop a FluxML-specific benchmarking package.

The package should allow us to install specific commits of various packages across the FluxML stack, then run a benchmarking suite.

The test suite will include low-level operations like convolution or simple gradient calls, as well as complete end-to-end examples like a full forward/backward pass of Metalhead.jl models.
"""

* To implement a new julia package named as "FluxBenchmarks.jl", which should support build FluxML stack by the specific reasonable version of each repository in FluxML.
* To write test suites, which should includes low-level operations like Conv, and complete examples like ResNet in Metalhead.jl.
* So there is an issue whether to put all the benchmark code into single repository or not. It needs more disscusion.
  * If not, PkgBenchmark.jl and BenchmarkCI.jl DO NOT support the version which doesn't contains "benchmark/benchmarks.jl" file and "SUITE". This doesn't satisfy requirements in idea list.
  * If so, another repository perhaps named by "FluxBenchmarksCode.jl" or another branch perhaps named by "benchmark" in "FluxBenchmarks.jl" is required.

## CV

* Name in the real world: Jiageng Li (李佳庚)
* Education:
  * Tongji Univ. Dept. CS, B.S. Eng. (2018-2022)
    * GPA: 4.64 / 5.00; Rank: 1 / 24
    * I am outstanding Shanghai graduates in 2022. (Top 0.3% national-wide)
    * I got National Scholarship in 2020. (Top 0.2% national-wide)
  * Fudan Univ. SE Lab (2022-2025 expected)
    * I am advised by Zhen Dong.
* Experience:
  * Bytedance Inc. DevOps engineer
    * I developed functionalities of pipeline and template in DevOps platform.
  * Honor Device Inc. Solution engineer
    * I developed multiple useful tools to supoort system developers to handle difficult scenes.
  * Apache/shenyu GLCC Mentee (GLCC is also an activity about OSS)
    * I proposed several new GitHub Actions workflows to publish docker images and documentations.

## Related Technologies Introduction

### 1. GitHub Actions

### 2. BenchmarkCI.jl and PkgBenchmark.jl

### 3. GitHub Apps / GitHub Bot Account

### 4. GitHub REST API and GitHub Webhook API

## Implementation Detail

## Code Snippet & Demo

## Benefit

## Milestone

## Workplan

## Continued Involvement

## Personal Interest: build well-designed system for developers

## Major Challenge Foreseen

TODO

## Contingency

Because I only introduce an example, there is still a possibility of infeasibility for this project. Here I would like to present corresponding potential solution for each challenge metioned in the above topic.

TODO

## Related Work Experience

* I have actively participated in open-source for 2 years. I have a little experience with events like GSoC. (I took part in GLCC as a mentee of apache/shenyu from Jul. to Sept. last year) But at the same time, I have to admit that I'm still an open-source novice, because I have no long-term experience with large community till now.
* I love GitHub, and I know many features of GitHub since I'm not a standalone player in GitHub; I maintained a organization previously, discoving and exploring lots of features (e.g. various Actions triggers, publish packages, use Project to manage my life, review others' PR, etc.).
* I proposed my first PR to FluxML in Dec. 2022, and have a brief understanding of:
  * Flux.jl and NNlib.jl, which are two of the most important repositories in this benchmark project.
  * Workflow of nearly all repositories in FluxML.

## Prior Contribution to FluxML

* [Draft] Accuracy function: https://github.com/FluxML/Flux.jl/pull/2181
* [Merge] Reduce workflow warning: https://github.com/FluxML/Flux.jl/pull/2173
* [Merge] Reduce lppool conversion: https://github.com/FluxML/NNlib.jl/pull/467
* [Open] Add LPNormPool to Flux.jl: https://github.com/FluxML/Flux.jl/pull/2166
* [Merge] Add lpnormpool to NNlib.jl: https://github.com/FluxML/NNlib.jl/pull/447
* [Merge] Update workflow to generate coverage for specific entries: https://github.com/FluxML/Flux.jl/pull/2136

## Language and Other Skill Stack

* Julia (I don't know how much I have mastered)
* GitHub Actions (Expert to some extent)
* Git (Expert to some extent)
* Yaml (Intermediate)
* TypeScript / Node.js (https://github.com/skyleaworlder/MySQL-Diff)
* In fact, I can use various programming languages, from lisp (FP) to ruby (OOP totally), from Java (static & strong typing), C++ (static & weak typing), Python (dynamic & strong typing) and JavaScript (dynamic & weak typing) and from Go (interface-oriented), Scala (multi-paradigm) and so on.

## Availability

I do not have other time-consuming jobs during my GSoC phase. I'll devote more than at least 21 hours per week. And I'm not in the habit of going out during weekends, playing around with friends and spending lots of time on games and short-video platforms. (Yes, there is no TikTok, Ins, Twitter, Bilibili, games and any other apps on my smart phone.) If time is still not enough, I hold a belief that time is like a sponge, there will always be a squeeze.

## Future Plan

If my proposal was accepted, I think that building a bot continuously is a good idea, and I'm willing to integrate more features on it. What's more, due to the fact that this project is a tool towards developers, there must be some points that can be polished in the process of using. So I'm also willing to update my project to adapt users' requirements.

## Reference
