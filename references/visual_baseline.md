# 视觉基线模板规范

> 本文档定义 `industry-insight-assistant` HTML 输出的视觉规范。默认 HTML 输出**必须**基于 `templates/briefing_dark_cyber.html` 模板生成，禁止重画 CSS / 重新设计 class 命名 / 自创未在模板中出现的 class。

---

## 一、模板使用原则

### 执行步骤

1. 子 agent 生成 HTML 前**必须**先读取模板：
   ```bash
   cat skills/industry-insight-assistant/templates/briefing_dark_cyber.html
   ```
2. **100% 沿用模板的**：CSS 变量 hex、字体声明、滚动条样式、Header（网格背景 + 径向光晕 + pulse 动画徽章 + 三色渐变 H1 + 4 个 stat-pill）、`news-grid` / `news-card`、`top5-grid` / `top5-card`、`deep-card` 三模块骨架、响应式断点、Footer 极简署名
3. **100% 沿用模板的全部 class 命名**：`news-card` / `nc-head` / `nc-title` / `nc-verify` / `nc-desc` / `nc-tag` / `nc-foot` / `top5-card` / `t5-num` / `t5-title` / `t5-desc` / `t5-data` / `t5-links` / `deep-card` / `deep-block` / `deep-label` / `deep-long` / `deep-judge` / `deep-foot` / `stat-pill` / `badge` 等
4. **只替换内容文本和具体数据**：`<industry>` / `<focus>` / `<time_window>` / 各模块事件数 / 各事件标题描述链接 / `verify` 数字 / `stat-pill` 数字
5. **禁止**：
   - 自创任何模板外的 class 名（如 `scan-*` / `hl-*` / `eyebrow` / `pillbar` 等历史违规命名一旦出现即驳回）
   - 替换 CSS 变量 hex 值（除非 `extra_instruction` 明确要求换色）
   - 改写骨架结构

模板使用方式不是"参考"，是"必须基于此文件作为骨架生成"。视觉自检通过的前提是：**CSS 变量段与模板字节级 diff = 0，class 名集合是模板 class 集合的子集（不能新增）**。

---

## 二、CSS 变量（`:root` 原样写入）

```css
:root {
  --bg: #0d0f18;
  --bg2: #141728;
  --bg3: #1c2035;
  --border: rgba(255,255,255,0.07);

  --purple: #7c5cfc;
  --purple2: #a78bfa;
  --cyan: #22d3ee;

  --yellow: #fbbf24;
  --green: #34d399;
  --pink: #f472b6;
  --red: #f87171;

  --text: #e2e8f0;
  --text2: #94a3b8;
  --text3: #64748b;

  --radius: 14px;
  --radius-sm: 8px;
}
```

---

## 三、字体

```css
font-family: -apple-system, 'PingFang SC', 'Microsoft YaHei', sans-serif;
```

---

## 四、Header 区域

- 网格背景（48px 网格 + 紫色低透明度线条）+ 径向光晕（紫青色光斑双层叠加）
- pulse 动画徽章："**行业洞察助理** · 多源交叉验证"
- 三色渐变 H1（白 → 紫 `#a78bfa` → 青 `#22d3ee`）：显示 `<industry>` · `<focus 简写>`
- 副标题：`YYYY 年 MM 月 DD 日 · 共 N 条 · 覆盖 K 个域名 · 严谨度 <rigor_level>`
- 4 个 `stat-pill` 胶囊：

  | 序号 | 内容 |
  |---|---|
  | 1 | 📰 资讯总数 N 条 |
  | 2 | 🚀 速览 N1 ｜精选 N2 ｜深度 N3 |
  | 3 | 🔗 验证来源 K 个域名 |
  | 4 | ⏰ 时间窗口 `<time_window>` |

---

## 五、模块一【速览】（`news-grid` + `news-card`）

- section icon ⚡（紫色淡背景），title "速览 · X 分钟扫"，count "N1 条"
- 卡片左侧 3px 紫色色条
- 满足完全验证的事件 → 改 `var(--green)` 色条 + "✅ N 源验证"绿色角标
- 仅 1 源支撑的事件 footer 加"⚠️ 上下文事件"灰小字（`text3` 色）
- **`nc-tag` 分类徽章**：每条速览必带分类标签（政策 ⚡ / 市场动态 📊 / 产品发布 🚀 / 资本 💰 / 海外 🌏 / 渠道 🛒 等，按事件性质自动判定），使用 `nc-*` 前缀命名风格沿用 news-card 体系，背景色用 `rgba(124,92,252,0.12)` + 紫色文字

---

## 六、模块二【精选】（`top5-grid` + `top5-card`）

- section icon 🔥（红色淡背景），title "精选 · X 分钟看"，count "N2 条精选"
- 大号渐变数字 01-N2：

  | 序号 | 渐变色 |
  |---|---|
  | n1 | 金 `#fbbf24 → #f59e0b` |
  | n2 | 银 `#e2e8f0 → #94a3b8` |
  | n3 | 铜 `#fb923c → #ea580c` |
  | n4 / n5 | 紫 |

- 自动判定 tag chip：

  | class | 触发 |
  |---|---|
  | `tag-hot` | 🔥 并购 / 重大变动 |
  | `tag-fund` | 💰 融资 |
  | `tag-model` | 🤖 产品 / 🧠 技术 |
  | `tag-policy` | ⚡ 政策 / ✅ N 源验证 |
  | `tag-talent` | 👥 人才流动 |

- desc 用 `<strong>` / `<em>` 串联"内容 + 为什么值得关注 + 一句洞察"三段
- **`t5-data` 数据高亮块**：精选事件携带 1-3 个核心数据（金额 / 增长率 / 时间锚点 / 份额 / 数量）时，用 `t5-data` 容器以 `linear-gradient(90deg, rgba(124,92,252,0.12), rgba(34,211,238,0.10))` 渐变背景突出展示，每个 kv 含 label（小字 text2 色）+ 大字号 `<b>` 数据（紫色 14-16px 加粗）
- `top5-links` 多源链接（每个域名一个标签）

---

## 七、模块三【深度】（`deep-card` 单列宽块）

- section icon 🎯（青色淡背景），title "深度 · X 分钟读"，count "N3 条"
- 左侧 `cyan → purple` 渐变色条
- 内部三级结构：
  - **a) 「核心摘要」** — `cyan` label + 青色淡背景块（1-2 句核心事件）
  - **b) 「深度解读」** — `purple2` label + 200-300 字长文 desc（背景 / 影响 / 可借鉴点）
  - **c) 「趋势研判」** — 紫色淡背景高亮块 `rgba(124,92,252,0.08)` + 3px 紫色左边 + Agent 视角判断
- footer 多源链接 + 来源域名标签

---

## 八、Footer（极简署名，禁止参数回显）

简报是面向**读者**的研究产物，不是面向**执行者**的调试日志。Footer **只保留一行极简署名**，水平居中：

```html
<div class="footer">
  <div class="row" style="justify-content:center;margin-bottom:0">
    <span><b>行业洞察助理</b> · 生成时间 YYYY-MM-DD</span>
  </div>
</div>
```

### 严禁在 Footer 中显示

- ❌ 调用参数回显（`industry=` / `focus=` / `time_window=` / `rigor_level=` / `source_preference=` / `item_count=` / `extra_instruction=` 等任何形式的参数 key-value）
- ❌ 来源域名平铺标签列表（来源已在每条事件 `src` 区的链接中体现，无需 Footer 二次罗列）
- ❌ 降级说明 / 时效性说明 / 模块分布统计 / 事件数明细
- ❌ "简报参数" / "已交叉验证域名" 等标签字样

### 透明度只能通过以下位置体现

- Header 副标题：`YYYY-MM-DD ~ YYYY-MM-DD · 共 N 条 · 严谨度 high`
- Header 4 个 stat-pill 胶囊（事件数 / 模块分布 / 验证来源数 / 时间窗口）
- 每条事件的 `src` 链接区（多个域名标签即代表多源交叉）
- 单源事件卡片内的"⚠️ 上下文事件"显式标注

---

## 九、硬性要求

- **单文件**、**内联 CSS**、**禁止**任何外部 JS / CDN / 图片
- 所有外链 `target="_blank" rel="noopener"`
- 响应式 `@media (max-width: 600px)`：`news-grid` 单列、`top5-card` 竖排、`deep-card` padding 收窄
- 滚动条紫色 webkit thumb（6px 宽）
- pulse 动画、卡片悬浮位移 + 发光阴影效果保留

---

## 十、风格替换（仅在 `extra_instruction` 明确要求时）

若用户在 `extra_instruction` 中提到"换成 XX 色系 / 风格"，可整套替换 CSS 变量，但**必须保留三模块视觉差异**的设计逻辑（速览紧凑 / 精选醒目 / 深度宽块），这是简报易读性的核心。
