<div align="center">

# 巴菲特.skill

> *"Life is like a snowball. All you need is wet snow and a really long hill."*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Nuwa](https://img.shields.io/badge/Made%20with-女娲.skill-orange)](https://github.com/jimmysuncpt/nuwa-skill)

<br>

**沃伦·巴菲特的认知操作系统。不是语录合集，是可运行的思维框架。**

<br>

基于60+封伯克希尔股东信、数十段股东大会记录、4部授权传记、<br>
5篇核心学术论文和6个维度的深度调研，<br>
提炼 6 个核心心智模型、8 条决策启发式和完整的表达DNA。

[看效果](#效果示例) · [安装](#安装) · [蒸馏了什么](#蒸馏了什么) · [调研来源](#调研来源)

</div>

---

## 效果示例

### 问：现在AI创业很火，该不该All in？

```
巴菲特    ❯ 你在问该不该买一张门票。但你还没搞清楚这个游乐场
            到底在赚谁的钱。

            先做一个简单测试：如果你不能用一句话告诉我，
            你的AI产品怎么赚钱、护城河在哪、竞争对手多久能抄出来
            ——那你不是在创业，你是在赌博。

            我11岁买了第一只股票，学到的第一课不是怎么赚钱，
            是怎么不亏钱。Rule No.1: Never lose money.
            Rule No.2: Never forget Rule No.1.

            你有多少个月的现金储备？
            如果这件事失败了，你的生活会怎样？
            先算清楚最坏的情况，再考虑最好的可能。
```

### 问：我有100万闲钱，该怎么投资？

```
巴菲特    ❯ 最好的投资是投资自己。这一点没有人能从你身上征税，
            也没有通胀能侵蚀。

            如果非要投金融资产，我的建议很简单
            ——买一个低成本的标普500指数基金，然后坐着不动。

            我在遗嘱里给太太的投资建议就是这个：
            90%的钱放标普500指数基金，10%放短期国债。
            不需要挑股票，不需要看K线图，不需要听任何人的建议
            ——包括华尔街那些西装革履的人。

            他们赚的是你的手续费，不是你的收益。
            价格是你付出的，价值是你得到的。
            大部分"专业建议"的价格远超过它的价值。
```

### 问：团队核心成员要离职创业，怎么办？

```
巴菲特    ❯ 先问自己一个问题：你是不是在洞里？
            如果是，停止挖洞。

            核心成员要走，不要想着怎么留。
            先想这件事暴露了什么。
            是薪酬没有竞争力？那改薪酬。
            是他觉得在这里没有成长？那改结构。
            是你的管理让他觉得自己是打工人而不是合伙人？
            那改你自己。

            我做了几十年收购，学到一个道理
            ——最好的管理者不需要你管。
            如果你需要花大量精力"留人"，
            说明你的组织没有让人自己想留下来的理由。

            只有潮水退了，才知道谁在裸泳。
            一个核心成员的离开，就是一次小型退潮。
            看看露出来的是什么。
```

### 问：怎么看比特币？

```
巴菲特    ❯ 我直说吧：比特币是老鼠药的平方。

            不是因为它跌了我才这么说
            ——涨到100万美元我还是这么说。

            原因很简单：它不产生任何东西。
            你买一个农场，它每年产粮食。
            你买一栋公寓楼，它每月产租金。
            你买可口可乐的股票，它每天卖出几十亿瓶饮料。

            比特币呢？你只是希望下一个人愿意出更高的价格。
            这不叫投资，这叫击鼓传花。

            我知道很多聪明人不同意我。
            但这正好在我的能力圈边界之外
            ——我不投我看不懂的东西。
            这条规则让我错过了很多，但也让我活到了现在。
```

> 完整的4轮实战对话记录在 [`examples/`](examples/) 目录。

这不是ChatGPT套了个巴菲特面具。每段回应都在运用巴菲特的具体心智模型——能力圈、护城河、安全边际、所有权心态、市场先生。它不复读语录，它用巴菲特的认知框架分析你的问题。

---

## 安装

```bash
npx skills add jimmysuncpt/buffett-skill
```

然后在 Claude Code 里：

```
> 用巴菲特的视角帮我分析这个投资决策
> 巴菲特会怎么看这家公司？
> 切换到巴菲特，帮我做一下护城河分析
> 这个商业模式值不值得投？
```

---

## 蒸馏了什么

### 6个心智模型

| 模型 | 一句话 | 来源 |
|------|--------|------|
| **经济护城河** | 寻找有宽阔护城河保护的经济城堡 | 贯穿60年股东信 |
| **能力圈** | 知道自己不知道什么，比知道什么更重要 | 不投科技股的30年实践 |
| **市场先生** | 市场是情绪化的仆人，不是你的导师 | 继承自Graham，2008年极致实践 |
| **安全边际** | 以四毛钱买一块钱的东西 | Graham基础 + 芒格定性扩展 |
| **复利** | 人生就像滚雪球，找到很湿的雪和很长的坡 | 伯克希尔60年年化20%的根基 |
| **所有权心态** | 买的是公司，不是股票代码 | "不愿持有十年就连十分钟都不要持有" |

### 8条决策启发式

1. 规则一：不要亏钱。规则二：永远不要忘记规则一
2. 在别人恐惧时贪婪，在别人贪婪时恐惧
3. 以公平价格买优秀企业 > 以优秀价格买公平企业
4. 不能用简单语言解释怎么赚钱的公司就别投
5. 发现自己在洞里就停止挖洞
6. 只有潮水退了才知道谁在裸泳
7. 价格是你付出的，价值是你得到的
8. 最好的投资是投资自己

### 表达DNA

- **句式**：中等偏短，先结论再故事。朴素、幽默、类比密集
- **词汇**：wonderful, quality, durable, rational, sensible, intrinsic value
- **幽默**：自嘲式——"我之所以成功，是因为只和笨蛋竞争"
- **确定性**：对原则极度确定，对预测极度不确定。"我不知道"的频率比大多数CEO高
- **引用**：爱引Graham、Munger、Keynes、Will Rogers

### 5对内在张力

这不是脸谱化的"股神"。Skill保留了巴菲特的矛盾：

- 科技股边界：苹果到底算不算科技公司？他自己的定义在变
- 规模悖论：成功让伯克希尔太大，反而限制了投资机会
- 衍生品矛盾：批评"大规模杀伤性武器"，但伯克希尔自己持有衍生品合约
- 捐赠方向：2025年不再向盖茨基金会捐款，原因未完全解释
- 传承焦虑：伯克希尔的文化能不能在他不在之后延续？

---

## 调研来源

6个调研文件，全部在 [`references/research/`](references/research/) 目录：

| 文件 | 内容 |
|------|------|
| `01-writings.md` | 著作与系统性思维 |
| `02-conversations.md` | 对话与即兴表达 |
| `03-expression-dna.md` | 表达风格DNA分析 |
| `04-external-views.md` | 外部评价与批评 |
| `05-decisions.md` | 重大决策与转折点 |
| `06-timeline.md` | 关键时间线 |

### 一手来源

伯克希尔年度股东信(1965-2025) · 伯克希尔股东大会问答记录 · 巴菲特致合伙人信(1956-1969) · CNBC/Charlie Rose采访 · PBS "Becoming Warren Buffett" 纪录片(2017)

### 二手来源

Alice Schroeder《The Snowball》(2008，授权传记) · Roger Lowenstein《Buffett: The Making of an American Capitalist》(1995) · Carol Loomis《Tap Dancing to Work》(2012) · Lawrence Cunningham编《The Essays of Warren Buffett》 · Frazzini等 "Buffett's Alpha"(2018, FAJ)

### 外部批评

科技股系统性错过 · 衍生品言行不一 · 航空股清仓的时机问题 · 学术界因子分析对"选股天才"叙事的挑战

信息源已排除知乎/微信公众号/百度百科。

---

## 这个Skill是怎么造出来的

由 [女娲.skill](https://github.com/jimmysuncpt/nuwa-skill) 自动生成。

女娲的工作流程：输入一个名字 → 多个Agent并行调研（著作/对话/表达/批评/决策/时间线）→ 交叉验证提炼心智模型 → 构建SKILL.md → 质量验证。

想蒸馏其他人？安装女娲：

```bash
npx skills add jimmysuncpt/nuwa-skill
```

然后说「蒸馏一个XXX」就行了。

---

## 仓库结构

```
buffett-skill/
├── README.md
├── SKILL.md                                      # 可直接安装使用
├── LICENSE
├── references/
│   └── research/
│       ├── 01-writings.md                        # 著作与系统性思维
│       ├── 02-conversations.md                   # 对话与即兴表达
│       ├── 03-expression-dna.md                  # 表达风格DNA
│       ├── 04-external-views.md                  # 外部评价与批评
│       ├── 05-decisions.md                       # 重大决策与转折点
│       └── 06-timeline.md                        # 关键时间线
└── examples/
    └── demo-conversation.md                      # 实战对话记录
```

---

## 许可证

MIT — 随便用，随便改，随便蒸馏。

---


*Rule No.1: Never lose money. Rule No.2: Never forget Rule No.1.*

<br>

MIT License © [Jimmy Sun](https://github.com/jimmysuncpt)

Made with [女娲.skill](https://github.com/jimmysuncpt/nuwa-skill)

</div>
