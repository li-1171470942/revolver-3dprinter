# 衍生来源与致谢（Credits & Derivative Sources）

> Revolver 的 V1 / V2 采用「站在巨人肩膀上」策略：基于开源社区成熟项目做衍生与改造，把精力集中在 V3/V4 的核心差异化上。本文件记录所有参考/派生来源，履行开源许可义务（署名、许可传播、来源声明）。

## 使用原则（怎么"抄"才算合规）

1. **复制文件**：保留上游文件头版权声明与 LICENSE，放入独立目录并注明来源。
2. **改造设计**：基于上游 CAD/固件修改的派生文件，遵循上游许可证传播要求（见下），在文件头注明「Derived from <project>」。
3. **抄思路**：仅参考原理/结构、不复制文件，在本表「用途」列注明灵感来源即可。
4. **社区回馈**：对上游项目提交改进 PR，保持社区关系（开源礼仪 + 长期维护成本分摊）。

## 许可证速查

| 项目 | 许可证 | 能否复制/改造 | 分发义务 |
|---|---|---|---|
| DAKSH V2 | **CC0-1.0**（公共领域） | ✅ 完全自由 | 无强制义务（见下方注意②） |
| StealthChanger | GPL-3.0（含 CAD/STL） | ✅ 可抄可改 | 衍生文件必须保持 GPL-3.0 分发 |
| Lineux-Toolchanger | GPL-3.0 | ✅ 可抄可改 | 衍生文件必须保持 GPL-3.0 分发 |
| CxChanger | GPL-3.0 | ✅ 可抄可改 | 衍生文件必须保持 GPL-3.0 分发 |
| Klipper_ToolChanger | GPL-3.0 | ✅ 可抄可改 | 衍生文件必须保持 GPL-3.0 分发 |
| Voron Trident / RatRig V-Core | CERN-OHL / GPL 混合（按具体组件） | ✅ | 按各组件声明 |

## V1 基础版（封闭仓 CoreXY）参考来源

| 项目 | 许可证 | 用途 | 状态 |
|---|---|---|---|
| Voron Trident | CERN-OHL-S | **架构同源**：热床固定 + 龙门 Z 升降 CoreXY + 封闭仓，与 Revolver V1 架构完全一致，作为 V1 机械底子 | 待选型确认 |
| RatRig V-Core 3/4 | 混合 | 替代底子 / 运动组件参照 | 待选型确认 |
| Klipper + Moonraker + Mainsail/Fluidd | GPL-3.0 | 固件栈，直接采用 | 确定采用 |
| Voron 官方文档（装配手册/调参指南） | CC BY-SA | 文档与调参流程参照 | 参考 |

## V2 静态刀库（换刀系统）参考来源

| 项目 | 许可证 | 用途 | 状态 |
|---|---|---|---|
| DAKSH V2（ankurv2k6，332★） | CC0-1.0 | **首选换刀机构底子**：全 3D 打印机械换刀 + 封闭仓 + 双工具校正，最贴合 Revolver V2 | 待设计确认 |
| StealthChanger（DraftShift，1145★） | GPL-3.0 | 耦合机构 / 生态运营参照（社区最大） | 参考 |
| CxChanger（cx330-TXY，232★） | GPL-3.0 | **预热调度思想参照**：切片器提前预热 + 麦克斯韦磁吸 + 堵嘴防漏 | 重点研究 |
| TypQxQ/Klipper_ToolChanger | GPL-3.0 | 换刀固件框架（Klipper 插件），Active/Standby/Off 温控 | 确定采用 |
| Lineux-Toolchanger | GPL-3.0 | Dockslide 可收纳坞思路 | 参考 |

## 注意事项

1. **GPL-3.0 传染**：从 GPL-3.0 项目复用的文件，衍生后必须继续以 GPL-3.0 分发。Revolver 的 firmware/ 本身就是 GPL-3.0，**无冲突**；但从 StealthChanger 等复用的 CAD 文件属于硬件 GPL，需在 cad/ 下单独标注许可证（与 Revolver 自研部分的 CERN-OHL-S 分区存放、分区声明）。
2. **DAKSH 的双重表述**：仓库 LICENSE 文件为 CC0-1.0（公共领域，法律上可任意使用），但 README 文字写了 "for non commercial purposes"。纯开源项目无碍；**若将来商业化卖整机，需先与作者确认**或改选其他底子。
3. **引用前逐个复核**：上表许可证以 2026-08-19 GitHub API 查询为准，开始复制文件前请再核对一次目标仓库的 LICENSE。
