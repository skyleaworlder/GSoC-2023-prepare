# idea list 解读

## Description

```english
Create a benchmarking tool for the FluxML ecosystem that we can invoke on demand from PRs. This project will require previous experience with training machine learning models at a "low-level" (i.e. without the use of tools like PyTorch Lightning).
```

* 希望能够在 PR 时触发。（运用 GitHub Actions 的 PR hook，初期应该不需要机器人）
* 这里的 demands 或许表明后面也要写个机器人，因为在 PR 中可能需要指定 commit id 再跑 benchmark，但是问题不大。

```english
FluxML's machine learning stack is distributed across many packages, and each package is designed to function as independently as possible.

This is done to maximize code-reuse across the Julia ML ecosystem.
```

* 这是最大的问题，也是需要额外写一个 FluxBenchmarks 的根本因素。julia 语言的特性和相对 OO 语言特殊的项目组织方式与编程方式，使得聚合不同操作有些困难。
* 并且 julia 的动态插桩支持有限，且容易受到 julia core 的更新影响。

```english
As a result, it is challenging for us to quantitively determine the performance impact of code changes without manual testing.
```

* 这里的 `As a result` 后面接的话并不算是最重要的结果。
* 但是这里提到的 “不能在非人工测试的情况下确定 code change 造成的性能影响” 也确实是一个问题。因此需要一个自动化工具，通过指定 commit id 来与现有 PR 进行比较，而且是统一环境（Actions）的比较。

```english
The goal of this project is to develop a FluxML-specific benchmarking package.

The package should allow us to install specific commits of various packages across the FluxML stack, then run a benchmarking suite.

The test suite will include low-level operations like convolution or simple gradient calls, as well as complete end-to-end examples like a full forward/backward pass of Metalhead.jl models.
```

* **要求一：写一个 julia pkg，通过指定 commit id 来构成 FluxML stack，此后执行 benchmark suite 中的 performance test**。
* **要求二：test suite 是人写的。需要包含**：
  * conv / gradient call 等 low-level 操作；
  * metalhead 中那种 **综合完整** 的例子。
* 于是这里出现了一个问题：究竟是把所有 repo 的 benchmark 都写在一起，还是用不同的文件夹分开，对于不同的 repo 都跑不同的 benchmark。诚然，通过 benchmark group 可以将二者合并，但是在具体的实现上仍旧略有差别。

```english
The ideal candidate should have experience with multiple ML task setups such as vision, autoregressive language modeling, time series forecasting, etc.

Furthermore, some experience with Github Actions and continuous integration (CI) is suggested.
```

* **要求三：懂一些 vision / time series 的 ML 项目配置**；
* **要求四（这个没问题）：懂一些 GitHub Actions 和 CI**。

## Prerequisites

* 熟练掌握 Julia；
* 熟练掌握 Github CI / GH Actions；
* 有一类以上的机器学习 stack 应用经验 (e.g. image classification, autoregressive language modeling, etc.).

额外要求：

* BenchmarkCI.jl
* JuliaGPU speed center
* TaylorDiff benchmarking site

## Contribution

```english
A new FluxML package, FluxBenchmarks.jl, that will perform configurable benchmarking across our ML stack.

Github Actions integration for FluxBenchmarks.jl to invoke the tool from PRs.

A benchmarking suite that will build your experience with different types of ML models and operations across the stack.
```

* 写一个新包，名叫 FluxBenchmarks。
* 用 GitHub Actions 来触发 FluxBenchmarks 对 PR 的应用。
