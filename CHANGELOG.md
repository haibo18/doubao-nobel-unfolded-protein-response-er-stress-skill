# Changelog / 变更记录

## 0.1.0 — 2026-12-05

### Added / 新增

- 初始课题仓库：内质网未折叠蛋白反应（UPR）与 ER 应激信号通路。
- 中文 README.md 与英文 README.en.md，章节逐条对齐。
- Lean 4 开放命题 stub（Topic.lean，namespace NobelDaily），lakefile.toml、lean-toolchain、.gitignore。
- Apache-2.0 许可说明。

### Added / English

- Initial topic repository: the unfolded protein response (UPR) and ER-stress signaling.
- Chinese README.md and English README.en.md, aligned section by section.
- Lean 4 open-conjecture stub (Topic.lean, namespace NobelDaily), lakefile.toml, lean-toolchain, .gitignore.
- Apache-2.0 license note.

### Notes / 说明

- Topic.lean 中的 sorry 为开放目标，未完成证明；云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过。
- The sorry in Topic.lean marks an open goal, not a completed proof; the cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed to pass.
