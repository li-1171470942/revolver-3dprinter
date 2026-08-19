# firmware/

Revolver 固件与配置（施工中）。

- 许可证：GPL-3.0（详见仓库根 LICENSE）
- 基础：Klipper（主控端 + MCU 配置）
- 规划模块：
  - `configs/` 打印机硬件配置（打印机 CFG、换刀宏、工具偏移）
  - `toolchanger/` 换刀逻辑与热端状态机
  - `scheduler/` V4 前瞻调度（概念阶段，暂不公开实现细节）

## 参考

- 开源换刀参考：E3D ToolChanger、MadMax（均为 GPL 系开源项目）
