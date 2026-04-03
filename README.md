# 📝 产品四组写作规范

> 从团队公认优秀的标杆文档中提炼的写作规范与质量标准，让每篇飞书文档都达到「扫一眼就能懂」的水平。

---

## 🚀 安装指引

将本技能安装到你的 AI 工具后，写飞书文档时 AI 会自动遵循这套规范。

---

### Claude（Cowork 桌面版）

```bash
git clone https://github.com/CarlosLiOxO/group4-doc-style-guide ~/.claude/skills/group4-doc-style-guide
```

重启 Claude Cowork，技能自动加载。

---

### Claude Code（命令行版）

**全局安装**（所有项目生效）：

```bash
git clone https://github.com/CarlosLiOxO/group4-doc-style-guide ~/.claude/skills/group4-doc-style-guide
```

**项目级安装**（仅当前项目生效）：

```bash
git clone https://github.com/CarlosLiOxO/group4-doc-style-guide .claude/skills/group4-doc-style-guide
```

安装后在对话中说"帮我写一篇产品方案飞书文档"即可触发。

---

### opencode

```bash
git clone https://github.com/CarlosLiOxO/group4-doc-style-guide
cat group4-doc-style-guide/SKILL.md >> AGENTS.md
```

将 `SKILL.md` 内容追加到项目根目录的 `AGENTS.md` 后，重启 opencode 即生效。

---

### OpenClaw

```bash
git clone https://github.com/CarlosLiOxO/group4-doc-style-guide ~/.claude/skills/group4-doc-style-guide
```

OpenClaw 启动时会自动扫描 `~/.claude/skills/` 下所有含 `SKILL.md` 的文件夹并加载。也支持项目级安装（放入 `.claude/skills/` 目录）。

---

## 为什么需要这套规范？

团队写文档经常遇到这些问题：

- 读者没时间看完全文，但找不到关键结论
- 竞品分析没有统一格式，每个人写法不同
- PRD 里正常流程和异常情况混在一起，开发看不清
- 教学文档上来就讲技术细节，非技术读者看不懂

这套规范从 **团队公认写得好的文档**（规划类、方案类、PRD类、教学类）中提炼共性原则，形成可复用的模板和检查清单。

## 核心理念

```
┌─────────────────────────────────────────────┐
│  "先说结论，再给证据，最后讲细节"              │
│                                             │
│  📌 章节开头 = callout 总结                   │
│  📊 证据链   = 数据→竞品→用户→机会→策略→规划   │
│  🎨 视觉节奏 = 总结→表格→截图→详述 交替        │
└─────────────────────────────────────────────┘
```

## 快速开始

### 1. 选择你的文档类型

| 文档类型 | 适用场景 | 模板文件 |
|---------|---------|---------|
| 📋 规划类 | 场景规划、年度规划、方向探索 | [`templates/planning.md`](templates/planning.md) |
| 📐 方案类 | 产品方案、体验方案、技术方案 | [`templates/proposal.md`](templates/proposal.md) |
| 📄 PRD类 | 需求文档、功能规格 | [`templates/prd.md`](templates/prd.md) |
| 📖 教学类 | 布道文档、入门指南、最佳实践 | [`templates/tutorial.md`](templates/tutorial.md) |

### 2. 阅读通用原则

详见 [`SKILL.md`](SKILL.md) — 完整的写作规范，包含 10 条通用原则和飞书组件使用指南。

### 3. 写完后对照检查清单

详见 [写作检查清单](#写作检查清单)

---

## 10 条核心原则

### 1. 📌 先说结论

每个章节开头用 `callout` 写 2-3 句总结。读者扫高亮块即可获取 80% 信息。

```html
<callout emoji="📌" background-color="light-gray">
**总结：**
1. 用户群体从 25% 有娃变成 75% 有娃
2. 儿童体验直接影响家庭购车决策
</callout>
```

### 2. 🔗 证据链叙事

所有结论必须有前置证据支撑：

```
数据事实 → 竞品对标 → 用户痛点(含原声) → 机会点 → 产品策略 → 功能规划 → 落地计划
```

可根据文档类型裁剪链条长度，**但不可跳步**。

### 3. 🗣️ 用户原声驱动

用户访谈、社媒反馈用 `quote-container` 直接引用原文：

```html
<quote-container>
<text bgcolor="light-orange">❗️ 痛点</text>：孩子与语音的交互并不顺畅
💡 建议：针对儿童优化 ASR，支持模糊表达识别
</quote-container>
```

### 4. 📊 竞品对比用横向表格

使用 `lark-table`，每家竞品一列，功能维度一行。差异用颜色标记：

- 🟢 绿色 = 体验好
- 🔴 红色 = 体验不好
- 🟠 橙色背景 = 我方亮点

### 5. 🎨 视觉节奏控制

不允许连续超过 5 段纯文字。轻重交替：

```
callout 总结 → 表格/对比 → 截图/whiteboard → 功能详述
```

### 6. 📐 PRD 双栏结构

PRD 功能逻辑用两列表格：**左栏 = 交互原型，右栏 = 功能逻辑**。异常情况用红色 callout 单独标出。

### 7. 📋 PRD 元信息

PRD 必须包含：变更记录表、相关人员表、相关文档链接表、目标版本。

### 8. 🎓 教学文档先比喻后技术

每个技术概念先用通俗比喻，再展开细节。结构用"先搞懂 → 具象化 → 配置 → 流程 → 实战"渐进式叙事。

### 9. 📅 功能规划含优先级 + 时间线

规划表必须包含：功能点 + 优先级（P0/P1/P2）+ 迭代时间线 + 依赖/阻塞标注。

### 10. 🧩 飞书组件语义化

| 语义 | 组件 | 颜色 |
|------|------|------|
| 总结 | `callout` | 📌 gray |
| 关键信息 | `callout` | 📎 light-blue |
| 风险/待定 | `callout` | ⚠️ light-orange |
| 异常/红线 | `callout` | ❌ light-red |
| 亮点 | `callout` | ⭐ light-green |
| 用户原声 | `quote-container` | — |
| 并排对比 | `grid` | 2-3 列 |
| 结构化数据 | `lark-table` | — |
| 流程/架构 | `whiteboard` / mermaid | — |
| 重点文字 | `text color` | 红=风险, 绿=做得好, 蓝=我方优势, 黄底=待确认 |

---

## 写作检查清单

写完文档后对照检查：

- [ ] 每个大章节开头是否有 callout 总结？
- [ ] 是否有用户原声/数据作为论据？
- [ ] 竞品对比是否用横向表格 + 颜色标差异？
- [ ] 是否连续超过 5 段纯文字无图表？
- [ ] PRD 的异常情况是否单独用红色 callout 标出？
- [ ] 功能规划表是否包含优先级 + 迭代时间线？
- [ ] 待确认/依赖项是否用黄色背景标注？
- [ ] 是否有变更记录和相关人员表（PRD类）？
- [ ] 飞书组件使用是否符合语义规范？
- [ ] 教学类文档是否"先比喻后技术"？

---

## 目录结构

```
feishu-doc-style-guide/
├── README.md                  ← 你正在看的文件
├── SKILL.md                   ← 完整写作规范（AI 技能格式）
├── templates/                 ← 4 种文档模板
│   ├── planning.md            ← 规划类模板
│   ├── proposal.md            ← 方案类模板
│   ├── prd.md                 ← PRD 类模板
│   └── tutorial.md            ← 教学类模板
└── examples/                  ← 标杆文档案例分析
    └── benchmark-analysis.md  ← 4 篇标杆文档的分析报告
```

---

## 如何贡献

1. 如果你的文档被团队公认为写得好，可以提交 PR 将其加入 `examples/`
2. 模板和原则可以随时优化，欢迎提 Issue 讨论
3. 发现规范中有不合理的地方，直接改 `SKILL.md` 并提 PR

## 与 AI 协作使用

本规范同时也是一个 **AI 技能文件**（`SKILL.md`），可以被 Claude、OpenClaw 等 AI 助手直接读取。当你让 AI 帮你写飞书文档时，它会自动遵循这套规范。

```
你：帮我写一篇儿童场景的产品规划文档
AI：[读取 SKILL.md] → 按规划类模板输出 → 自动包含 callout 总结、竞品对比表、用户原声引用...
```

---

## License

MIT — 自由使用、修改、分享。
