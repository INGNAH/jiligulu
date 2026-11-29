# 旧试玩归档（v0.4 餐厅原型）

本目录完整保存了 2026-11-17 至 2026-11-29 期间开发的《星灯火锅店》旧版餐厅独立试玩原型（v0.2 – v0.4），**原有目录结构保持不变**，方便后续新项目直接查阅、对照试玩或复用底层代码。

## 目录内容

- `hotpot/`：Godot 4.6.3 完整工程（含全部代码、场景、测试与美术素材）
  - 可优先复用的底层模块参考：
    - `hotpot/systems/save_store.gd` / `settings_store.gd`（三存档位、备份恢复、校验与迁移机制）
    - `hotpot/systems/dishes.gd` / `recipes.gd` / `patrons.gd`（表驱动菜品、口味 Tag 与加料逻辑思路）
    - `hotpot/art/` 与 `hotpot/rendering/art_renderer.gd`（SpriteSpec / ArtPack 分层美术接入与回退适配器）
    - `hotpot/tests/`（17 组 Godot 无头回归测试写法参考）
- `docs/`：旧版设计文档、开发路线图、Sprint 分派单与美术交付规范
  - 其中 `docs/art/美术制作与交付说明.md` 中的 **2026-11-19 Q 版像素视觉基准** 与 `docs/art/references/` 仍可供新项目参考。

## 如何运行旧试玩或跑回归测试

使用 Godot 4.6.3 打开 `archive/v0.4-hotpot/hotpot/project.godot` 按 F5，或运行：

```sh
godot --path archive/v0.4-hotpot/hotpot
```

独立数据目录跑单组无头测试示例：

```sh
XDG_DATA_HOME=/tmp/starpot-smoke godot --headless --path archive/v0.4-hotpot/hotpot --script res://tests/smoke.gd
```

## 历史可下载构建与分支索引

以下历史分支和标签仅存放当时导出的试玩包或截图，已保留在 GitHub 远程供随时取用：

- 2026-11-26 营业现场后厨 Windows 试玩分支：[`demo-windows-de60436`](https://github.com/INGNAH/jiligulu/tree/demo-windows-de60436)
- 2026-11-23 Windows 试玩包分支：[`downloads-1123`](https://github.com/INGNAH/jiligulu/tree/downloads-1123)
- v0.3.1 Windows 试玩归档标签：[`v0.3.1`](https://github.com/INGNAH/jiligulu/tree/v0.3.1)
