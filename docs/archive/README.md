# 旧原型档案

[返回文档索引](../README.md)

这里保留 Godot 原型时期的文档。文中的“当前版本”、启动命令、资源路径和完成状态均以写作时为准。旧工程的代码与配置保留在 Git 历史中，美术文件已移除，历史版本也缺少原始图像。

| 主题 | 文档 |
|---|---|
| 当时的项目入口 | [原仓库说明](prototype-readme.md) · [原文档中心](prototype-index.md) |
| 架构 | [总体架构](architecture/game-architecture.md) · [实现笔记](architecture/implementation-notes.md) · [遗留问题](architecture/open-questions.md) |
| 开发与调试 | [开发交接](development/README.md) · [战斗数值](development/combat-balance-runtime.md) · [完整路线地图](development/full-run-route-map.md) · [调试记录](development/debugging-and-git.md) |
| 美术文字资料 | [风格指南](art/style-guide.md) · [风格方向](art/art-direction.md) · [资源清单](art/asset-list.md) · [地图设计](art/map-route-redesign.md) |

原文保留的旧提交编号可能已变化。查找某篇文档的修订记录时，可按文件名追踪移动前的版本，例如 `git log --follow -- docs/archive/art/art-direction.md`。需要查找原型代码时，可用 `git log -- src/ scenes/ content/` 按路径检索。
