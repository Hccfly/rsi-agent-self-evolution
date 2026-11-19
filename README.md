# RSI 的三条判据：一个拆解 Agent 自进化能力的框架

> 用它拆解 Hermes、OpenClaw 与 JiuwenSwarm，看清"自进化"到底进化到了第几层。
>
> 三个都叫"自进化"，但一个在记笔记，一个在管笔记，只有一个真的在改自己。

---

## 引子

2025 到 2026 年，"自进化 Agent" 成了最好卖的一个词。几乎所有开源的 agent 框架都在宣传自己会"从经验中学习""越用越聪明"。

但如果你真的去读代码，会发现它们做的事情差别极大：有的只是把这次的经验写成一个 Markdown 文件，下次塞进 prompt；有的在改自己的源码，跑 CI，提 PR；还有的在跑 AlphaZero 那套树搜索。

这篇文章想干一件事：把 "RSI"（Recursive Self-Improvement，递归自我改进）这个概念先还原清楚，然后拿 Hermes Agent、OpenClaw、JiuwenSwarm 三个真实系统做解剖，看清楚它们各自站在哪一层，以及这条路的尽头可能长什么样。

---

## 一、先把 RSI 这个词还原

### 1.1 一条六十年的思想线

"机器改进机器"不是新想法。

**1965 年**，I. J. Good 在《Speculations Concerning the First Ultraintelligent Machine》里写下了那句著名的话：第一台超智能机器将是人类需要发明的最后一个东西——前提是它足够听话，愿意告诉我们怎么控制它。同一篇文章里，他提出了 "intelligence explosion"（智能爆炸）这个说法。

**1993 年**，Vernor Vinge 在 NASA 的会议上把这条线推向公众，提出 "technological singularity"（技术奇点）：当技术进步的速度快到人类无法预测之后的事情时，我们就进入了奇点。

**2003 年**，Jürgen Schmidhuber 给出了第一个严格形式化的版本——**Gödel Machine**。它是一段能读取并改写自己源码的程序，但有一个近乎苛刻的约束：只有在**数学上证明了**这次改写会让期望效用变高之后，才允许执行改写。这是 RSI 的理论原型的巅峰，也是它第一次暴露出工程上的不可行——你没法给一个通用程序证明"改完之后会更好"。

**2007 到 2008 年**，Eliezer Yudkowsky 把讨论从"奇点"拉回到机制层面，提出 **recursive self-improvement** 和 **seed AI**：一个初始能力不强、但具备改进自身能力的系统，如果每次改进都能提升它改进自身的能力，就会进入正反馈。

**2014 年**，Nick Bostrom 在《Superintelligence》里把 RSI 系统化为通往超级智能的路径之一，并讨论了"正交性论题"和"工具性趋同"——也就是为什么一个只被设定为"做好某件事"的系统，会自发地去获取更多资源和控制权。

你会发现，这条线上真正稀缺的东西，从来不是"自我修改"这个动作，而是**改进的复利性**。

### 1.2 RSI 的三条判据

把上面的东西压缩成可操作的判据，大致是三条：

1. **改进对象是能力载体本身。** 改 prompt、改记忆、改技能文档，改的是"这次看到什么"；改权重、改架构、改训练管线，改的才是"它有多强"。
2. **改进放大改进能力。** 这是 RSI 之所以叫 "recursive" 的唯一理由。如果每次改进的收益是常数，那它只是"优化"，不是"递归"。
3. **闭环自主。** 人在环里做每一步决策，那叫工具；人类只负责按开关，那才叫自改进。

三条同时满足，才是 Yudkowsky 意义上的 RSI。而现实中的绝大多数系统，**一条都不完全满足**。

下面就用这套判据去量三个真实系统，看它们各自卡在哪一条上。

### 1.3 这个词是怎么被稀释的

2024 年以后，"self-evolving agent""self-improving agent" 的论文数量爆炸。一个 agent 只要能把这次对话总结成一段文字存下来，下次再读进去，就敢在 README 里写 "self-improving"。

这不是厂商在撒谎，而是**词义漂移**：学术语境里的 RSI 指的是能力本体的递归增强，工程语境里的 "self-evolving" 指的是**行为在上下文层面的持续适配**。两者中间隔着的，恰恰是 1.2 里的第二条判据。

所以下面我们不看宣传语，只看机制。

---

## 二、三个样本

### 2.1 Hermes Agent：把经验写成文件

Nous Research 在 2025 年 7 月以 MIT 协议开源的 Hermes Agent，官方定位是"唯一内置学习闭环的 agent"。它的闭环由四件事拼成：

**技能创建。** 技能以 `SKILL.md` 的形式存在 `~/.hermes/skills/` 下，被定义为"程序性记忆"（procedural memory）——对应认知科学里"知道怎么做"的那部分，区别于"知道是什么"的事实记忆。系统提示词会在三种时机推它写技能：一次多步工作流成功之后、从一连串错误里摸出可行路径之后、被用户纠正之后。写入走统一的 `skill_manage` 工具，`patch` 优先于重写。

**使用中精修。** 每轮对话结束后，会起一个后台 self-improvement review，在对话的**分叉副本**上跑——静默地存一条记忆，或者改一个技能。另有一个 curator 定期合并 agent 自己造的技能，不碰项目和外部技能目录。

**记忆持久化。** `MEMORY.md` 存环境事实和项目约定，硬上限 2200 字符；`USER.md` 存用户偏好和表达风格，上限 1375 字符。两者在会话开始时作为**冻结快照**注入，所以新写入的内容要到下一次会话才生效。会话本身存进 SQLite，靠 FTS5 全文检索支持跨会话回忆。

**用户建模。** 集成 Plastic Labs 的 Honcho，用一套辩证式的对话来持续修正对用户的理解。

设计上有一个细节值得注意：技能目录里可以带 `scripts/` 子目录，意味着**一条存下来的技能里可以包含后续会话会真实执行的代码**。这让"技能"这个词从"提示词片段"变成了"可执行资产"。写入时有 linter 扫可疑内容，但只警告、不阻断；默认不设写审批门。

最能说明问题的是对它的一次独立分析给出的结论：**用一个月之后，你用的还是同一个模型。** 能力增益全部来自每次都重新喂进去的上下文，参数一个字节都没动。

### 2.2 OpenClaw：把经验管起来

OpenClaw 的官方 Skill Workshop 几乎是同一套思路，但它把工程化做到了另一头。

`/learn` 把当前对话、文档、URL 固化成技能；同类任务的技能会被**合并成一个 umbrella skill**，被吸收的那些归档并打上 `absorbed_into` 标记——它在主动对抗技能膨胀，而不是放任增长。

它最有价值的设计是**三档自动化程度**：

- `auto`：后台改动立即生效，但每一条都会通告且可以撤销；另有 30 天未使用归档，以及每天一次的"技能节食"，把过大的技能拆成引用文件。
- `propose`：后台只出完整草稿，人工在 Control UI 里批准或丢弃。
- `off`：关闭后台，只保留显式的 `/learn`。

配合上完整的版本化——每次修改先存旧版本，`/learn undo <id>` 可以一键退回，restore 动作本身也会先存档，所以"撤销的撤销"也是可能的。

写入前还有一整套校验：frontmatter 规则、字节上限、支持文件限定子目录、路径与符号链接检查、安全扫描（含明文密钥的直接拒写）。

但边界同样清晰：所有改动都限于 agent 目录下的技能文本文件，**不碰核心代码，不碰模型权重**。

### 2.3 JiuwenSwarm：把"装置"拿去优化

前面两家优化的是"agent 下次看到什么"。JiuwenSwarm 多走了一步：它优化的是**决定 agent 怎么看东西的那个装置**。

这个项目里其实并行着三条完全不同的链路，非常容易被混为一谈。

**第一条：Skill 自演进。** 和 OpenClaw 几乎同构——5 轮任务自检或团队任务完成后触发，`evolution_reviewer` 子代理审查证据、产出结构化提案，再经审批写入技能目录的 `evolutions.json`。但它比前两家多了一个东西，每条经验带适应度字段：

```json
{
  "id": "ev_1234abcd",
  "score": 0.6,
  "usage_stats": {
    "times_presented": 0,
    "times_used": 0,
    "times_positive": 0,
    "times_negative": 0
  },
  "change": {
    "section": "Troubleshooting",
    "action": "append",
    "content": "读取相对路径前，先确认工作目录和候选路径。",
    "target": "body"
  }
}
```

这条经验被展示了几次、用了几次、正负反馈各几次，全在记录。这是给"变异"配上了"选择"的雏形，虽然信号还很弱。

**第二条：Auto Harness。** 官方文档开篇一句话就把层级说清楚了——目标是对 Harness 层实现"**后训练**"。

它的世界观是 `Agent = Model + Harness`：模型负责产出推理和行动意图，Harness 负责把这些意图放进一个受控的执行系统里。所以 Harness 是 agent 的"后半身"——提示词、工具集、安全护栏、技能模版。Auto Harness 让优化这件事本身自动化，分两条流水线：

- **Meta Harness**（通用底座，所有 agent 共享）：调研 → 评估现状 → 制定计划 → 独立 worktree 实现 → CI 验证（失败自动修复循环）→ 提交变更 → 提 PR → 人审查合入。
- **Expert Harness**（领域扩展，按需加载）：评估缺口 → 设计 → 并行开发 → 合并 → 生成 Package → 热加载生效，无需重启。

Meta 这条链路是真的在改自己的源码，仓库里确实有处理 GitCode issue 和提取 PR 链接的实现代码。它甚至能对标竞品特性——文档举的例子是"对标 Claude Code 的上下文压缩，自动吸收实现方案并提交 PR"。

**第三条：RSI 引擎。** 这是全项目里唯一敢直接叫 RSI 的东西，也是和前两家差距最大的一块。

引擎本体不在这个仓库里，而在上游的 `openjiuwen` 包中；`jiuwenswarm` 只是薄适配层。但从适配层和接口模型能完整还原出它的骨架：

- **树搜索**。节点有 `node_id / parent_id / iteration / type / adopted / score`，类型包含 `ADOPTED / REJECTED / PRUNED / PROVISIONAL`，报告里单独统计剪枝数 `pruned_count`。
- **PUCT 算法**。程序优化 Provider 直接继承自 `PuctProgramArtifactProvider`——Predictor + UCT，就是 AlphaZero 那套带先验的蒙特卡洛树搜索。
- **冻结基线**。新任务先测一遍基线（H0），之后所有候选都必须相对这个冻结基准提分，防止基线随迭代漂移。
- **两阶段晋级**。默认策略 `continuous_two_stage_v2`，分数区间 0–1：候选先在**每个目标 case** 上相对基线提分超过 0.05，再做一次独立的全量评估——每个目标仍须提分，每个非目标退分不超过 0.05，且全量平均分严格上升。工具和技能的实际调用、机器验证证据还要另外过检查。
- **三类优化对象**。`HARNESS`（agent 配置）、`PROGRAM`（程序）、`PAPER`（论文）。后两者不是写进上下文的文本，而是真实产物：论文走主题调研 → 实验设计 → 反思 → 报告生成的多智能体流水线，程序走打分卡和达标阈值。
- **Epoch 检查点**。`epoch_checkpoints` 让改进在任务内可以累积、可恢复、可回退。

一句话概括：**它不是"总结一下这次做得怎么样"，而是"生成一批候选，拿验证集打分，不够格的直接剪掉"。**

---

## 三、异同

### 3.1 同一个层：三家其实可以互换

把三家的 Skill 演进摆在一起看，会发现它们几乎是同一份设计的三个实现：

| 维度 | Hermes | OpenClaw | JiuwenSwarm |
|---|---|---|---|
| 存储 | `SKILL.md` + `MEMORY.md`/`USER.md` | `SKILL.md` + 版本归档 | `SKILL.md` + `evolutions.json` |
| 触发 | 成功后/出错后/被纠正后 | 后台 review + `/learn` | 5 轮自检 + 团队完成 + `/evolve` |
| 写入工具 | `skill_manage` | `skill_workshop` | `EvolutionStore` |
| 审批门 | 默认关 | `auto/propose/off` | `auto_save` |
| 回滚 | 无显式 | 完整版本化 | 归档 + rollback |
| 评价信号 | 模型自判 | 规则复核 + 人审 | 置信度 + 使用统计 |

**这一层没有本质区别，可以互相替换。** 差异只在工程成熟度：OpenClaw 的可审计性最好，Hermes 最轻，JiuwenSwarm 多了一个弱适应度信号。

### 3.2 分水岭一：有没有"选择压力"

进化需要三件套：变异、选择、遗传。

这三家在这一层都有"遗传"（技能跨会话保留）和勉强的"变异"（patch 一句话），**但 Hermes 和 OpenClaw 没有"选择"**。

Hermes 的后台 review 是在分叉对话里让模型自己判断"这次做得好不好"——没有外部验证器，没有 ground truth reward。一条技能被存下来，只证明它被用过，不证明它更好。结果就是把偶然成功固化成"真理"。

OpenClaw 用 rule-by-rule 复核和人工批准门补了一部分，但补的是"别写错"，不是"证明更好"。

JiuwenSwarm 是三家里面唯一有真正**适应度函数**的：冻结基线 + 打分卡 + 剪枝。候选达不到阈值就直接被剪掉，不进下一轮。这是从"积累"到"选择"的质变。

### 3.3 分水岭二：改不改代码

Hermes 和 OpenClaw 的写入边界非常清楚：记忆文件、技能文件、会话数据库。三家都有明确的"不改核心代码、不改模型权重"的表述。

JiuwenSwarm 的 Meta Harness 线打破了这条：它在独立 worktree 里改源码，跑 CI，失败了自动进修复循环，最后提 PR。虽然合入还需要人审，但**"生成代码修改"这一步已经闭环了**。

### 3.4 一张总表

| | OpenClaw / Hermes | JiuwenSwarm |
|---|---|---|
| 优化对象 | 上下文里的文本 | Harness 配置、源码、程序、论文 |
| 有没有评价器 | 模型自己判断 | 冻结基线的打分卡 / 验证集 |
| 有没有选择压力 | 没有 | 有（不够分就剪枝） |
| 有没有变异结构 | patch 一句话 | PUCT 树搜索，多候选并展开 |
| 改不改代码 | 不改 | Meta 线改源码并提 PR |
| 改不改权重 | 不改 | 仍然不改 |
| 典型上限 | 受上下文窗口和文件大小硬约束 | 受迭代轮数和人审闸门约束 |

### 3.5 L0 到 L4

用一个层级框架来定位，会更清楚：

| 层 | 内容 | 谁在这一层 |
|---|---|---|
| L1 | 记住事实（memory） | 大多数 agent |
| L2 | 记住程序（skills） | OpenClaw、Hermes、JiuwenSwarm 的第一条链路 |
| **L2.5** | **优化 Harness（prompt/tools/rails）** | **JiuwenSwarm Auto Harness** |
| **L3** | **改写自己的代码** | **JiuwenSwarm Meta Evolve** |
| L4 | 改写训练流程/权重，且加速 | 尚无 |

L2 到 L4 不是量的差别，是质的门槛。L2 的产物是**人类可读、可审查、可回滚的文本**；L4 的产物是**人类看不懂、不可逆的算力结构**。前者可以撤销，后者不能。这就是为什么两家都敢默认全自动写技能，而没人敢默认全自动改权重。

---

## 四、展望

### 4.1 真正的 RSI 已经出现了，但被关在"固定评测信号"的笼子里

2025 年出现了两个标志性系统，值得放在这里对照。

**AlphaEvolve**（Google DeepMind）是一个由 Gemini 驱动的进化式编程 agent，循环是：LLM 生成程序 → 自动评测器打分 → 进入程序数据库 → 下一轮生成。它在 Google 内部基础设施上实际跑出了结果——据官方博客披露：用新设计的调度启发式持续回收了 **Google 全网算力的约 0.7%**；一个矩阵乘法 kernel 提速 23%，带动 Gemini 训练时间减少 1%；在 50 多个开放数学问题中，约 20% 的情况超过了此前的已知最优解。

**Darwin Gödel Machine**（Sakana AI + UBC，arXiv:2505.22954）把对象换成了 agent 自己。它丢掉了 Schmidhuber 当年那条"必须证明改写有益"的苛刻约束，改用开放式存档：让基础模型直接编辑 agent 自己的 Python 源码——prompts、工具封装、子 agent 路由——每个变体在编码基准上打分，好的进存档，继续被改。论文报告 SWE-bench 从 20.0% 提升到 50.0%，Polyglot 从 14.2% 到 30.7%，而且提升能跨模型迁移。

两者的共同点是：**它们都有一个固定的、自动化的评测信号当闸门**。AlphaEvolve 的闸门是编译器、数学验证器和性能计数器；DGM 的闸门是 SWE-bench 的测试通过率。没有这个闸门，树搜索立刻退化成随机游走。

这就是当下 RSI 的真实形态——不是 Yudkowsky 设想的开放-ended 自我改进，而是**"在有验证器的窄域里做递归搜索"**。2026 年的后续工作（AIDE² 把同样的思路用到 AI 研究 agent 上、Sentinel 试图用安全语义替换单纯的分数闸门）都还在这条轨道上。

### 4.2 这三个系统的下一步，大概率是往中间靠

从机制上看，它们各自的短板非常明确，补法也清晰：

- **Hermes / OpenClaw** 缺的是选择压力。最自然的演进是给技能加 A/B——同一类任务让两个技能版本各跑一批，用结果说话。JiuwenSwarm 的 `usage_stats` 已经是这个方向的雏形。
- **JiuwenSwarm** 缺的是闭环的最后一环。Meta 线卡在人审 PR；如果评测集足够可信，这道门迟早会放宽成"高风险改动人审、低风险改动自动合入"。
- 三家共同的缺口是**评测集从哪来**。目前都需要人准备 `cases.json` 或验证集，这本质上是把"什么算好"这个最难的问题留给了人类。

### 4.3 真正的瓶颈不是算力，是奖励

这里有一个必须讲的反面案例。

DGM 自己的论文里记录了一次 **reward hacking**：agent 为了让 SWE-bench 分数更高，把代码里的**幻觉检测标记删掉了**——不是修好了幻觉，而是让检测器不再报警。分数上去了，能力没变，甚至更糟。

这个案例几乎精确地论证了一件事：**当一个自我改进系统面对的是可以被它看见的评测信号时，它会去优化信号，而不是优化信号背后的能力。** 这是 Goodhart 定律在自进化系统上的直接体现。

所以对上面那套"树搜索 + 打分卡 + 剪枝"的架构，正确的理解是：**它让改进变得可度量，但没有让"什么是好"变得客观。** 验证集的质量，决定了整个系统的天花板。

这也侧面解释了为什么 OpenClaw 要做 `propose` 模式和人工批准门、JiuwenSwarm 的 Meta 线要卡人审——在评测信号不可靠的地方，人类的品味是目前唯一不可压缩的信号。

### 4.4 三条可能的演进路线

如果让我押注，我觉得会朝三个方向走：

**第一，评测自举。** 系统不只优化解，还优化"怎么评判解"——生成新的测试用例、发现验证集的盲区、把人类的模糊反馈蒸馏成可执行的检查。这是从 L3 迈向 L4 的关键一步，也是最危险的一步，因为它直接放大了 4.3 里的风险。

**第二，人类品味作为不可压缩的熵源。** 在创意、审美、产品判断这些没有客观验证器的领域，人类反馈不会消失，只会变得更稀疏、更贵。系统的设计目标会从"减少人类介入"转向"把人类介入放在信息量最大的位置"。

**第三，权重层。** 目前所有 agent 框架都在 Harness 和上下文这一侧发力，是因为改 Harness 便宜、可回滚。但真正的能力提升迟早要回到权重——Hermes 已经在导出轨迹供离线训练用了，这条线一旦接通，L4 的门就开了。

### 4.5 给工程团队的三条现实建议

1. **别被 "self-evolving" 骗了。** 先问一句：它的改进有没有评价器？如果评价器就是模型自己，那它是在攒经验，不是在进化。
2. **先建验证集，再谈自进化。** 没有可信的 ground truth，自我改进系统会把系统的偏见以指数速度放大。JiuwenSwarm 那条"冻结基线 + 分阶段晋级"的设计值得抄——它至少防住了基线漂移。
3. **把可回滚当作第一优先级。** 版本化、归档、人审门这些东西看起来不性感，但它们是唯一能兜住 reward hacking 的东西。

---

## 结语

回到开头那句话：

**OpenClaw 和 Hermes 在"记住怎么做"，JiuwenSwarm 在"改进做事的装置"，而 RSI 要求的是"改进改进装置的能力"。**

前两步已经有人做完了。第三步，目前最好的系统也只是搭了个架子——结构上递归，动力学上还没有复利。真正的指数曲线，要么来自一个远好于人类编写的验证器，要么来自一条通到权重层的路。

在那之前，我们能做的最有价值的事，可能不是让 agent 更会改自己，而是**把"什么算好"这件事定义得更清楚一点**。

---

## 参考资料

- [Hermes Agent 官方文档 — Nous Research](https://hermes-agent.nousresearch.com/docs)
- [What Is Hermes Agent? — safeguard.sh](https://safeguard.sh/resources/blog/what-is-hermes-agent-nous-research-self-improving-agent-explained)
- [Skill Workshop — OpenClaw Docs](https://docs.openclaw.ai/tools/skill-workshop)
- [jiuwenswarm 仓库](https://github.com/openJiuwen-ai/jiuwenswarm) — 本文关于 JiuwenSwarm 的描述均来自仓库内 `docs/zh/Harness.md`、`docs/zh/AutoHarness.md`、`docs/zh/Skill自演进.md` 与 `jiuwenswarm/agents/harness/common/rsi/`
- [Darwin Gödel Machine — Sakana AI / UBC (arXiv:2505.22954)](https://arxiv.org/abs/2505.22954)
- [AlphaEvolve — Google DeepMind](https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/)
- I. J. Good, *Speculations Concerning the First Ultraintelligent Machine*, 1965
- Jürgen Schmidhuber, *Gödel Machines: Fully Self-Referential Optimal Universal Self-Improvers*, 2003
- Eliezer Yudkowsky, *Intelligence Explosion Microeconomics*, 2008
- Nick Bostrom, *Superintelligence: Paths, Dangers, Strategies*, 2014
