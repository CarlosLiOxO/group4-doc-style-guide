# 需求方案 PRD-{功能名}-{版本}

<!-- 
  📄 PRD 类文档模板
  适用：需求文档、功能规格
  特点：元信息完备 + 双栏结构(原型+逻辑) + 异常情况独立标注
-->

## 一、基础信息

### 1.1 变更记录

<!-- 
  lark-table:
  列 = 日期 | 变更人(@mention) | 变更内容
  按时间倒序排列
  变更内容中用 mention-doc 引用相关文档
  通知相关人用 @mention
-->

### 1.2 相关人员

<!-- 
  lark-table:
  列 = 角色 | 人员(@mention)
  角色：产品 / 设计 / 系统工程 / 研发 / 项目 / 测试
  标注各子方向的负责人
-->

### 1.3 相关文档

<!-- 
  lark-table:
  列 = 文档类型 | 文档链接(mention-doc)
  文档类型：产品需求 / 设计文档 / 测试文档 / SC文档
-->

### 1.4 目标版本

<callout emoji="📎" background-color="light-blue">
**该需求为「{范围}」需求，{车型列表}均需支持**
- {车型A} 目标交付版本：{版本号}
- {车型B} 目标交付版本：{版本号}
</callout>


## 二、需求概述

### 2.1 需求背景

<callout emoji="📎" background-color="light-blue">
- {市场/竞品动态}
- <text color="blue" bgcolor="light-yellow">**{用户需求数据：反馈量、增长趋势}**</text>
- <text color="blue">**{潜在用户/增长机会}**</text>
</callout>

<!-- grid 3-4列：展示用户反馈截图/数据图 -->

### 2.2 用户洞察

<callout emoji="📎" background-color="light-blue">
功能出圈的原因在于「{核心价值}」，主要 {N} 类：
1. <text color="blue">**{类型1}**</text>
  <quote-container>
  如：{具体例子}
  </quote-container>

2. <text color="blue">**{类型2}**</text>
  <quote-container>
  如：{具体例子}
  </quote-container>

背后本质在满足用户的「{底层需求}」：
1. <text color="blue">**{动机1}**</text>
2. <text color="blue">**{动机2}**</text>
</callout>

### 2.3 竞品分析

<callout emoji="📎" background-color="light-blue">
**竞品总结：**
- {维度1}：
  - **{竞品A}：{现状}**
  - **{竞品B}：{现状}**
- {维度2}：
  - ...

<text color="green">**我们的产品亮点：**</text>
1. <text color="green">**{亮点1}**</text>
2. <text color="green">**{亮点2}**</text>
3. <text color="green">**{亮点3}**</text>
</callout>

<!-- 
  lark-table 竞品对比：
  列 = 对比项 | 竞品A | 竞品B
  行 = 各功能维度
-->


## 三、需求详述

### 3.1 功能清单

<!-- 
  lark-table:
  列 = 功能名称 | 功能描述
-->

<!-- whiteboard: 功能架构全景图 -->

### 3.2 功能逻辑

#### 3.2.1 {子功能名}

<!-- 
  ⭐ 核心格式：双栏表格
  lark-table:
  列 = 交互原型 | 功能逻辑
  
  左栏(交互原型)：
    - whiteboard 或截图展示交互
    
  右栏(功能逻辑)：
    - 条目式描述正常流程
    - callout light-blue 标注关键说明
    - callout light-red 标注异常情况
    - quote-container 标注补充说明
    - mention-doc 引用相关文档
    - text bgcolor="light-yellow" 标注待确认项
-->

<!--
  异常情况模板：
  
  <callout emoji="📎" background-color="light-red">
  【异常情况】{异常场景}：
  - {异常条件1}，Toast 提示：{提示文案}
  - {异常条件2}，Toast 提示：{提示文案}
  <text color="red">**注：{补充说明}**</text>
  </callout>
-->

#### 3.2.2 {子功能名}

<!-- 同上双栏结构 -->

#### 3.2.3 {子功能名}

<!-- 同上双栏结构 -->

### 3.3 数据埋点

详见：{引用外部埋点表格 mention-doc}

### 3.4 {技术策略} (如音频策略/性能策略)

<!-- 
  lark-table:
  列 = 维度 | 场景A | 场景B
  行 = 各技术维度
  关键技术参数用 text color="red" 标注
-->

<!-- 
  冲突仲裁矩阵（如需要）：
  lark-table:
  列/行 = 场景交叉
  用绿色=继续、橙色=打断 标注结果
-->

### 3.5 数据安全

详见：{引用外部数据安全文档}
