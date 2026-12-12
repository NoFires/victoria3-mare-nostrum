[English](README.md) | [简体中文](README_CN.md)

# 我们的海：海洋主权 Mare Nostrum: Maritime Sovereignty `[早期测试版 v0.1.2]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3854945281-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281&l=schinese)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#版本信息)

> **⚠ 早期测试版说明（v0.1.2）：**首个公开测试版本，核心机制与相关事件均已可用，数值平衡和后续事件仍在调整中，欢迎反馈问题和建议。

**《我们的海：海洋主权》**是面向 **Victoria 3（`1.15.*`）** 的海洋主权与航道控制 Mod。玩家可以派遣远洋舰队在和平与战时宣示并维护全球海域主权，获得相应的贸易与通航收益，并应对列强间的公海主权争端。

**加载顺序：**可单独启用，与 **[铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**、**[海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** 及 Gora UI+ 等界面 Mod 在任意加载顺序下兼容。

---

## 开源与反馈

- **GitHub 仓库**：<https://github.com/NoFires/victoria3-mare-nostrum>
- 项目源码已开源，欢迎提交 Issue、平衡反馈或 Pull Request。

---

## 兼容性说明

- 使用独立命名空间（`mnms_*`），仅在海区面板（`gui/sea_region_panel.gui`）挂载主权状态界面，并在 AI 策略中增量补充舰队编成偏好。
- 不覆写原版海盗/私掠任务、`custom_tooltip.gui`、`ship_designer_popup.gui` 或 `right_click_menu.gui`，可兼容改图 Mod 与多数界面 Mod。
- 与 **[铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**、**[海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** 均无硬前置依赖，同时启用时自动开启联动效果。

---

## 当前版本内容（`v0.1.2`）

### 海域主权与主权海域名录
- 海军强国会优先争取首都近海和本土沿岸，同时保留舰队向海外投射力量。
- 覆盖全图所有可航水域（自动适配改图 Mod），根据邻接港口与海上贸易活跃度将海区动态划分为三档：**一级黄金主航道**、**次级贸易航道**与**边缘远洋海域**。
- 日志内置**「帝国主权与宣称海域名录」**，列出各海区星级、名称、争议对手与控制度百分比，支持悬停高亮、点击跳转视角及单独放弃海区。
- 海区面板区分为**「宣示公海主权」**（无主海域）与**「武装挑战主权」**（他国主权海域），操作前显示舰队门槛、恶名、关系与紧张度代价。

### 蓝水控制权重与离场衰减
- 制海权主要由**主力舰**与**作战巡洋舰**提供，综合计算装甲、船体耐久、武备造价、巡洋舰航速、旗舰加成、侦察屏卫及距港续航；运兵船、补给舰、近岸防御舰与潜艇不计入公海主权，驱逐舰和鱼雷艇权重较低。
- 舰队离场后按情况衰减：回港整修享有 2 个月宽限期，邻近己方海军基地或海岸要塞的海区衰减较慢，无依托远洋正常衰减，被优势敌舰进驻时则加速易主。

### 航道收益、海权承载力与武装临检
- **和平商业收益（无需 DLC）**：控制海域可获得贸易优势、港口与贸易中心吞吐、海军威望，以及按控制海区串联累加的月度**通航规费**；超出国家**海权承载力**上限后，外交影响力与舰队补给负担会逐步加重。
- **武装海上临检（可选，需《The Great Wave》DLC）**：独立的将领海军任务，不修改原版私掠任务。开启强硬巡航姿态后可在主权海域对非盟友商船实施临检并提升 `+20%` 通航规费，但会招致外交怨恨、护航舰队拦截及越界后的国际抗议事件。

### 无害通过、公海对峙与海事外交
- 外国军舰短暂过境享有 1 个月无害通过豁免；持续滞留会降低控制度与规费收益，并推高海域紧张度直至引发对峙事件。
- 新增**《互惠自由航行协定》**与**《海洋护航特许状》**两项双边条约，以及 **14 个**带专属配图的外交与风味事件（涵盖航道宣示、公海截停示警、潜艇破交危机等）。

### 模组联动
- **联动 [海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**：守约缔约国获得 `+1` 海权承载力，海权强国在国际海事会议中拥有最高 `+35` 附加票权；海军假日生效期间宣示新海区将承受双倍恶名；签署《潜艇议定书》可提供 `+6%` 制海权与 `+10%` 通航规费；被理事院孤立制裁的国家承受 `-30%` 制海投射、`-2` 海权承载力与 `-50%` 通航规费。
- **联动 [铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**：军备竞赛期间获得 `+10%` 蓝水投射，战时稳控一级主航道可维系舰队士气并解锁二/三级远洋海权加成，「无线电水文测绘」改装可提升航道索敌。

---

## 版本信息

- **当前版本**：`v0.1.2`（早期测试版）
- **支持语言**：简体中文、English
- **联机支持**：支持多人联机同步
- **游戏版本**：Victoria 3 **`1.15.*`**（已适配 `1.15.3`）
- **Steam 创意工坊**：<https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281>
- **GitHub 仓库**：<https://github.com/NoFires/victoria3-mare-nostrum>
