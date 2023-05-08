# Benchmark tooling for common models and operations

Google Summer of Code 2023
NUMFOCUS FluxML Project Proposal

Jiageng Li / skyleaworlder
skyleaworlder@outlook.com

## Project Introduction

FluxML is a deep learning stack written in 100% julia code, which aims to provide high-speed and light-weight abstraction of GPU, auto-differentiation and deep learning model composites.

In other deep learning frameworks, like Pytorch and Tensorflow, written in C++ as core and Python as user interface, most of them have already implemented their benchmark or profile system:

* Python provides powerful language features. Almost all of the current deep learning frameworks written in Python tend to make full use of object-oriented and some other language features. (e.g. magic-method mechanism plays an major role in Tensorflow Profiler)
* Other frameworks tend to use a single repository, which makes the profile system much easier to access required data, from calculation of the gradient to execution of high-level layers. (Both Pytorch and Tensorflow implement an event list in their own system, which is able to receive events sent from the hook functions corresponding to the locations before and after important operations)

Due to 100% julia code in all essential repositories (e.g. Flux.jl, NNlib.jl, Zygote.jl, etc.) and good adherence to julia's best-practice and design patterns, FluxML does provide well-designed APIs for julia developers and own enough performance on model training. However, FluxML might have to overcome some difficulties in profiling, which is precisely because of aforementioned advantages:

* FluxML tends to split different layers of deep learning framework into different repositories, which has benefits on code reuse across the Julia ML ecosystem, rather than FluxML only. Without "mono-repo" architecture, the complexity of benchmark system design has increased rapidly.
* Julia also supports some black magic: meta-programming through macro and runtime dynamic instrumentation through LLVM IR, and these technologies have specific useful abstraction and implementation of utilities, like MacroTools.jl and IRTools.jl. However, existing packages still have a long way to go, when it comes to stability and power of functionality.

This proposal will introduce a FluxML-specific benchmark tool used to adapt current FluxML community requirements, which contains GitHub Actions workflows triggered when PR opened, upload judgment data when related workflow running and comment functionality triggered after benchmark workflow finished. Additionally, This project will also create benchmarks for each essential repository in FluxML.

## Major Goal from Idea List

To make my proposal clearer, this topic plans to restate the contents of the idea list and extract the core requirements.

Workflows need to be triggered with the given PR thread.
"Demands" mentioned here perhaps means that not all PR need to run benchmarks. It should provide an interface for reviewers.

This is the most important reason why FluxML cannot embed an event list as Pytorch and Tensorflow.

Hence, an automatic tool is needed, which should support running benchmarks with the same number of cores / RAM (these can be provided by GitHub Actions) and judgement between any given commits.

To implement a new julia package named "FluxBenchmarks.jl", which maybe support build FluxML stack by the specific reasonable version of each repository in FluxML.

To write test suites, which should include low-level operations like Conv, and complete examples like ResNet in Metalhead.jl.
So there is an issue whether to put all the benchmark code into a single repository or not. It needs more discussion.

* If not, PkgBenchmark.jl and BenchmarkCI.jl DO NOT support the version which doesn't contain the "benchmark/benchmarks.jl" file and "SUITE". This doesn't satisfy requirements in the idea list.
* If so, another repository perhaps named by "FluxBenchmarksCode.jl" or another branch perhaps named by "benchmark" in "FluxBenchmarks.jl" is required.

And I’ll elaborate on all the questions and propose my solutions to each question later.

## Related Technologies Introduction

### 1. BenchmarkTools.jl /  PkgBenchmark.jl / BenchmarkCI.jl

BenchmarkTools.jl is a toolkit to make running benchmarks easier. “BenchmarkGroup” and “@benchmark” are widely used.

PkgBenchmark.jl is based on BenchmarkTools.jl, which provides “benchmarkpkg” and various useful struct like “BenchmarkResult” and “BenchmarkJudgement”. PkgBenchmark.jl can run benchmarks only with a “Module” input. But it’s also because of this that PkgBenchmark.jl requires a “benchmark/benchmarks.jl” and a “SUITE” variable defined. [17]

BenchmarkCI.jl is listed in the idea list, which is based on PkgBenchmark.jl and can be called in GitHub Actions or some other CI platform easily with less code and less configuration. It inherits all of the shortcomings of PkgBenchmark.jl, but is easier to use because of its higher level of encapsulation. [12]

### 2. GitHub Actions

GitHub Actions is a DevOps platform embedded in GitHub, which makes it easy to automate all software workflows, now with world-class CI/CD. Build, test, and deploy code right from GitHub, and makes code reviews, branch management, and issue triaging work the way users want.[1]

In GitHub Actions, users can define workflows to do integrated testing, static analysis, packaging and also benchmarking. The most powerful part of Actions is GitHub Marketplace, which shares lots of "action" GitHub users or GitHub stuffs develop.

FluxML has defined several workflows to run tests and get coverage reports, using "setup-julia", "julia-runtest", "cache" and some other small but useful actions maintained by julia-actions organization.

### 3. GitHub REST API and GitHub Webhook API

GitHub provides a number of useful RESTful APIs, the most important for this project being the workflow and issue parts. The APIs of workflow allow developers to trigger the pipeline directly, and the issue APIs allow us to re-comment in the original PR thread.

The Github webhook enables GitHub to post requests to a predetermined target address after a specific action has been executed. This is widely used in the development of github apps, and it's the most suitable and suggested way to listen event triggered by issue comments and PR comments (also included in the issue.comment event).

### 4. BuildKite (extra)

BuildKite is another DevOps platform, which is able to connect GitHub repository or organization with their maintainer's permission conveniently. To use BuildKite, the project can create its visual step pipeline or yaml pipeline. If it is a GitHub project, developers don't need to create the corresponding pipeline on BuildKite website, because BuildKite provides a "pipeline-upload" plugin to fetch .buildkite/pipeline.yml from GitHub.

Instead of running jobs on cloud servers provided by the enterprise of the platform, BuildKite allows users to register their own agents, which are small, reliable and cross-platform build runners that run automated builds. As a pure platform, Buildkite never accesses users' code, and does not maintain any agents, so users need to install and run agents on their own infrastructure. [2]

Julia projects that need GPU resources to test and verify, now almost utilize agents provided by the JuliaGPU community, including FluxML. [3] and [4].

### 5. BuildKite REST APIs and BuildKite Webhook (extra)

BuildKite provides more easy-to-use APIs. (e.g. clear RESTful API definition and sufficient information in response body) A new "pipeline build" can be created as long as the "API Access Token" of the organization where the pipeline is located is obtained.

And the same as GitHub, BuildKite also posts requests after executing specific actions. In the settings, it's much easier to specify the target address to which the requests will be posted. BuildKite presents several demos on GitHub to show how to utilize webhooks. [5]

## Implementation Details

As for the details of the whole project, I’d like to present the architecture diagram.

According to the diagram, I’ll introduce my implementation design in three parts, which are “workflow trigger”, “FluxBenchmarks.jl details” and “potential wrappers”.

### Workflow trigger

In GitHub Actions, we developers usually use “push” or “pull_request” as trigger events. For example, the contributor submits the pull request to the upstream repository, which is going to trigger the corresponding type of webhook and then Actions run the specific workflow automatically.

However, “push”, “pull_request” or some other normal events cannot satisfy current requirements. We would like to run benchmarks when the pull request comes, but if we use “pull_request” as the event, its workflow would always run when the contributor submits a pull request, which may run out the GitHub Actions quota of the organization.
Hence, other trigger events or some specific activity types can be taken into consideration.[6] 

* Label: “pull_request” can be a good event. “created” is not a good enough activity type, but we can use the “labeled” activity type. The ideal corresponding solution is to attach on the pull request thread a brand-new label, which can be named as “type/benchmark”.
  
  The “label” object is included in the webhook request of “pull_request.labeled”. So in the workflow definition, we can easily use “${{ github.event.label.name == ‘type/benchmark’ }}” as the “if-condition”. [6,7] You can check this in 1. Workflow definition yaml.

* Issue_comment: “issue_comment” can also be a good choice. We can declare that only specified maintainers can cause the workflow run to execute to a specific location to run benchmarks. As for the activity types, both “created” and “edited” are good choices.

  The “comment” object contains the “body” field. So in the workflow definition, we can use “${{ startWith(github.event.comment.body, ‘xxx’) }}” and “${{ github.actor == ‘xxx’ }}” to distinguish runs. [8]

  Using GitHub Actions Expressions, we can indeed extract our needed runs, but Expressions always tend to execute unexpectedly. Actually, building a GitHub Bot / GitHub App can be a good choice.

  Probot is a kind of framework to help developers to build their customized GitHub Bots. I have built a simple Probot example and made it use GitHub RESTful APIs successfully. You can check this in 2. Probot example.

Of course, building a bot is not a necessary way. Here I just show I’m able to use Probot to polish this project and promote user experience. But now I think it can be an optional target.

### FluxBenchmarks.jl details

#### 1. Clone benchmark code

When it comes to FluxBenchmarks.jl design, the most important part I think is the way to get benchmark code. But before I propose my ideal solution of code cloning, the way that the code is organized is something that needs to be discussed first.

I plan to create a repository named “FluxBenchmarkCode.jl”, which will dedicate to store benchmark code, because of the following facts:
As for BenchmarkCI.jl, which is one of the references provided for candidates in the idea list, it requires developers to maintain a folder named “benchmark” and a test-suite which must be named “SUITE”. [12] In addition, BenchmarkCI.jl uses “git checkout” to check out the code from git history, which means that it cannot run benchmarks on those commits where you haven’t added the “benchmark” folder and provided a “SUITE”.

If we choose to add a benchmark folder into each essential repository, we cannot do integrated tests easily. And the same thing, distributed repositories, (I know it’s just a kind of code style or preference) has already led to the difficulty in profiling.

(The way to organize benchmark code is various. Here, I present a kind of organization, which puts all the BenchmarkGroup definitions in benchmark code repository. Then developers can use environment variables to select the parts they want to run.)
On the basis of previous discussion, here I present the easiest way to clone code:

Run “git” command directly: I refer to BenchmarkCI.jl, which defines a tool function named “git” and passes command arguments to execute.

#### 2. Create a new environment

Pkg.jl provides the “activate” command. So we can place the “Project.toml” file into FluxBenchmarkCode.jl.
“Pkg.activate” and “cd” should be called both to create a new environment.

#### 3. Install dependencies

Before we talk about dependency installation, I’d like to present the current dependency graph of the FluxML stack. [13]

If we view “Flux.jl” as the top point, we can get the above graph.

And if we consider “Metalhead.jl” and other “applications”, we can get the above graph.

But in short, we can know that the FluxML stack is not too sophisticated to manage.

In Pkg.jl, it provides the “add” command to install dependencies. But there is a detail that conflict / exception only occurs if developers “add” dependencies from top down. If you “add” dependencies from down up, Pkg.jl will help to update out-of-date dependencies, instead of throwing an exception.

Hence, FluxBenchmarks.jl must maintain the relationship of dependencies, and install the dependencies layer by layer.

#### 4. Run benchmarks

In order to judge two benchmark results, it’s required to install two different sets of dependencies. “BenchmarkTools.jl” and “PkgBenchmark.jl” provide various useful functionalities, like “@benchmark”, “BenchmarkGroup” and so on. We can learn or reimplement “BenchmarkResult” and “judge” to satisfy our own requirements.

You can check the code here.

#### 5. Push the report to website

In the idea list, “JuliaGPU speed center” and “TaylorDiff” are listed. I noticed that there is a previous repository named “FluxBench.jl”. And this repository (also CUDA.jl) uses the following code to upload data. [14,15]

There is another way to store data. We can create a new branch named “result” in “FluxBenchmarkCode.jl”. We can add an action in the benchmark workflow to ensure the benchmark results are uploaded when the benchmarks have finished.

### Potential wrapper or advanced functions

#### 1. GitHub App

Mentioned above, not more.

#### 2. BuildKite

During my preparation, I read its API docs, had an understanding of some specific concepts, used my PC as a buildkite agent to run CI pipeline builds and tested functions in this repository to make sure they could and would work, which got me much more familiar with the BuildKite platform. And I created a repository, [15] which can provide a bit of abstraction when calling BuildKite APIs to some extent.
If the BuildKite part are integrated into FluxBenchmarks.jl architecture, the whole architecture would be like:

#### 3. GitHub PR thread comment

Although we plan to upload benchmark results to a website like the JuliaGPU speed center or a repository, I think it’s also required to send a comment, after the benchmark has finished, to the PR thread triggers the benchmark pipeline.
So we can use an action used to create a comment in a given PR thread. [17] You can see the results here.

## Code Snippets or Existing Demos

1. Workflow definition yaml

2. FluxBenchmarks.jl skeleton

I think this is the MOST IMPORTANT part in my proposal. I place it here only due to the contextual logic. Here I present a simple demo, (maybe not very reliable, but executable and clean I think) to illustrate my thoughts.

What’s more, I’ve run the following code and I also present its results for you (including clone benchmark code / create a new environment / install dependencies / run benchmarks).
The only problem with the following code I think is that it’s too simple and many exceptions and unexpected behaviors are not considered.

Dependency, a much simpler “PackageSpec”, is a struct used as an interface, which will dovetail nicely with our requirements for dependencies installation. (Here I don’t want it to have so many fields like PackageSpec.)

Function “setup” is to initialize the benchmark running conditions, including cloning the code repository, creating a new environment and adding dependencies.

Function “teardown” is to destroy the conditions, including removing dependencies and switching back.
The “setup” and “teardown” can be used together and multiple times like this:

Here I run them in REPL:


### 3. Probot example

You can check this example in three repositories:
A bot built with Probot (code) (https://github.com/Eternal-Night-Archer/trigger-bot). [9]

A PR comment triggers “issue_comment.edited” (the repository to which my GitHub App / GitHub Bot listens) (https://github.com/Eternal-Night-Archer/BenchmarkTrigger/pull/1#issuecomment-1439580741). [10]

A workflow run triggered by the GitHub Bot / GitHub App automatically (https://github.com/Eternal-Night-Archer/BenchmarkData/actions/runs/4280428143/attempts/1). [11]





### 4. BuildKite.jl (Incomplete | WIP)

https://github.com/skyleaworlder/BuildKite.jl

### 5. Use the github-action account to comment

I’ve experienced this action in https://github.com/Eternal-Night-Archer/BenchmarkData/actions/runs/4280428143/workflow. But since I use PAT (Personal Access Token) instead of “{{ GITHUB_TOKEN }}”, it seems that I posted a comment by myself in https://github.com/Eternal-Night-Archer/BenchmarkTrigger/pull/1#issuecomment-1445917917. I pass my PAT in, only in order to enable this action to have permissions (issue comment) to the other repositories.

Actually, this comment is generated automatically by the “create-or-update-comment” action. If I don’t pass my PAT (“create-or-update-comment” action use GITHUB_TOKEN by default), it will use the “github-action” account like this:







## Workplan

### 1. Community Bonding Period (May 4th - May 28th)

* Learn more about FluxML history and original infrastructure.
Discuss project implementation and expected representation with Mentors more precisely and deeply.
* Spend more time and spirit on documentation. Figure out one feasible solution to fulfill project expectations.
* Acquire permissions of project related repositories and continue to write code to access open APIs of GitHub and BuildKite successfully.
* Continue to attend FluxML-Community-Call-Minutes.

### 2. Code Phase 1 (May 29th - Jul 10th)

Here I only list my current work plan, the specific arrangements can be changed according to the actual situation at the time.


Week
Tasks
Targets
Week 1-2
(May 29th - Jun 11th)
Initialize benchmark code repository. 
Discuss and determine workflow definitions and FluxBenchmarks.jl calling convention.
Initialize a benchmark code repository.
The target workflow.
The calling convention of FluxBenchmarks.jl.
Week 3-4
(Jun 12th - Jun 25th)
Write benchmark code.
Develop functionality of benchmark code loading.
Develop functionality of dependency installation.
FluxBenchmarks.jl supports code download and dependency installation.
Week 5-6
(Jun 25th - Jul 10th)
Write benchmark code.
Develop functionality of running benchmark groups and judgement.
FluxBenchmarks.jl supports benchmark running and judgement.



### 3. Code Phase 2 (Jul 14th - Aug 21st)

Here I only list my current work plan, the specific arrangements can be changed according to the actual situation at the time.


Week
Tasks
Targets
Week 7-8
(Jul 14th - Jul 27th)
Polish code and export judgement reports into widely applicable format.
FluxBenchmarks.jl supports reports uploading.
Available workflows.
Week 9-10 
(Jul 28th - Aug 10th)
Use BuildKite webhook to listen to the build.finished event and utilize action with comment ability.
Detect workflows / pipelines finished the event correctly.
Maybe some extra negotiable enhancements. (BuildKite support)
Week 11 
(Aug 11st - Aug 21st)
Display benchmark results. Re-comment original PR thread.
Maybe some extra negotiable enhancements. (Multiple ways to display benchmark results)



### 4. The Last Week (Aug 21st - Aug 28th)

In the last week, I hope I would have already finished all of the coding job. But to be safe, there might be some unexpected cases which would make a significant impact. So this week I plan to put the maximum focus on the project. (Maybe maximum means “70 hours this week”)

* Fix bugs and process unexpected behaviors.
* Add the inadequate functionalities.
* Make up the documents.

## Major Challenge Foreseen

Even if I’ve worked with Pkg.jl for a while, I still don’t think I’m a Pkg.jl expert. I think there might be some problems for me to deal with when using Pkg.jl.

Designing a good benchmark tool for a specific scene is still a challenge:

* Error process should be considered comprehensively.
* Tradeoffs between technology and design are everywhere.

## Contingency

Because I only introduced some code snippets in this proposal, there is still a possibility of infeasibility for this project. Here I would like to present corresponding potential solutions for each challenge mentioned in the above topic.

* Problems about GitHub Actions: Now I'm familiar with GitHub API Docs. This project would have a strong connection with "Issue comments" and "Workflows" events, which are documented in Workflows docs.
* Problems about Pkg.jl: I think I can solve the problem by consulting the documents or testing in small demos.
* Another implementation: I'm familiar with GitHub “workflow dispatch”, which is a potential substitute.
* Problems about BuildKite: Now I'm also familiar with the BuildKite API to some extent. This project would have a connection with "Build", which is well-documented in Builds API.
* Problems about WebHook: In the current foreseeable development process, WebHook might be an important part to improve the user-friendliness of application on GitHub. I would read the following documents: GitHub WebHooks | WebHook Events and Payloads and BuildKite WebHook | Build Events.

## CV / Related Experience

GitHub username: skyleaworlder
Name in the real world: Jiageng Li (李佳庚)

Education:

* Tongji Univ. Dept. CS, B.S. Eng. (2018-2022)
GPA: 4.64 / 5.00; Rank: 1 / 24
I am Outstanding Shanghai Graduates in 2022. (Top 0.3% national-wide)
I got National Scholarship in 2020. (Top 0.2% national-wide)
* Fudan Univ. SE Lab (2022-2025 expected)
TA of Software Quality Assurance and Testing.

Internship:

* Bytedance Inc. DevOps Engineer
I have a deep understanding of the pipeline concept in DevOps platform because I exactly developed the pipeline and template in DevOps platform.
* Honor Device Inc. Solution Engineer
I developed multiple useful tools (especially git) to support system developers to handle difficult scenes.
* SGCC (State Grid Corporation of China) Front-end Developer
I developed an engineering evaluation project for SGCC.
* Apache/shenyu GLCC Mentee | Contributor
GLCC is also an activity about OSS.
I proposed several new GitHub Actions workflows to publish docker images and documentations.
  * https://github.com/apache/shenyu/pull/3652
  * https://github.com/apache/shenyu/pull/3685
  * https://github.com/apache/shenyu/pull/3722
  * https://github.com/apache/shenyu/pull/3989
  * https://github.com/apache/shenyu-website/pull/619
  * https://github.com/apache/shenyu-website/pull/620

Leadership:

* TJ-CSCCG Founder & Owner
I led a team to provide LaTeX templates, and share experience of study, interview, examination and so on.


## Continued Involvement

In this chapter, I would like to introduce myself to you. At present, I'm a graduate student in the Software Engineering Lab of Fudan University. Although I just have been coding for five years, I view "building systems for developers with well-designed architecture" as my own mission and hold a firm belief that software engineering is the fastest way to enable the evolution of programmers.
Briefly, it's okay to develop a tool for ordinary people; but developing a tool for developers will bring much more sense of accomplishment for me.

## Related Work Experience

I have actively participated in open-source for 2 years. I have a little experience with events like GSoC. (I took part in GLCC as a mentee of apache/shenyu from July to September last year) But at the same time, I have to admit that I'm still an open-source novice, because I have no long-term experience with a large community till now.
I love GitHub, and I know many features of GitHub since I'm not a standalone player in GitHub; I maintained an organization previously, discovering and exploring lots of features (e.g. various Actions triggers, publish packages, use Project to manage my life, review others' PR, etc.).
I proposed my first PR to FluxML in Dec. 2022, and have a brief understanding of:
Flux.jl and NNlib.jl, which are two of the most important repositories in this benchmark project.
Workflow of nearly all repositories in FluxML.

## Prior Contribution to FluxML

* [Draft] Accuracy function: https://github.com/FluxML/Flux.jl/pull/2181
* [Merge] Reduce workflow warnings and other 10 similar PRs across FluxML community about GitHub Actions: https://github.com/FluxML/Flux.jl/pull/2173
* [Merge] Reduce lppool conversion: https://github.com/FluxML/NNlib.jl/pull/467
* [Open] Add LPNormPool to Flux.jl: https://github.com/FluxML/Flux.jl/pull/2166
* [Merge] Add lpnormpool to NNlib.jl: https://github.com/FluxML/NNlib.jl/pull/447
* [Merge] Update workflow to generate coverage for specific entries: https://github.com/FluxML/Flux.jl/pull/2136

## Language and Other Skill Stack

* Julia (I don't know how much I have mastered, but certainly enough)
* GitHub Actions (Expert to some extent)
* Git (Expert to some extent: My GitHub Profile)
* Yaml (Intermediate)
* TypeScript / Node.js (MySQL-Diff) 
* Actually, I can use various programming languages, (You can check my skyleaworlder repositories)
  * About language: from lisp (FP) to ruby (OOP totally), 
  * About typing: 
    * Java (static & strong typing)
    * C++ (static & weak typing)
    * Python (dynamic & strong typing)
    * JavaScript (dynamic & weak typing).
  * About design: from Go (interface-oriented) to Scala (multi-paradigm) and so on.

## Availability

I do not have other time-consuming jobs during my GSoC phase. I'll devote more than 28 hours per week. And I'm not in the habit of going out during weekends, playing around with friends and spending lots of time on games and short-video platforms. (Yes, there are no TikTok, Ins, Twitter, Bilibili, games and any other apps on my smartphone.)
If time is still not enough, I think that time is like a sponge, there will always be a squeeze.

## Future Plan

If my proposal was accepted, I think that building a bot continuously is a good idea, and I'm willing to integrate more features on it.
What's more, due to the fact that this project is a tool towards developers, there must be some points that can be polished in the process of using. So I'm also willing to update my project to adapt to users' requirements.

## Reference

* GitHub Actions: https://github.com/features/actions
* BuildKite Getting Started: https://buildkite.com/docs/tutorials/getting-started
* Discourse JuliaGPU CI Moving To BuildKite: https://discourse.julialang.org/t/juliagpu-ci-moving-to-buildkite/49925
* BuildKite Julialang Flux.jl: https://buildkite.com/julialang/flux-dot-jl
* LIFX BuildKite Build Light Node: https://github.com/buildkite/lifx-buildkite-build-light-node/blob/master/index.js
* GitHub Actions | Using workflow | Events that trigger workflows: https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows
* StackOverflow | Run Github Actions when pull requests have a specific label: https://stackoverflow.com/questions/62325286/run-github-actions-when-pull-requests-have-a-specific-label
* GitHub Actions | Learn GitHub Actions | Expressions | startswith: https://docs.github.com/en/actions/learn-github-actions/expressions#startswith
* skyleaworlder | trigger-bot: https://github.com/Eternal-Night-Archer/trigger-bot
* skyleaworlder | BenchmarkTrigger | Pull Request | Generate a simple reply: https://github.com/Eternal-Night-Archer/BenchmarkTrigger/pull/1#issuecomment-1439580741
* skyleaworlder | BenchmarkData | Actions | benchmark-test: https://github.com/Eternal-Night-Archer/BenchmarkData/actions/runs/4280428143/attempts/1
* tkf | BenchmarkCI.jl: https://github.com/tkf/BenchmarkCI.jl/blob/master/src
* FluxML: https://github.com/FluxML
* FluxML | FluxBench.jl: https://github.com/FluxML/FluxBench.jl/blob/master/src/FluxBench.jl
* JuliaGPU | CUDA.jl: https://github.com/JuliaGPU/CUDA.jl/blob/master/perf/runbenchmarks.jl
* Marketplace | create-or-update-comment: https://github.com/marketplace/actions/create-or-update-comment
* JuliaCI | PkgBenchmark.jl: https://github.com/JuliaCI/PkgBenchmark.jl/blob/master/src/runbenchmark.jl#L269
