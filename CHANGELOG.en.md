# Changelog

> 🌐 Language: [中文](./CHANGELOG.md) | **English**

All notable changes to this project will be documented in this file. Version numbers follow [SemVer 2.0](https://semver.org/).

---

## [1.0.3] · 2026-06-28

### Added
- Adopted **MIT License** as the open-source license
- Bilingual documentation system (README / SKILL / CHANGELOG / NOTICE — Chinese & English)

### Changed
- **Tiered `references/` split**: URL verification rules, visual baseline, rigor levels, source filter lists, dispatch guards, and full SOP execution details are extracted into standalone reference docs for easier maintenance and community contribution
- **SOP externalization**: Full 8-step SOP details are extracted from the main body to [`references/sop.md`](references/sop.md) (and [`references/sop.en.md`](references/sop.en.md)); the main body retains only the entry skeleton (8-step title list + cross-step hard constraints + pre-delivery self-check)
- **Main `SKILL.md` slimmed by ~17%** (399 → 330 lines), retaining only the orchestration skeleton and methodology framework; concrete lists and step details externalized to `references/`
- License declaration changed from "All rights reserved" to standard MIT License

---

## [1.0.2] · 2026-06-26

### Released
- Published on Xiaping Skill Platform
- Passed Xiaping platform's official public review

### Improved
- Verification rules upgrade
- Visual presentation overhaul
- Mobile responsive refinement

---

## [1.0.1] · 2026-06-25

### Improved
- Time window handling refinement
- Verification logging enhancement

---

## [1.0.0] · 2026-06-24

### Initial Release
- First public release
- Multi-tier rigor and time window configurations
- HTML / Markdown dual output formats

---

[1.0.3]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.3
[1.0.2]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.2
[1.0.1]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.1
[1.0.0]: https://github.com/James-Fang1/industry-insight-assistant/releases/tag/v1.0.0
