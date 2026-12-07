# Resume Tailor｜一套经历，多个方向的简历

> 只换角度，不改事实。
> *Same experience, different angles — never different facts.*

一个 AI skill：根据你的**经历总库**和目标岗位 **JD**，生成真实、针对性强的定制简历，同时给出匹配分析、打招呼话术和面试要点。

## 为什么做这个

求职时，很多人的经历是跨方向的：做过内容、做过销售支持、做过实验室、读过研究生。投不同方向的岗位时，同一段经历需要用不同的语言来讲，但每次手动改简历既费时，又容易在反复修改中"越改越不真实"。

这个 skill 来自我自己的求职过程。我用同一套真实经历，针对产品运营、IP 周边、海外新媒体运营、检测技术等不同方向的岗位，整理出了多个简历版本。过程中我发现，真正有效的做法可以固定成几个步骤，于是把它沉淀成了一个可复用的工作流。

## 工作流程

```
经历总库 ──┐
           ├─→ 岗位 JD 拆解 ─→ 匹配表 ─→ 改写与排序 ─→ 诚信检查 ─→ 定制简历 + 话术 + 面试要点
目标 JD  ──┘
```

1. **经历总库**：把所有经历写进一份文件，作为唯一事实来源；
2. **JD 拆解**：硬性门槛、核心职责、核心能力、加分项，以及从薪资结构和标签中读出的隐藏信息；
3. **匹配表**：每条岗位要求对应哪段真实经历，匹配强度如何，怎么讲；
4. **改写与排序**：同一段经历换成目标岗位的语言，按相关度调整顺序和取舍；
5. **诚信检查**：逐句检查有没有夸大、编造、成绩不符、"了解"写成"负责"等问题；
6. **输出**：定制简历、改动说明、打招呼话术、面试要点、待确认事项。

## 一个例子：同一段经历的不同写法

原始经历：在一家互联网猎头公司工作半年，负责为客户寻找、筛选和推荐候选人。

| 目标岗位 | 改写角度 |
| --- | --- |
| 内容 / 产品运营 | 信息检索与筛选、需求拆解、用户画像 |
| 海外 B2B 新媒体运营 | 主动搜寻目标人群、私信破冰、持续跟进 |
| 采购管培生 | 多方沟通、谈判、全流程跟进 |

事实没有变，变的是讲述的重点。

## 文件结构

```
resume-tailor/
├── SKILL.md                    # skill 主文件：完整工作流与规则
├── README.md
└── templates/
    ├── master-profile.md       # 经历总库模板
    ├── jd-analysis.md          # 岗位 JD 拆解模板
    └── match-table.md          # 匹配表与面试准备模板
```

## 怎么使用

**作为 Claude Skill 使用**：把 `resume-tailor` 文件夹添加为 Claude 的 skill（具体方式请参考 Anthropic 官方关于 Skills 的文档）。之后对 Claude 说"帮我针对这个岗位改简历"，并附上你的经历和 JD 即可。

**手动使用**：也可以直接把 `SKILL.md` 的内容和你的经历、JD 一起发给任意 AI 助手，让它按流程执行；或者对照 `templates/` 里的模板自己填写。

建议第一次使用时，先认真填好 `templates/master-profile.md`。经历总库越具体，定制出来的简历越好。

## 设计原则

- **真实第一**：定制简历只能从经历总库取材，不能新增总库里没有的内容；
- **数字要有来源**：只写本人确认过的数字，不确定就用"约""多次"如实表达；
- **一句话一个例子**：简历上的每一句，都应该能在面试中用一个具体例子讲清楚；
- **把短板说清楚**：匹配表会标出短板，并给出坦诚说明和弥补方式，而不是掩盖。

## 关于

本项目由我设计流程与规则，与 Claude 协作完成编写。

---

## English summary

**Resume Tailor** is an AI skill that turns one *master profile* of your real experience into targeted resumes for different job directions. It analyzes each job description, maps requirements to your actual experience, reframes and reorders content for the role, and runs an **honesty check** so that nothing is exaggerated or invented. It also outputs an outreach message and interview talking points.

Built from my own job search, in collaboration with Claude.
