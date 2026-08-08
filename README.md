# Critically Read Business Research Paper

>  论文精读七步法**商科实证研究改编版** —— 把 AI 变成你的第二读者、识别策略审计员和红队审稿人。

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform: Claude Code](<https://img.shields.io/badge/Platform-Claude%20Code-orange>)](https://claude.ai/code)
[![学科: 商科](<https://img.shields.io/badge/学科-会计%20%7C%20金融%20%7C%20管理-green>)]()

---

## 这是什么？

一套**三阶段七步骤**的论文精读框架，专为商科实证研究（会计、金融、管理）设计。

**一句话**：不是让 AI 帮你总结论文，而是让 AI 帮你**审问**论文。

---

## 与原始 Nature 七步法的区别

|                    | Nature 原版                            | 商科改编版                                                                         |
| ------------------ | -------------------------------------- | ---------------------------------------------------------------------------------- |
| **第四步**   | RCT / 观察性 / 动物 / 细胞实验方法审计 | **8 种商科研究设计**审计清单（内生性六类来源、识别假设、聚类、稳健性）       |
| **第五步**   | 盲读（隔离 Discussion）                | 同，增加**逐表解读**表格，区分相关 vs 因果                                   |
| **第七步**   | 混杂/测量/统计/利益红队                | **四角度商科红队**：遗漏变量 / 反向因果 / 测量构造 / 制度情境                |
| **证据体系** | 页码锚点                               | 页码 +**表号 + 列号**锚点，`[待核查]` → `[推断]` → `[判断]` 三级标记 |
| **输出**     | 通用精读卡                             | 商科专用精读卡 + 可选转**Referee Comments**（Major/Minor）                   |

---

## 七步概览

```
第一阶段：全局把控          第二阶段：证据审查             第三阶段：结论对质
┌─────────────────┐    ┌──────────────────────┐    ┌──────────────────────┐
│ ① 建立全局地图    │    │ ④ 审计识别策略  ←───  │    │ ⑥ 对齐两套结论        │
│   研究设计·变量·表  │    │   内生性·DID·IV·RDD   │    │   冻结结论 vs 作者叙事  │
│                  │    │                      │    │                      │
│ ② 还原研究问题    │    │       ↓ H2            │    │ ⑦ 红队替代解释        │
│   可证伪形式·假设   │    │                      │    │   遗漏变量·反向因果    │
│                  │    │ ⑤ 盲读结果 🔒         │    │   测量构造·制度情境    │
│ ③ 定位理论缺口    │    │   冻结独立结论         │    │                      │
│   五类缺口·证据矩阵 │    │   不看 Discussion！    │    │                      │
└─────────────────┘    └──────────────────────┘    └──────────────────────┘
    ↓ H1                    ↓ H2                      H3 → 开放 Discussion
```

### 三个硬约束

1. **证据 guardrail**：任何事实性主张必须带 `[论文 p.X, 表Y 列(Z)]`，没有就自动降级为 `[待核查]`
2. **盲读隔离**：第 ⑤ 步冻结独立结论之前，**严禁读取 Discussion 与 Conclusion**
3. **禁止补全**：原文没写就写"未报告"，AI 不许帮忙脑补

---

## 快速开始

### 安装为 Claude Code Skill

```bash
# 克隆仓库到 Claude Code skills 目录
git clone https://github.com/YOUR_USERNAME/critically-read-business-paper.git \
  ~/.claude/skills/critically-read-business-paper
```

然后直接调用：

```
/critically-read-business-paper
```

或自然语言触发：*"精读商科论文"* / *"审稿式精读这篇实证论文"* / *"批判性读这篇会计论文"*

### 在 ChatGPT Project 中使用

1. 新建 Project，上传 `SKILL.md` + `references/` 中三个文件
2. Project instructions 中加入：

   > 分析商科实证论文时必须遵循 SKILL.md。每条事实附页码、表号、列号或原句；没有证据锚点就标记"待核查"。在 H1、H2、H3 暂停。步骤 5 冻结结论后才读取 Discussion。
   >
3. 每篇论文新开对话，上传 PDF + 附表

### 在 NotebookLM 中使用

每篇论文建一个 notebook，步骤 1–5 只选择 Methods/Results 来源，步骤 6 再开放 Discussion。

---

## 文件结构

```
critically-read-business-paper/
├── SKILL.md                          ← 主规则文件（七步流程 + 角色定义 + guardrail）
├── README.md                         ← 本文件
├── LICENSE                           ← MIT
└── references/
    ├── output-template.md            ← 商科专用七步输出模板
    ├── method-audit-routing.md       ← 8 种研究设计的审计清单
    └── lightweight-setup.md          ← 安装与使用指南
```

---

## 方法审计：8 种研究设计清单

`references/method-audit-routing.md` 覆盖：

| # | 研究设计                     | 典型审计要点                                               |
| - | ---------------------------- | ---------------------------------------------------------- |
| 1 | **Archival 面板回归**  | 固定效应结构、标准误聚类层级、bad controls、经济显著性     |
| 2 | **双重差分 (DID)**     | 平行趋势检验、TWFE 偏误、CSDID/Sun-Abraham、处理时间异质性 |
| 3 | **工具变量 (IV/2SLS)** | 第一阶段 F > 10、排他性论证、Bartik 问题、LATE vs ATE      |
| 4 | **断点回归 (RDD)**     | McCrary 密度检验、带宽敏感性、局部外推、离散驱动变量       |
| 5 | **事件研究**           | 事件日精确性、混淆事件、CAR vs BHAR、截面推断              |
| 6 | **倾向得分匹配 (PSM)** | 共同支持域、匹配后平衡性、不可观测混淆                     |
| 7 | **实地实验 / A/B**     | 随机化验证、依从性与损耗、ITT vs LATE、外部有效性          |
| 8 | **文本分析 / ML**      | 语料清洗、词典效度、构造效度、披露内生性                   |

每类设计附带**常见危险信号**（red flags）清单。

---

## 使用示例：一次完整精读的输出

对 Jiang (2026, *Contemporary Accounting Research*) 的完整七步精读 → [示例输出](https://github.com/YOUR_USERNAME/critically-read-business-paper/blob/main/example-output.md)

```
最终精读卡：

| 维度               | 内容                                          |
|────────────────────|───────────────────────────────────────────────|
| 一句话研究问题       | 贷款人风险偏好是否解释债权合同中                   |
|                    | cost-synergy adjustments 的使用？                |
| 识别策略与适用边界   | Archival OLS + quasi-RDD + 匹配；               |
|                    | 美国上市公司银团贷款 1998–2019                    |
| 最强证据            | Fig.2 时间趋势 + 四指标分别显著 + RDD 截断跳跃     |
| 最弱环节            | 缺 firm FE——不可观测 sorting 是最要害替代解释     |
| 冻结版独立结论       | 稳健正向条件相关，不足以确立因果                   |
| 与作者结论的差异     | "find" → 应为 "document association"            |
| 最值得验证替代解释   | 反向选择（借款人主动寻求机构贷款人+CSAdj）          |
| 下一步决策          | 谨慎引用，标注识别风险                            |
```

---

## 三种使用模式

| 模式               | 步骤范围      | 适用场景                              |
| ------------------ | ------------- | ------------------------------------- |
| **轻量模式** | ①–③ + ⑤   | 非核心论文，快速扫读做判断            |
| **标准模式** | ①–⑦ 完整   | 对关键论文做深度精读                  |
| **审稿模式** | ①–⑦ + 转写 | 为期刊审稿，输出 Major/Minor Comments |

---

## 适用与不适用

**适用**：商科实证研究（archival、准实验、实验、调查、文本分析）

- 会计学：盈余管理、审计、信息披露、债务合同、税收
- 金融学：公司金融、资产定价、银行、公司治理
- 管理学：战略、组织行为（定量）、创业

**不适用**：纯数理模型论文、纯案例研究、综述/评论文章（可借步骤 ①–③，跳 ④–⑦）

---

## 背景

2025 年，剑桥大学病理学博士生 Jacques Cornwell 在 *Nature Careers Community* 发表了一套七步论文精读框架。核心主张：**AI 不负责替你下结论，它负责定位证据、暴露缺口、保持记录一致，并在你形成判断后扮演反方。**

原版框架的方法审计（第四步）基于自然科学范式——RoB 2、CONSORT、STROBE、PRISMA、ARRIVE 等。商科实证研究处理的是完全不同的识别问题：内生性、自选择、遗漏变量、反向因果、测量误差。

本项目保留了三阶段盲读隔离的核心骨架，将方法审计和替代解释体系**完整重建**为商科实证研究的语言。

---

## License

MIT © 2026

---

## 致谢

- Jacques Cornwell 及 *Nature Careers Community* 的原始七步法框架
- EQUATOR Network 的研究报告规范
- Cochrane RoB 2 / ROBINS-I 方法
- 方法论参考：Angrist & Pischke, *Mostly Harmless Econometrics*; Roberts & Whited, "Endogeneity in Empirical Corporate Finance" (2013)
