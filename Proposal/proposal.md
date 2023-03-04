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

In other deep learning frameworks, like Pytorch and Tensorflow, written in C++ as core and Python as user interface, most of them have already implemented their benchmark or profile system:

* Python provides powerful language features. Almost all of the current deep learning frameworks written in Python tend to make full use of object-oriented and some other language features. (e.g. magic-method mechanism plays an major role in Tensorflow Profiler)
* Other frameworks tend to use single repository, which makes the profile system much easier to access required data, from calculation of the gradient to execution of high-level layers. (Both Pytorch and Tensorflow implement an event list in their own system, which is able to receive events sent from the hook functions corresponding to the locations before and after important operations)

Due to 100% julia code in all essential repositories (e.g. Flux.jl, NNlib.jl, Zygote.jl, etc.) and good adherence to julia's best-practice and design patterns, FluxML does provide well-designed APIs for julia developers and own enough performance on model training. However, FluxML might have to overcome some difficulties in profiling, which is precisely because of aforementioned advantages:

* FluxML tends to split different layers of deep learning framework into different repositories, which has benefit on code reuse across Julia ML ecosystem, rather than FluxML only. Without "mono-repo" architecture, the complexity of benchmark system design has increased rapidly.
* Julia also supports some black magics: meta-programming through macro and runtime dynamic instrumentation through LLVM IR, and these technologies have specific useful abstraction and implementation of utilities, like MacroTools.jl and IRTools.jl. However, existing packages still have a long way to go, when it comes to stability and power of functionality.

This proposal will introduce a FluxML-specific benchmark tool used to adapt current FluxML community requirements, which contains GitHub Actions workflows triggered when PR opened, upload judgment data when related workflow running and comment functionality triggered after benchmark workflow finished. Additionally, This project will also create benchmarks for each essential repository in FluxML.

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
* Internship:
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

### 1. Community Bonding Period (May 4th - May 28th)

* Learn more about FluxML history and original infrastructure.
* Discuss project implementation and expected representation with Mentors more precisely and deeply.
* Spend more time and spirit on documentation. Figure out one feasible solution to fulfill project expectations.
* Acquire permissions of project related repositories and continue to write code to access open APIs of GitHub and BuildKite successfully.
* Continue to attend FluxML-Community-Call-Minutes.

### 2. Code Phase 1 (May 29th - Jul 10th)

|Week|Tasks|Targets|
| :-: | :-: | :-: |
| Week 1-2 (May 29th - Jun 11th) | Initialize benchmark code repository. Develop functionality of benchmark code loading. | A benchmark code repository. |
| Week 3-4 (Jun 12th - Jun 25th) | Develop functionality of dependency installation and running benchmark group.  | FluxBenchmarks.jl supports dependencies specified. |
| Week 5-6 (Jun 25th - Jul 10th) | Polish code and export judgement reports into widely applicable format. | Judgement reports. |

### 3. Code Phase 2 (Jul 14th - Aug 21st)

|Week|Tasks|Targets|
| :-: | :-: | :-: |
| Week 7-8 (Jul 14th - Jul 27th) | Write workflow / pipeline definitions. Perhaps need to implement new BuildKite plugin. Listen to issue comment event and trigger workflows by workflow_dispatch. | Available workflows / pipelines. |
| Week 9-10 (Jul 28th - Aug 10th) | Use BuildKite webhook to listen build.finished event and utilize action with comment ability. | Detect workflows / pipelines finished event correctly. |
| Week 11 (Aug 11st - Aug 21st) | Display benchmark results. Re-comment original PR thread. | Multiple ways to display benchmark results. |

### 4. The Last Week (Aug 21st - Aug 28th)

At the last week, I hope I would have already finished all of the coding. But to be safe, there might be some unexpected cases which would make a significant impact. So this week I plan to put the **maximum** focus on the project.

* Fix bugs and process unexpected behaviors.
* Add the inadequate functionalities.
* Make up the documents.

## Continued Involvement: build well-designed system for developers

In this chapter, I would like to introduce myself to you. At present, I'm a graduate student in Software Engineering Lab of Fudan University. Although I just have been coding for five years, I view "building systems for developers with well-designed architecture" as my own mission and hold a firm belief that software engineering is the fastest way to enable the evolution of programmers.

Briefly, it's okay to develop a tool for ordinary people; but developing a tool for develoeprs will bring much more sense of accomplishment for me.

## Major Challenge Foreseen

* WebHook might be not the most suitable way for FluxML community, because of the lack of servers.
* Designing a good benchmark tool for a specific scene is still a challenge:
  * Error process should be considered comprehensively.
  * Tradeoff between technology and design is everywhere.

## Contingency

Because I only introduce some code snippets in this proposal, there is still a possibility of infeasibility for this project. Here I would like to present corresponding potential solution for each challenge mentioned in the above topic.

* Problems about GitHub Actions: Now I'm familiar with GitHub API Docs. This project would have a strong connection with "Issue comments" and "Workflows" events, which are documented in [Issue comments docs](https://docs.github.com/en/rest/issues/comments?apiVersion=2022-11-28) [Workflows docs](https://docs.github.com/en/rest/actions/workflows?apiVersion=2022-11-28).
* Problems about BuildKite: Now I'm also familiar with BuildKite API to some extent. This project would have a connection with "Build", which is well-documented in [Builds API](https://buildkite.com/docs/apis/rest-api/builds).
* Problems about WebHook: In the current foreseenable development process, WebHook might be an important part to improve the user-friendiness of application on GitHub. I would read the following documents: [GitHub WebHooks | WebHook Events and Payloads](https://docs.github.com/en/webhooks-and-events/webhooks/webhook-events-and-payloads) and [BuildKite WebHook | Build Events](https://buildkite.com/docs/apis/webhooks/build-events).
* Another implementation: I'm familiar with GitHub workflow_dispatch, which is a potential substitute.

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
* Git (Expert to some extent: [My GitHub Profile](https://github.com/skyleaworlder))
* Yaml (Intermediate)
* TypeScript / Node.js (https://github.com/skyleaworlder/MySQL-Diff)
* In fact, I can use various programming languages, from lisp (FP) to ruby (OOP totally), from Java (static & strong typing), C++ (static & weak typing), Python (dynamic & strong typing) to JavaScript (dynamic & weak typing) and from Go (interface-oriented) to Scala (multi-paradigm) and so on.

## Availability

I do not have other time-consuming jobs during my GSoC phase. I'll devote more than at least 21 hours per week. And I'm not in the habit of going out during weekends, playing around with friends and spending lots of time on games and short-video platforms. (Yes, there is no TikTok, Ins, Twitter, Bilibili, games and any other apps on my smart phone.) If time is still not enough, I think that time is like a sponge, there will always be a squeeze.

## Future Plan

If my proposal was accepted, I think that building a bot continuously is a good idea, and I'm willing to integrate more features on it. What's more, due to the fact that this project is a tool towards developers, there must be some points that can be polished in the process of using. So I'm also willing to update my project to adapt users' requirements.

## Reference
