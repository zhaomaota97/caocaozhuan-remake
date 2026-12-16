# 三国志曹操传逆向工程

完整成果入口：[analysis/README.md](analysis/README.md)

当前权威验证清单：[analysis/verification-manifest.json](analysis/verification-manifest.json)

总览报告：[analysis/reverse-engineering-status.md](analysis/reverse-engineering-status.md)

覆盖缺口审计：[analysis/reverse-coverage-audit.md](analysis/reverse-coverage-audit.md)

机器可读缺口：[analysis/reverse-coverage-audit.json](analysis/reverse-coverage-audit.json)

独立重制项目：[../caocaozhuan-remake](../caocaozhuan-remake)

所有动态探针位于 `tools/`，原版运行时副本位于 `analysis/runtime-game/`。
探针会明确记录替换的 UI/渲染叶和未完成边界；当前结果不是完整游戏等价实现，
而是一组可复现的静态分析、格式解码和原版动态验证成果。开放项集中记录在
`analysis/reverse-engineering-status.md`。
