# G1-A 终验归档 MANIFEST · 2026-12-27（2026-12-27 21:06 更正版）

- generated_at: 2026-12-27T21:03:05.811010+08:00
- content files (excl. MANIFEST.md / MANIFEST.sha256): **106**; total_bytes: **1125246**
- 校验方式：`sha256sum -c MANIFEST.sha256`（GNU/Unix 环境）；每行 `<sha256>  <posix relpath>`。

## 关键文件 sha256
- `外部Docker试跑-G1-A证据报告-20261227.md` — 17834 B / sha256 `020de481f96ac531c772d0475d9424ac3d66d872e31cab6341570b96d3c635b4`
- `外部Docker试跑-G1-A终验补充核验-20261227.md` — 11040 B / sha256 `cab1ab56ee50ad42804abf822abdc526071e2296dd2c36385fa29914a8d64956`
- `GPT建议44-回执-G1-A终验阶段性完成与E1E2E5只读补查-20261227.md` — 6759 B / sha256 `2ae1c7a094bbc643c3c94460bc91e1abed82e5f2699f21943808ff31269ad2c1`
- `MANIFEST.md` — 本文件（元文件，不列入 MANIFEST.sha256）
- `MANIFEST.sha256` — 11201 B（106 行）

## 内容结构（更正后的真实计数）
- 顶层文档：3 文件（G1-A 证据报告 / 终验补充核验 / GPT44 回执）
- `evidence/`：71 文件（G1-A 原始证据 00–13 编号 + 09_job_object_logs）
- `scripts/`：25 文件（G1-A 脚本 ps1/py）
- `evidence-e1e2e5/`：6 文件（E-1/E-2/E-5 只读补查证据 14–16 编号）
- `refs/`：1 文件（GPT建议44.txt）

## 更正记录（依据 GPT建议45，2026-12-27 21:06）
- **A-2 更正**：上一版 MANIFEST.md 的 `evidence/（0 文件）`、`scripts/（0 文件）`、`evidence-e1e2e5/（0 文件）` 为脚本按 `/` 前缀匹配 Windows 反斜杠相对路径所致错误；现改为真实计数 `evidence/ 71`、`scripts/ 25`、`evidence-e1e2e5/ 6`、`refs/ 1`。
- **MANIFEST.sha256 路径**：上一版为 Windows 反斜杠（如 `evidence-e1e2e5\...`）；现统一为 POSIX `/`，106 条记录数不变，哈希值不变（逐文件内容未改动）。
- **A-1 说明**：`03-GPT建议44-回执` 中「105 文件 / 1.12 MB / 105/105」是 20:33 首次打包时的旧数字（当时尚未加入 `16_final_recheck`）；原始回执保留不改（历史记录），最终归档 = **106 内容文件 / 106 条 MANIFEST / total_bytes 1125246**。
- 其他：原始证据/脚本/doc 内容均未改动；本次仅修正两个 MANIFEST 元文件并重新打 zip。

