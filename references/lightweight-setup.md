# 轻量安装与使用

## 文件结构

```
critically-read-business-paper/
├── SKILL.md
└── references/
    ├── output-template.md
    ├── method-audit-routing.md
    └── lightweight-setup.md
```

## 作为 Claude Code Skill 安装

把整个 `critically-read-business-paper` 文件夹复制到 `~/.claude/skills/`，刷新后使用：

```
使用精读商科论文流程精读这篇论文，严格保留证据锚点，并在 H1、H2、H3 停下来等我确认。
```

## 在 ChatGPT Project 中使用

1. 新建固定 Project，上传 `SKILL.md` 和 `references` 中的三个文件
2. 把以下文字加入 Project instructions：

```
分析商科实证论文时必须遵循上传的 SKILL.md。
每条事实附页码、表号、列号、图号或原句；没有证据锚点就标记"待核查"。
在 H1、H2、H3 暂停。
第 5 步必须冻结独立结论后才读取 Discussion 和 Conclusion。
```

3. 每篇论文新开一个对话，上传正文、OA 附表、数据字典与代码链接
4. 七步输出使用同一模板保存

## 在 NotebookLM 中使用

每篇论文建立一个 notebook，上传正文和附表：
- 步骤 1—5 只选择 Methods 和 Results 来源，不在步骤 5 提问 Discussion
- 步骤 6 再开放 Discussion，逐条检查系统给出的引用位置

## 一次跑完的指令

```
使用商科七步精读一次完成全流程。
保留 H1、H2、H3 的状态，明确哪些判断未经我确认；
步骤 5 必须先形成并冻结独立结论，再读取作者讨论。
```

## 轻量模式（非核心论文）

对不需要深度审稿的论文，只跑步骤 1—3 + 步骤 5：

```
对这篇论文做快速精读：只跑步骤 1—3（地图+问题+缺口）+ 步骤 5（盲读表格形成独立判断），跳过完整方法审计和红队。
```

## 审稿模式

对要写审稿报告的论文，跑满七步并把"最终精读卡"和"红队替代解释"转写为 referee comments。

## 使用边界

- 机密、未发表或受伦理约束的材料，只能放入获准使用的环境
- AI 不能代替计量经济学家、统计学家或领域专家的最终判断
- "未报告"不等于"设计缺陷"，要分开标记
- 只有摘要时只能做初筛，不能给出完整方法结论
- 纯数理模型论文、纯案例研究或综述文章适用性有限——可借步骤 1—3，跳 4—7
