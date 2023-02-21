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

This project will introduce a benchmark tool on the .

TODO: ...

## Major Goal from Idea List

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

## Implementation Detail

## Code Snippet & Demo

## Benefit

## Milestone

## Workplan

## Continued Involvement

## Personal Interest: build well-designed system for developers

## Major Challenge Foreseen

## Contingency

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
