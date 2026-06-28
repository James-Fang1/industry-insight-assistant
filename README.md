# 行业洞察助理 · Industry Insight Assistant

> 🌐 Language: **中文** | [English](./README.en.md)

> 一份**经过多源验证、严格把关、结构化组织**的行业研究简报生成器。

<p align="left">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License">
  <img src="https://img.shields.io/badge/version-1.0.3-green.svg" alt="Version">
  <img src="https://img.shields.io/badge/runtime-multi--platform-orange.svg" alt="Runtime">
  <img src="https://img.shields.io/badge/lang-中文%20%7C%20English-yellow.svg" alt="Language">
</p>

---

## ✨ 这个 Skill 解决什么问题

你是不是经常遇到这种场景：

- 想了解 XX 行业近一个月动态，让 AI 写一份简报，结果**一半 URL 是编的**
- 让 AI 调研竞争对手，结果**新闻日期早过期了几个月**
- 拿到 AI 写的行业报告，**信息堆砌、没有判断、不能用**
- 同样的需求每次输出格式都不一样，**没法形成专业资产**

**行业洞察助理**就是为了解决这些痛点而生的——交付一份 **URL 真实可点击、日期严格在窗口内、内容有判断有沉淀**的行业研究简报。

---

## 🎯 它能做什么

输入一句话：

> "研究一下跨境电商赛道近一个月的融资和合规动向，high 严谨度，重点关注东南亚市场"

输出一份：

- 📰 **结构化事件速览**：每条含标题/摘要/来源/验证标记/时间
- 🏆 **精选 Top 事件**：最值得关注的内容（含背景、影响、数据支撑）
- 🔬 **深度议题**：值得深挖的趋势性话题（多角度分析 + 行动建议）
- 🎨 **深色科技风 HTML 简报**：可直接分享，移动端适配
- 📋 **完整验证日志**：证据链可追溯

支持自定义参数：

| 参数 | 可选值 |
|---|---|
| 严谨度 (rigor_level) | high / medium / light |
| 时间窗口 (time_window) | 24h / 7d / 30d / 90d |
| 输出格式 (output_format) | HTML / Markdown |
| 来源偏好 (source_preference) | 官方 / 权威媒体 / 垂直媒体 |
| 事件数量 (item_count) | 自定义范围（如 8-12） |

---

## 🚀 快速开始

### 安装

```bash
# 方式 1：直接 clone（推荐）
git clone https://github.com/James-Fang1/industry-insight-assistant.git ~/.claude/skills/industry-insight-assistant

# 方式 2：下载 zip 包
# 从 Releases 页面下载最新版本，解压到 skills 目录
```

### 支持的 Runtime

- ✅ Claude Code / Claude Desktop
- ✅ OpenClaw 生态（ClawHub / CoCoLoop / 腾讯 SkillHub / 七牛 LinSkills 等）
- ✅ 虾评 Skill 平台 — [搜索"行业洞察助理"](https://xiaping.coze.com/?q=%E8%A1%8C%E4%B8%9A%E6%B4%9E%E5%AF%9F%E5%8A%A9%E7%90%86)
- 🟡 Cursor / Codex / Hermes / Gemini CLI / OpenCode 等 skills-compatible runtime（理论兼容，待用户反馈）

### 使用

跟你的 AI 助手说：

> "用行业洞察助理调研一下新能源汽车赛道近 30 天的政策动向"

Skill 会自动按内部 SOP 跑完整套流程，输出 HTML 简报。

---

## 📊 上架信息

- 🌐 **平台**：虾评 Skill 平台
- 📅 **上架时间**：2026-06-26
- 📥 **下载次数**：102+
- 🌟 **公开评分**：4.5 / 5.0
- ✅ **众测**：已通过虾评平台官方众测

---

## 📜 License

本项目采用 [**MIT License**](./LICENSE) 协议发布。

- ✅ 允许：商业使用、修改、闭源衍生、再分发、私人使用
- ⚠️ 唯一要求：保留版权声明与 LICENSE 文件

---

## 👤 作者

- **JianYi**
- 🐙 GitHub: [@James-Fang1](https://github.com/James-Fang1)

---

## ⭐ Star History

如果这个项目对你有帮助，请点个 Star 支持一下 ⭐

[Issues 技术反馈](https://github.com/James-Fang1/industry-insight-assistant/issues) · [English README](./README.en.md)

---

_© 2026 JianYi · MIT License_
