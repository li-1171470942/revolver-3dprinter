# Revolver

> 一台机器，按需解锁多热端能力。
> One machine, unlock multi-hotend capability on demand.

Revolver 是一个**模块化、可升级**的 3D 打印机开源项目：Z 动龙门 Core-XY 架构 + 封闭打印仓，基础主机预埋全部升级接口，通过选装模块从单色入门平滑升级到 16 热端生产力设备。

## 核心差异化

- **时间解耦**：换料、冲刷、预热从打印时序中剥离，放到侧边工位后台并行执行——换色几乎不占用打印时间。
- **数量解耦**：热端数量不受静态刀库泊位限制，循环流转仓承载最多 16 个独立熔化腔热端——大量颜色、多种喷嘴规格共存。
- **平滑升级**：V1 → V2 → V3 → V4 按需加装，无需更换整机，沉没成本低。
- **原生工程料**：封闭腔体 + 主动仓温控制 + HEPA 过滤，稳定打印 ABS / 尼龙等工程材料。

## 版本路线

| 版本 | 名称 | 核心能力 | 状态 |
|---|---|---|---|
| V1 | 基础版 | 封闭仓 + 单热端，预埋全部升级接口（机械位 / 电机 / CAN） | 规划中 |
| V2 | 静态刀库 | 4 泊位 + 小车耦合拾取，独立熔化腔，几乎无冲刷废料 | 规划中 |
| V3 | 循环流转仓 | 热端库扩展至最多 16 个 | 概念 |
| V4 | 预处理工作站 | 后台并行退料 / 换丝 / 冲刷 / 预热 | 概念 |

## 文档

- [白皮书](docs/whitepaper.md) — 方案与技术细节
- [系统架构](docs/architecture.md) — 架构总览
- [开发路线图](docs/roadmap.md) — 路线与决策门
- [衍生来源与致谢](docs/credits.md) — V1/V2 参考项目与许可证
- [V1 平台选型](docs/hardware/v1-platform-selection.md) — 底子对比与 BOM 框架
- [热端模块接口规格](docs/hardware/hotend-module-spec.md) — 机械 / 气密 / 电气三接口标准（草案 v0.1）

## 目录结构

```
revolver/
├── docs/          # 文档：白皮书 / 架构 / 路线图 / 硬件接口
├── cad/           # 三维模型与工程图（硬件，CERN-OHL-S-2.0）
├── firmware/      # Klipper 配置与自定义模块（GPL-3.0）
└── configs/       # 打印机配置文件
```

## 贡献

欢迎任何形式的贡献：提 Issue、修文档、设计审查、固件开发。请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 社区

- GitHub Issues / Discussions（当前主要渠道）
- 项目处于早期阶段，欢迎在 Discussion 里参与架构讨论

## 许可证

| 部分 | 许可证 |
|---|---|
| 软件 / 固件（firmware/、configs/） | GPL-3.0 |
| 硬件 / CAD（cad/） | CERN-OHL-S-2.0 |
| 文档（docs/、README） | CC BY-SA 4.0 |
