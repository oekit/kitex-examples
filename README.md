## 矩阵总览

本仓已移出活跃矩阵（NON_MATRIX_ROOTS，2026-11-23 起）——不再维持本地矩阵表副本，
全矩阵模块清单与依赖关系以 [BOM 伞仓](https://github.com/oekit/oekit) 与
[站点选型指南](https://oekit.github.io/guide/selection.html) 为准。此前本地表自称
「自动生成」，实际 gen_tables 只遍历 MODULES，本仓移出后无生成器覆盖、已停滞漂移
（kitx→authx 改名、pkg/config 删除等均未跟上）——2026-12-01 文档审计 A1 裁决：
删表改指向。依赖严格自底向上；微库已合并为 pkg，旧微库仓已删除。