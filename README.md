# GSoC-2023 FluxML

记录人生第一次 GSoC 申请经历（说不定是次失败的经历）

## Timeline

* ~~FEBRUARY 22, 2023 2:00 AM
    Org Notification Date
    Future phase~~
* ~~FEBRUARY 23, 2023 2:00 AM
    Accepted Orgs Announced
    Future phase~~
* ~~MARCH 21, 2023 2:00 AM
    Contributor Proposals Open
    Future phase~~
* ~~APRIL 05, 2023 2:00 AM
    Proposal Deadline
    Future phase~~
* ~~APRIL 28, 2023 2:00 AM
    Proposal Ranking Deadline
    Future phase~~
* ~~MAY 03, 2023 11:00 PM
    Slot Allocation Deadline
    Future phase~~
* ~~MAY 04, 2023 2:00 AM
    Projects Announced to Orgs
    Future phase~~
* ~~MAY 05, 2023 2:00 AM
    Accepted Projects Announced~~
* May 29
    Coding officially begins!
* July 10 - 18:00 UTC
    Mentors and GSoC contributors can begin submitting midterm evaluations
* July 14 - 18:00 UTC
    Midterm evaluation deadline (standard coding period)
* July 14 - August 21
    Work Period | GSoC contributors work on their project with guidance from Mentors
* August 21 - 28 - 18:00 UTC
    Final week: GSoC contributors submit their final work product and their final mentor evaluation (standard coding period)
* August 28 - September 4 - 18:00 UTC
    Mentors submit final GSoC contributor evaluations (standard coding period)


5.29 正式开始，8.28 正式结束，3 个月整，350 小时意味着每天 3.8 个小时，按道理说这对我来说几乎是不可能的。如果放开到 5.4，那平均下来也需要 3 个小时。

## Note

### 2023-02-19

今天起得很晚，五点多了才去实验室。不过今天也是第一天知道 idea list 里面的具体内容。之前说实话有点理解错了，害我自己废了不少时间。

晚上比较不错的是，我下了一堆成功印度老哥们的 proposal，看了下感觉也就在 12 页左右，暂时没看到特别多的。我觉得 12 页有点偏少，可能是他们还申了其他项目。我大概率是盯着这一个项目来了。只能说加油写。

### 2023-02-20

下午看了下 GitHub REST 和 WebHook API，感觉可以从 workflow dispatch 的 inputs 入手，把 pr id 通过 inputs 传到另一个 repo 的 workflow 里面。

晚上躺在床上列了一下 proposal 的大纲。我感觉我还是得尽可能多写一点，上次申 OSPP 就是因为时间不够，调查不充分，solution 不够完整，没给 mentor “我能做完” 的想法。GSoC 相较于 OSPP 是全球竞争，来自印度的老哥们真的是力中暴力。

### 2023-02-21

今天回家的路上突发奇想，话说 workflow 的 yaml 是不是可以到处用 env 啊？话说那些 step 的 name 是不是也可以用 env 来插值？这样的话 workflow 执行完的 hook 我再调一个查询 workflow 详细信息的 API，岂不是就拿到从触发 repo 通过 inputs 传过来的 pr id 了吗？这个明天得好好调查下。

今天晚上回家写了一点点 proposal。我还是希望能在 3.21 之前把 proposal 写出来。这个时间有点紧，因为我还要做 demo 来验证自己的思路，很可能我的思路不是很正确，一定要弄出一个可行性高的方案。

### 2023-02-25

今天凌晨的时候参加了下这周的 weekly。和之前想的不一样，idea list 里面的 “Benchmark tool” 是一个 CI agnostic tool，我还以为只是简单地调度就可以了。这么看的话需要好好总结一下触发流水线需要的操作。也就是说现在要好好学习下 BuildKite 的使用，尤其是类似 pipeline variable 之类的 feature，看看有没有什么传参解决方案。

### 2023-02-27

今天有个好消息，就是我成功地写了个 GitHub app 来根据 issue comment body 来跨仓库调 workflow_dispatch，这使得我可以更加灵活地处理 GH 流水线这一侧的行为。但是还有一个问题没有解决——comment action 由于跨仓库评论，需要 PAT 而非 GITHUB_TOKEN，因此发出的评论是根据 PAT 所有人而非 bot 本身来鉴权的，也就是说发出评论的人是触发 app 的评论者，而非 bot account。

晚上又看了下 BuildKite，这两天再好好学习一下。3.20 号开始提交 proposal，算下来我的时间也就是 3.4-3.5 + 3.11-3.12 + 3.18-3.19。

### 2023-03-03

前天和昨天简单用 julia 连了几个 BuildKite 的 REST API。不得不说 GitHub.jl 的作者真是不错，看代码我学到了很多东西。

今天主要是又写了一部分 proposal —— continued involvement，workplan 和 contingency 部分。算是又糊完了其中不小的篇幅。

另外，今天是[上次](#2023-02-27)所说的写 proposal 的剩余时间段中的第一段。感觉要写的东西逐渐成型，今天下午给 mentor 在 slack 发了我的一些问题，明天再看看有没有回复。如果得到的回复是比较肯定的答案，那我觉得 proposal 的 implementation detail 也可以着手落笔了！并且这样的话，我的 workplan 就算没有白写。（毕竟现在什么都还不确定，只能说是搭个架子）

### 2023-03-04

今天把之前写的 proposal 往 google docs 上面誊了一下。proposal 的写作周期拉得有些长，可能最后还要统一改一下，不知道未来有没有时间。

我想未来一周内我要再努点力，好好调研下相关代码，尤其是 “PkgBenchmark.jl / BenchmarkCI.jl” 以及 “GPU speed center / TaylorDiff.jl” 对数据的 upload 还有 “FluxBench.jl 和 FluxML 中的测试”。总结起来也就是：

* 项目的最终形式：如何构造成一个工具；
* 项目的输出；
* 项目使用的内容。

很有可能 issue re-comment 是不必要的。这些都要尽可能在 3.10 前准备好，以便在 meeting 上面问。

### 2023-03-10

只能说比较焦虑，因为我在 slack 上面发了消息，过了差不多一周，两位 mentor 还是没有回复。今天晚上按道理说是双周会，但是看了下 zulip，结果看到两位 mentor 因为太忙了所以对取消本次双周会达成一致。泪目。

不过同时我也确定了一件事——mentee 人选还在考虑中。

### 2023-03-11

今天凌晨我重新写了一份根据目前想法设计的系统。mentor 说比较建议我发他 proposal，哪怕我 proposal 还没写完。

我直接一个 Google Doc 发过去，很快嗷。不过下周我也变得好忙了。唉，他们俩不忙的时候我很忙，我有时间的时候他们没时间。

### 2023-03-12

今天测试了一下 develop，发现这个功能就是个废物。感觉不如 add。不过拖 develop 拉胯之福，我想明白了设计方案，感觉可以开写了。另外今天还调研了一下 BuildKite，发现确实不能用 GitHub 的 event 去触发。

回房间之后我关于 event 发了些消息给 mentor，他说 BuildKite 那边不着急做也可以，那我是非常高兴的了。这么说，proposal 理论上可以马上写完了。我这两天一定要尽快冲一波！

### 2023-03-15

这三天疯狂写 Proposal，本来我说我没什么时间的，结果反而写得飞快。

前几天我把我的 draft 给了 Brain 和 Kyle 看，然后说未来如果有大的改动会在 slack 上面同步，结果这几天我每天都写一些 implementation 部分。所以我每天都在 slack 上骚扰他们哈哈哈。

### 2023-03-17

我的 proposal 写的差不多了，Kyle 今天浏览了几乎全文，并且修改了 introduction 部分的不少语法错误（其实主要是定冠词和术语）。我计划明后两天好好读一读自己的 proposal，说真的，我自己都还没有完整地读下来一遍。现在 proposal 已经差不多 40 页 Google Docs 了。

### 2023-03-27

03-21 是提交 proposal 的第一天，我准时地把 proposal 正式地交给 Brain 和 Kyle 阅读。Brain 说：“Looks really good!”，到了今天，Kyle 也说：“everything looks good to me”。

### 2023-04-07

今天是 FluxML 的双周会时间，我上线去问 Kyle 有没有什么要修改的。可惜我英语不是很好，我听到 Kyle 貌似说了句："I've never seen a proposal like yours." 早知道当时应该录音下来慢慢听的，或许稳了吗？我感觉应该是吧？

之前咨询过一位 GSoC'22 FluxML 的选手，他说他当时就觉得自己稳了，因为他在还没有公布人选前已经开始做很多事情了。我这个项目是需要另起一个仓库，所以没法提前做，但我寻思我应该至少过了 org 这一关，主要还是看 Google 那边怎么处理吧。

### 2023-05-06

泪目了，被选上了。

### 2023-05-07

这两天开始考虑之前没有想明白的地方，就是这个 benchamrk 的 code 到底该怎么组织。今天思考的具体细节看 [2023-05-27](Solution/2023-05-07.md)。我看了下 scikit-learn 的。他们是用 asv，这个东西是 python 的，julia 这边用不了。但等到 push 到 JuliaGPU Center 的话也大同小异。

* 按照 scikit-learn 思想的话，也就是为每个 FluxML 的仓库写一个 *.jl。但是这样的问题在于没有办法形成坐标系；

### 2023-05-09

最近两天在看 Functors / Optimisers / OneHotArrays 这三个小仓库。不得不说 Julia 这语言的表达能力就是强，Base 里面提供的东西就是多，OneHotArrays 里面这个 find_val 居然可以这么实现？

接下来说点对于这三个仓库的看法：

* Functors 应该没必要做 benchmark，其核心就是一个 functors 和 @functor。
* Optimisers 今天咨询了一下 Kyle，他说是由于历史原因才导致在 Flux.jl 也有实现。那我个人感觉只要测 Optimisers 里面的实现就可以了。
* OneHotArrays 不必多说，只需要测 onehot / onehotbatch / onecold 就可以了。
