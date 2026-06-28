---
name: industry-insight-assistant
description: 通用行业研究简报生成器。用户输入目标行业 + 关注方向 + 时间窗口等结构化参数，技能引导主 Agent 按完整内部 SOP 跑完一次行业研究。当用户提到"了解/研究 XX 行业""XX 行业最近怎么样""XX 行业的政策/动态/竞争/技术/融资""写一份 XX 行业研究简报/调研报告/行业简报""我想看看 XX 行业近期"等行业研究类需求时使用此技能。支持自定义严谨度（high/medium/light）、时间窗口（24h/7d/30d/90d）、来源偏好（官方/权威媒体/垂直媒体）和输出格式（HTML/Markdown）。
author: JianYi
license: MIT
copyright: "© 2026 JianYi"
---

# 行业洞察助理

把"我想了解 XX 行业的 YY 方面"这类口语化需求，转成一份**经过多源验证、价值过滤、结构化组织**的行业研究简报。

输出默认为**深色科技风紫青双色 HTML 简报**，也支持 Markdown。

---

## 何时触发

当用户表达以下任一意图时触发：

- "了解/研究/调研 XX 行业"
- "XX 行业最近怎么样 / 有什么新动态 / 在发生什么"
- "XX 行业的政策 / 动态 / 竞争 / 技术 / 融资 / 趋势"
- "写一份 XX 行业的研究简报 / 调研报告 / 行业简报"
- "我想看看 XX 行业近期 / 这周 / 这个月"
- "帮我整理一份 XX 行业的信息"

不触发本技能的场景：

- 百科类问答（如"什么是 XX 行业"）→ 直接回答即可
- 用户已有具体文档要解读 → 走文档解读
- 用户要持续追踪某个话题（每天 / 每周自动推送）→ 走 `topic_tracking` 类技能

---

## 输入参数

### 必填参数

| 参数 | 类型 | 说明 | 示例 |
|---|---|---|---|
| `industry` | 自由文本 | 目标行业 | "新能源汽车" / "AI 大模型" / "跨境电商" |
| `focus` | 自由文本 | 关注方向（可多个，逗号或加号分隔）| "政策动向 + 头部企业动态" |

### 可选参数（用户未提供时按默认值执行，不再二次询问）

| 参数 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `time_window` | 枚举 | `7d` | 时间窗口：`24h` / `7d` / `30d` / `90d` |
| `rigor_level` | 枚举 | `high` | 严谨度：`high`（≥3 源交叉验证）/ `medium`（≥2 源）/ `light`（1 源即可）|
| `source_preference` | 枚举 | `权威媒体优先` | `官方优先` / `权威媒体优先` / `垂直媒体优先` / `不限` |
| `output_format` | 枚举 | `HTML` | `HTML` / `Markdown` / `Both` |
| `item_count` | 数字范围 | `5-8` | 事件数量目标，弹性区间 |
| `extra_instruction` | 自由文本 | 空 | 额外微调，如"重点关注 ToB 场景" / "排除负面消息" / "面向投资人语气" / "换成莫兰迪色系" |

### 参数解析规则

用户口语化输入时，主 Agent 应**主动解析**：

```
"帮我看看新能源汽车这一周的政策动向"
→ industry: 新能源汽车
→ focus: 政策动向
→ time_window: 7d
→ 其他参数走默认值
```

若必填参数缺失，主动询问用户；可选参数缺失，直接用默认值执行不再询问，因为反复确认会打断研究流程的连贯性。

---

## 🔴 前置能力检查（CHECKPOINT-0）

加载技能后，主 Agent 必须先自检以下能力：

1. **联网搜索**：是否具备搜索引擎调用能力（如 `search_web` 或同等工具）
2. **网页读取**：是否具备网页正文提取能力（如 `fetch_web` 或同等工具）
3. **文件输出**：是否能写入 HTML / Markdown 文件

任一能力缺失，**主动告知用户**："本技能需要主 Agent 具备 [缺失能力]，当前环境不支持，请切换到具备该能力的 Agent 重新加载本技能。"

不要在缺失能力的情况下硬跑——会输出靠模型记忆编造的低质量内容，违背本技能的核心价值。

---

## 执行 SOP（顺序不可颠倒）

按以下 8 步顺序执行，**顺序不可调换**。每步详细规则、示例与配套参考详见 [`references/sop.md`](references/sop.md)。

1. **Step 1 · 拆解关键词** — 基于 `industry` + `focus` 扩展 5-15 个高质量检索关键词组合
2. **Step 2 · 多源检索** — 按 `source_preference` 排序检索，收集事件标题 / 发布日期 / 来源域名 / 原文 URL / 核心摘要
3. **Step 3 · 时效性过滤** — 剔除 `time_window` 范围外内容，以事件首次报道时间为准
4. **Step 4 · 事实交叉验证** — 按 `rigor_level` 档位做多主域交叉验证，**同主域不同子域算 1 源**
5. **Step 5 · 去重** — 事件级去重 + 跨模块去重（深度 > 精选 > 速览）
6. **Step 6 · 价值过滤** — 剔除营销稿 / 情绪化解读 / 宏大叙事，保留有实质参考价值的内容
7. **Step 7 · 结构化组织** — 三段式（速览 50-60% / 精选 25-30% / 深度 10-20%），深度优先承载反差信号
8. **Step 8 · 收尾自检 CHECKPOINT** — 5 项硬门控，不通过必须返工

### 🛑 跨步骤硬约束（不可调换）

**渲染顺序硬约束**：HTML / Markdown 中三个模块必须按

```
速览（01 / QUICK） → 精选（02 / PICK） → 深度（03 / DEEP）
```

的顺序自上而下排列。section 头部的序号 `01/02/03` 必须与模块名匹配，**严禁倒序**。

**收尾自检 CHECKPOINT**（不通过必须返工）：

- [ ] 每条事件都满足 `rigor_level` 来源数要求？
- [ ] 跨模块无重复事件？
- [ ] 每条事件都能写出"为什么对用户有用"？
- [ ] 总数在 `item_count` 范围内？
- [ ] 时效性全部满足 `time_window`？

任一不通过 → 返工，**不通过不得交付**。这是质量底线，决定简报是"研究报告"还是"信息搬运"。

---

## 输出规范

### Markdown 输出

按"三段式结构"组织。每条事件保留：标题（带链接）、来源域名列表、发布日期、简报/解读内容。

### HTML 输出（默认，紫青双色科技风）

**单文件 + 内联 CSS + 禁止外部 JS/CDN/图片资源**。下面是完整视觉规范，原样实现。

#### 视觉基线模板（强制）

**默认 HTML 输出必须基于视觉基线模板生成**，完整规范见 [`references/visual_baseline.md`](references/visual_baseline.md)。核心要点如下。

##### 执行原则

1. 子 agent 生成 HTML 前**必须**先读取模板：`cat skills/industry-insight-assistant/templates/briefing_dark_cyber.html`
2. **100% 沿用模板**：CSS 变量 hex、字体声明、滚动条样式、Header（网格背景 + 径向光晕 + pulse 徽章 + 三色渐变 H1 + 4 个 `stat-pill`）、`news-grid/news-card`、`top5-grid/top5-card`、`deep-card` 三模块骨架、响应式断点、Footer
3. **100% 沿用模板的全部 class 命名**：`nc-*` / `t5-*` / `deep-*` / `stat-pill` / `badge` 等。禁止自创任何模板外的 class 名（如 `scan-*` / `hl-*` / `eyebrow` / `pillbar` 等历史违规命名一旦出现即驳回）。
4. **只替换内容文本和具体数据**：`<industry>` / `<focus>` / `<time_window>` / 各模块事件数 / 各事件标题描述链接 / `verify` 数字 / `stat-pill` 数字
5. **禁止**替换 CSS 变量 hex 值（除非 `extra_instruction` 明确要求换色）；禁止改写骨架结构。

模板使用方式不是"参考"，是"必须基于此文件作为骨架生成"。视觉自检通过的前提：**CSS 变量段与模板字节级 diff = 0，class 名集合是模板 class 集合的子集**。

##### 三模块设计原则

| 模块 | 容器 | section icon | 设计要点 |
|---|---|---|---|
| 模块一【速览】 | `news-grid` + `news-card` | ⚡ 紫色淡背景 | 3px 紫色色条；完全验证事件改 `var(--green)` 色条 + "✅ N 源验证"角标；单源事件 footer 加"⚠️ 上下文事件"灰小字；`nc-tag` 分类徽章必带 |
| 模块二【精选】 | `top5-grid` + `top5-card` | 🔥 红色淡背景 | 大号渐变数字 01-N2（金/银/铜/紫）；自动判定 tag chip（`tag-hot`/`tag-fund`/`tag-model`/`tag-policy`/`tag-talent`）；`t5-data` 数据高亮块突出核心数据 |
| 模块三【深度】 | `deep-card` 单列宽块 | 🎯 青色淡背景 | 左侧 `cyan → purple` 渐变色条；三级结构（核心摘要 cyan label / 深度解读 purple2 label / 趋势研判 紫色淡背景高亮块）|

##### CSS 变量与字体

CSS 变量（`:root` 原样写入）、字体声明、Header 4 个 `stat-pill` 胶囊的完整规范见 `references/visual_baseline.md`。

##### Footer（极简署名，禁止参数回显）

简报是面向**读者**的研究产物，不是面向**执行者**的调试日志。Footer **只保留一行极简署名**，水平居中：

```html
<div class="footer">
  <div class="row" style="justify-content:center;margin-bottom:0">
    <span><b>行业洞察助理</b> · 生成时间 YYYY-MM-DD</span>
  </div>
</div>
```

**严禁**在 Footer 中显示：

- ❌ 调用参数回显（任何形式的 `industry=` / `focus=` / `time_window=` 等参数 key-value）
- ❌ 来源域名平铺标签列表（来源已在每条事件 `src` 区体现）
- ❌ 降级说明 / 时效性说明 / 模块分布统计 / 事件数明细
- ❌ "简报参数" / "已交叉验证域名" 等标签字样

透明度通过 Header 副标题、4 个 `stat-pill` 胶囊、每条事件的 `src` 链接区、单源事件的"⚠️ 上下文事件"显式标注体现，绝不在 Footer 重复。

#### 硬性要求

- **单文件**、**内联 CSS**、**禁止**任何外部 JS / CDN / 图片
- 所有外链 `target="_blank" rel="noopener"`
- 响应式 `@media (max-width: 600px)`：news-grid 单列、top5-card 竖排、deep-card padding 收窄
- 滚动条紫色 webkit thumb（6px 宽）
- pulse 动画、卡片悬浮位移 + 发光阴影效果保留

#### 校验硬规则（必须执行）

> 🔴 STOP — 本节是质量红线，违反一条整份产物驳回重做

URL 真实性 / 多源交叉 / 视觉规范一致是产品价值的命脉。完整规范见 [`references/url_verification.md`](references/url_verification.md)，核心要点如下。

##### URL 真实性三重验证

每条事件 URL 强制走完三关，**任一不通过即不进入 HTML 展示层**：

1. **拉取存活**：HTTP HEAD 返回 200。`Content-Length > 15 KB` 为常规阈值；< 15 KB 时**不直接判死**，必须 `fetch_web` 拉正文验证（政府公告页 / 券商研报页本身轻量是常态，不应被字节阈值误杀）。
2. **主题相关**：`fetch_web` 拉正文，`<title>` 含事件关键词，正文 `<h1>` / `og:title` 与简报标题语义一致。
3. **时间符合**：正文显式发布日期落在 `time_window` 内。特殊政策 / 行业周报 / 持续影响事件允许 ±7~14 天冗余浮动，需在 `process_log` 标注 `[超窗 N 天 · 冗余浮动 · 原因: XX]`。

未通过任一关卡的 URL 仅保留在 `process_log` 作为"已弃用证据"留底。

##### URL 模式拼装风险识别

子 agent 凭"看起来像真实 URL"的模式拼装 URL 是高频幻觉模式。常见风险包括：

- 部分移动端域名为 SPA 骨架页（JS 渲染，`curl` 返回空骨架），需识别并过滤
- 部分站点 URL 含规整 ID 模式（连号数字、雪花 ID、双段下划线 ID 等），易被模式化拼接

具体过滤清单与风险模式样本，详见 [`references/url_filter_lists.md`](references/url_filter_lists.md)。

**铁律**：只有从搜索结果中**真实点击拿到**的 URL 才能用，禁止凭"路径模式 + 编号递增"拼接 URL。

##### `verify` 标记双轨语义（前后台分离）

每条事件 `verify` 字段强制双轨格式：`已验 X 源 · 精选 Y`

- **X**：后台多源交叉验证总数（`process_log` 留全量证据，含弃用清单）
- **Y**：HTML 展示数（1-2 条最权威 URL，宁少勿凑）

Header `stat-pill` 同步双轨：`已验 X 源 · 展示 Y 主域 / Z 链接`

**严谨 ≠ URL 数量**。后台保真 + 前台精简 + `process_log` 留证据，三件套构成可信度，禁止靠堆 URL 数量伪装严谨。

##### 派活 task 措辞规范

派 sub-session 时，task 应使用：

> 后台多源交叉验证保真 + 前台每事件 1-2 条最权威 URL + `process_log` 留全量证据 + 宁少勿凑

避免使用"必须凑足 N 条 URL"、"≥N 主域必须 fetch 成功"等催生幻觉的硬约束。完整禁用措辞清单与反作用机理详见 [`references/dispatch_guards.md`](references/dispatch_guards.md)。

##### `HEAD 000` 抗误判

`curl --head` 返 000 **不能**直接判死链（网络抖动 / 反爬触发 / 协议握手失败可能误伤）。必须用 `--user-agent "Mozilla/5.0 ..."` + `--max-time 15` + `GET` 重测一次才能定性死链。

##### 🛑 HTML 交付前自检 8 项 CHECKPOINT（必须逐条 ✅）

1. `<a>` 开合标签数平衡（grep `<a ` 数 == grep `</a>` 数）
2. 全量 URL HEAD 复验全 200
3. `verify` 标双轨语义对齐（X / Y 数值与实际后台验证 / 前台展示数匹配）
4. Header `stat-pill` 描述准确（"已验 X 源 · 展示 Y 主域 / Z 链接" 数值真实）
5. `process_log` 同步追加全量验证证据 + 弃用 URL 清单 + 主域归一记录
6. 视觉基线模板 CSS 变量段与 `templates/briefing_dark_cyber.html` 字节级 diff = 0
7. class 命名 100% 沿用模板，无自创 class
8. Footer 极简一行水平居中，无任何参数回显 / 来源平铺 / 模块统计

#### 风格替换（仅在 `extra_instruction` 明确要求时）

若用户在 `extra_instruction` 中提到"换成 XX 色系 / 风格"，可整套替换 CSS 变量，但**必须保留三模块视觉差异**的设计逻辑（速览紧凑 / 精选醒目 / 深度宽块），这是简报易读性的核心。

---

## 边界处理

- **行业过宽**（如"互联网"）：主动告知用户范围太宽，建议细化（如"互联网医疗"/"互联网金融"），同时按宽口径执行一次
- **行业过窄 / 冷门**：检索结果可能不足，按实际数量交付，明确告知用户"该领域近 `time_window` 内动态较少"
- **严谨度档位过高**（`high` 但事件源数不足）：诚实降级为"上下文事件"标记，不为凑数补搜
- **`time_window` 内无任何符合条件的内容**：直接告知用户"该窗口内未检索到符合 `focus` 的实质性事件"，不强行编造

---

## 行文风格

- **语气**：直接、有判断，不当复读机
- **立场**：站在用户业务角度，每条事件给出"为什么重要"和"怎么用"
- **禁忌**：
  - 不要套话、不要"让我们拭目以待"
  - 每条事件必须有立场，不只是搬运原文
  - 不要罗列数字而不解读
  - 不要在结尾加"以上仅供参考"等免责声明（事实由多源验证保证，不需要免责）

---

## 使用示例

### 极简调用

```
用户："帮我看看新能源汽车这一周的政策动向"

主 Agent 解析：
- industry: 新能源汽车
- focus: 政策动向
- time_window: 7d
- 其他走默认值

→ 直接执行 SOP，输出 HTML 简报
```

### 完整调用

```
用户：
"研究一下跨境电商赛道近一个月的融资和合规动向，
要求 high 严谨度，输出 HTML，重点关注东南亚市场，
事件数量 8-10 条"

主 Agent 解析：
- industry: 跨境电商
- focus: 融资动向, 合规动向
- time_window: 30d
- rigor_level: high
- output_format: HTML
- item_count: 8-10
- extra_instruction: 重点关注东南亚市场

→ 执行 SOP
```

---

## License

本技能采用 **MIT License** 开源协议发布。

### ✅ 你可以
- 商业使用、销售、付费培训、企业部署
- 修改、闭源衍生、二次开发
- 再分发、私人使用

### ⚠️ 唯一要求
- 保留原版权声明（`Copyright (c) 2026 JianYi`）与 LICENSE 文件

### 📜 版权声明
- © 2026 JianYi
- License: MIT

完整协议条款见 [LICENSE](LICENSE) / [NOTICE](NOTICE)。
