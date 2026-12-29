<p align="center">
  <img src="assets/readme-cover.jpg" alt="模型评测文档：从证据到决策" width="100%" />
</p>

# 模型评测文档

**简体中文** · [English](README.en.md)

**新模型能不能上线？给出一个证据撑得住的答案。**

这是一个 Agent Skill，用来设计、撰写和审阅 LLM、分类模型、RAG 与 Agent 的评测文档。它从你要做的决定出发，把关键数字逐一对应到来源；证据不够时，也会直接说明。

<p align="center">
  <img src="assets/figure-audit-zh.svg" alt="两行各 20 次运行。基线成功 17 次，成功率 85.0%。候选在 18 次有记录的运行中成功 16 次，看似 88.9%，但按计划的 20 次算只有 80.0%。有两次运行没有记录，所以审计给出 null，退出码为 1。" width="100%">
</p>

表面上，候选模型领先四个百分点。但它有两次运行没有留下记录，真实成功率可能落在 80% 到 90% 之间，比基线高或低都有可能。仓库自带的审计脚本能在结论写进汇报之前发现这个问题。用同一份数据试试：

```bash
python3 scripts/audit_evidence.py examples/missing-runs.json
```

## 手上有什么，就从哪里开始

| 你有 | 你会得到 |
|---|---|
| **一个问题**，还没有数据 | 可执行的评测方案：指标、评分规则、验收门槛和空白结果表 |
| **一批结果**，日志或汇总都行 | 一份报告：建议、分切片结果、失败分析和证据账本 |
| **一份写好的报告** | 按对决策的影响排序的问题，以及修改 |

没有数据就只出方案，不编造结果。只有汇总数字时，会一直标注为“未复核”。

## 每条结论有多可靠

| 标签 | 条件 |
|---|---|
| **已核验** | 能定位到来源，关键计算检查过 |
| **已报告，未复核** | 有人给了数字，但缺少原始记录 |
| **待验证假设** | 属于解释或预测，并附上验证方法 |
| **缺失** | 目前没有，并说明会影响哪个判断 |

风险门槛和平均分分开看。即使候选整体更好、更便宜，只要越过事先设定的红线，就不能通过。

## 安装

```bash
mkdir -p "$HOME/.agents/skills"
git clone https://github.com/MavCui/LLM-Eval-Doc-Skill.git \
  "$HOME/.agents/skills/model-evaluation-doc"
```

这是 [Codex 查找本地 Skill 的位置](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)之一。使用其他 Agent 时，克隆到它自己的 Skill 目录即可，请保持文件夹完整。

然后说明要做的决定、真实任务和已有证据：

```text
使用 $model-evaluation-doc，判断模型 A 能否替换当前模型 B。
任务是中文客服工单分类。我会提供任务说明和已有实验材料。
请生成支持选型决策的评测文档，核验关键指标，并标明证据缺口和采用条件。
```

<details>
<summary><strong>另外三个可以直接复制的提示词</strong></summary>

**从零设计**

```text
使用 $model-evaluation-doc。
我们计划用新模型处理中文客服工单，目前没有实验数据。
目标是在控制高风险误分的前提下降低处理成本。
请先产出可执行方案，建议验收标准时注明依据和待确认项。
```

**审阅报告**

```text
使用 $model-evaluation-doc 审阅这份 Agent 评测报告。
重点检查尝试预算是否一致、是否验证真实任务终态、裁判是否有效，
以及统计证据是否足以支撑上线建议。保留原结构并直接修改。
```

**检查决策稳定性**

```text
使用 $model-evaluation-doc。
我们发现选项顺序变化时输出字母会变化。
请设计语义等价扰动测试，区分正确性、重复调用稳定性和决策翻转，
明确语义标签映射、统计单位及分母。
```

</details>

## 不同系统，检查重点不同

- **分类模型：** 逐类表现、高风险错误、阈值、概率校准。
- **换个说法或顺序：** 是决定真的变了，还是只有标签变了。
- **RAG 与开放生成：** 正确性、检索覆盖，以及引用是否真的支持结论。
- **Agent：** 任务的真实终态、权限、副作用，以及尝试次数是否对等。

详见[评测方法](references/methodology.md)和[专项模块](references/task-modules.md)。

<details>
<summary><strong>用审计脚本检查自己的日志</strong></summary>

先把日志映射为[证据交换格式](references/evidence-contract.md)，再运行：

```bash
python3 scripts/audit_evidence.py /path/to/evidence.json --out /path/to/audit.json
```

| 退出码 | 含义 |
|---|---|
| `0` | 已实现的检查项未发现问题 |
| `1` | 存在需要解决或披露的缺口 |
| `2` | 输入无效，或文件读写失败 |

只需要 Python 3，适合能明确判定成功或失败的任务。脚本只对账，不做裁判：它无法判断记录是否真实、评分是否正确、样本是否独立，也不计算置信区间。

</details>

## 测试到哪一步

21 项脚本测试全部通过。针对 Skill 本身的 [8 个行为场景](evals/scenarios.json)已经写好，但**尚未用模型独立测试**。

```bash
python3 -m unittest discover -s tests -v
```

文档写完不等于实验做完，离线通过也不能证明线上有收益。

**延伸阅读：** [Skill 指令](SKILL.md) · [报告骨架](references/report-template.md) · [方法来源与边界](references/sources.md)

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。
