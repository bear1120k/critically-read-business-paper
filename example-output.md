# 示例精读输出

> 以下是对 Jiang (2026) "Accounting for Expected Cost Savings and Synergy Gains: The Role of Lenders' Risk Preferences"
> (*Contemporary Accounting Research*, 43:893–922) 的完整七步精读输出。

---

## 最终精读卡

| 维度 | 内容 |
|---|---|
| **一句话研究问题** | 贷款人风险偏好是否解释债权合同中预期协同增益调整条款（cost-synergy adjustments）的使用？ |
| **真实理论缺口** | 债权合同会计选择文献聚焦信息属性，忽略了贷款人供给端风险偏好的角色——尤其在机构贷款人（CLOs）重塑银团贷款市场的背景下 |
| **识别策略与适用边界** | Archival OLS + quasi-RDD（投资级信用评级截断）+ 匹配；适用于美国上市公司银团贷款 1998–2019 |
| **最强证据** | Figure 2 时间趋势（高风险贷款人 CSAdj 使用率系统性高于低风险贷款人）+ 四个代理指标分别显著方向一致 + RDD 截断 ~7.5pp 跳跃 + 9/10 伪造截断不显著 |
| **最弱环节** | 主回归缺 firm FE——不可观测的贷款人-借款人自选择是最要害替代解释；缺 Industry×Year FE |
| **冻结版独立结论** | 稳健正向条件相关（+4.6pp, 33% of mean），RDD 和匹配缓解但未消除内生性。效应量小于 borrower-side factors。不足以确立因果关系 |
| **与作者结论的关键差异** | "find/explain"因果语气→应为"document robust association"；"important factor"→效应量并非首要；"sheds light on M&A incentives"→无实证检验 |
| **最值得验证的替代解释** | 反向选择（借款人主动寻求机构贷款人+CSAdj），可通过 within-borrower 贷款人变更分析检验 |
| **可复现性状态** | 材料不足——数据来源公开但文本算法代码未公开，OA 附表不可得 |
| **下一步决策** | 谨慎引用（标注识别风险）；如需依赖其结论，先复算 borrower FE 是否稳健 |

---

## 1. 全局地图

| 项目 | 内容 | 证据锚点 |
|---|---|---|
| 研究场景 | 美国银团贷款市场，1998–2019 机构贷款人份额急剧上升 | [p.894] |
| 研究对象 | 美国上市公司银团贷款包（n=9,242） | [Table 1 Panel A] |
| 研究设计类型 | Archival 面板 OLS + quasi-RDD + 匹配 | [Eq.1; §4.2] |
| 数据来源 | DealScan + SEC EDGAR（文本算法）+ Compustat | [§3.1] |
| 被解释变量（Y） | CSAdj：贷款合同是否包含 cost-synergy adjustment | [Appendix 3] |
| 核心解释变量（X） | LenderRiskTaking：复合指标 | [§3.2] |
| 作者主结论 | 风险偏好型贷款人更可能纳入 CSAdj 以获取更高承诺收益率 | [§7] |

---

## 2. 研究问题与假设

- **作者明确陈述的研究问题**：Whether lenders' risk preferences explain the use of cost-synergy adjustments in loan contracts [p.894 原句]
- **可证伪形式**：若假设成立→LenderRiskTaking 系数显著为正，RDD 截断处正跳跃；若假设不成立→控制 borrower FE 后系数消失
- **理论逻辑**：代理理论——CSAdj 增加借款人风险承担灵活性→增加贷款人收益风险→仅风险偏好型贷款人接受换取高承诺收益率

---

## 3. 理论缺口与文献定位

- **缺口类型**：☑ 理论方向不明 ☑ 识别不干净
- **论文自我定位**：GAAP 盈余合同修改文献（Dyreng et al. 2017; Beatty et al. 2019）缺贷款人偏好视角；合同设计供给端文献（Murfin 2012; Berlin et al. 2020）缺会计条款关注
- **同期差异化**：Faria-e-Castro et al. (2021) 看借款人风险→EBITDA add-backs；本文看**贷款人**风险偏好→同一类条款

---

## 4. 识别策略审计（摘要）

| 检查项 | 分类 | 对结论的影响 |
|---|---|---|
| 内生性—遗漏变量（缺 firm FE） | **设计风险** | 高——最要害威胁 |
| 内生性—自选择（sorting） | **设计风险** | 高——RDD+匹配缓解但未消除 |
| 内生性—反向因果/同时性 | 分析风险 | 中等 |
| 固定效应与聚类（缺 Industry×Year FE） | **设计风险** | 高 |
| 识别假设论证（离散 RDD） | 分析风险 | 中等 |
| 数据与代码可用性（无代码链接） | **设计风险** | 中 |

---

## 5. 盲读结果（冻结版独立结论）

> 风险偏好型贷款人与 CSAdj 使用之间存在稳健正向条件相关（+4.6pp），RDD 和匹配后仍存活。但效应量小于 borrower-side factors，现有识别不能排除不可观测 sorting 作为替代解释，不足以确立因果关系。无直接证据表明 CSAdj 实际改变了借款人的 M&A 投资行为。

---

## 6. 作者叙事对照（摘要）

| 作者主张 | 关系 | 差异依据 |
|---|---|---|
| "are more likely to include" | **作者更强** | 因果语气，应为条件相关 |
| "important factor" | **作者更强** | 效应量排名并非首要 |
| "sheds light on M&A incentives" | **证据不足** | 无 CSAdj→实际投资的检验 |

---

## 7. 红队替代解释（Top 3）

| # | 替代解释 | 类型 | 可能性×影响 |
|---|---|---|---|
| 1 | 反向选择：借款人主动寻求机构贷款人+CSAdj | 反向因果 | 高×高 |
| 2 | 遗漏行业-时间冲击 | 遗漏变量 | 中×高 |
| 3 | CSAdj 度量在不同合同中捕捉不同现象 | 测量构造 | 中×中 |

---

> 完整精读方法参见 [SKILL.md](SKILL.md)
