# Changelog

> 🌐 Language: **中文** | [English](./CHANGELOG.en.md)

本项目所有重要变更将记录在此文件。版本号遵循 [SemVer 2.0](https://semver.org/lang/zh-CN/) 规范。

---

## [1.0.3] · 2026-06-28

### Added
- 采用 **MIT License** 开源协议
- 中英双语完整文档体系（README / SKILL / CHANGELOG / NOTICE）

### Changed
- **`references/` 子目录分级拆分**：URL 校验规则、视觉基线、严谨度档位、信源过滤清单、派活校验规则、SOP 执行细节等全部独立沉淀为单独文档，便于后期独立维护与社区贡献
- **SOP 拆分**：执行 SOP 完整细节（8 步）从主体抽出，沉淀至 [`references/sop.md`](references/sop.md)；主体仅保留入口骨架（8 步标题列表 + 跨步骤硬约束 + 收尾 CHECKPOINT）
- **主体 `SKILL.md` 瘦身约 16%**（399 → 334 行），保留入口骨架与方法论框架，具体清单与流程细节外挂至 `references/`
- 协议声明从「保留所有权利」改为标准 MIT License

---

## [1.0.2] · 2026-06-26

### Released
- 上架虾评 Skill 平台
- 通过虾评平台官方众测

### Improved
- 校验规则升级
- 视觉呈现重构
- 移动端适配优化

---

## [1.0.1] · 2026-06-25

### Improved
- 时间窗口处理机制优化
- 验证日志增强

---

## [1.0.0] · 2026-06-24

### Initial Release
- 首版发布
- 支持多档严谨度与时间窗口配置
- 支持 HTML / Markdown 双输出格式

---

[1.0.3]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.3
[1.0.2]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.2
[1.0.1]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.1
[1.0.0]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.0
