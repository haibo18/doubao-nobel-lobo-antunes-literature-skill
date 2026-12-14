# Changelog / 更新日志

All notable changes to this project are documented here.
本项目的所有重要变更均记录于此。

The format is based on Keep a Changelog, and this project adheres to
Semantic Versioning. 格式基于 Keep a Changelog，项目遵循语义化版本。

## [0.1.0] - 2026-12-14

### Added / 新增

- Initial public repository for the Literature Nobel-track topic
  "António Lobo Antunes: Portuguese colonial-war memory fiction, the
  military-psychiatrist narrative voice, and the long Nobel Literature track
  (Camões 2007, Jerusalem Prize 2005, Juan Rulfo 2008, Pléiade 2018; d. March
  2026, not awarded the Nobel Prize)."
  文学诺奖轨道课题「安东尼奥·洛博·安图内斯：葡萄牙殖民战争记忆小说、
  军医—精神病学叙事声音与长期诺贝尔文学奖轨道（2007 卡蒙斯奖、2005
  耶路撒冷奖、2008 Juan Rulfo 奖、2018 入选七星文库；2026 年 3 月逝世，
  未获诺贝尔文学奖）」初始公开仓库。
- Chinese README.md and aligned English README.en.md.
  中文 README.md 与逐条对齐的英文版 README.en.md。
- Lean 4 open-problem stub Topic.lean (namespace NobelDaily; candidateStatement
  placeholder; `sorry` open goal, NOT proved).
  Lean 4 开放命题存根 Topic.lean（namespace NobelDaily；candidateStatement 占位；
  `sorry` 为开放目标，未完成证明）。
- lakefile.toml (lean_lib NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore, this CHANGELOG.md.
  lakefile.toml（lean_lib NobelDaily）、lean-toolchain
  （leanprover/lean4:v4.37.0-rc1）、.gitignore 与本 CHANGELOG.md。

### Honesty note / 诚实边界

"有望获奖" 是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；
云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，`sorry` 不代表已完成证明。
"Nobel-worthy" here is a topic-selection judgment based on public visibility and
influence; it is not a prize prediction and reports no original research. The
cloud runtime has no Lean toolchain or Mathlib cache, so `lake build` is not
guaranteed, and `sorry` does not mean a proof has been completed.
