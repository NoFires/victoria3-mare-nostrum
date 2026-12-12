[English](README.md) | [简体中文](README_CN.md)

# 我们的海：海洋主权 Mare Nostrum: Maritime Sovereignty `[早期测试版 v0.1.0]`

[![Steam Workshop](https://img.shields.io/badge/Steam%20Workshop-3854945281-1b2838?logo=steam)](https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281&l=schinese)
[![Victoria 3](https://img.shields.io/badge/Victoria%203-1.15.*-blue)](https://store.steampowered.com/app/529340)
[![Multiplayer](https://img.shields.io/badge/Multiplayer-Synchronized-brightgreen)](#版本信息)

> **⚠ 早期测试版说明（v0.1.0 Demo）：**首个公开发布版本。全图动态海洋主权、交互式帝国主权海域名录、基于舰船设计的蓝水制海算法、方案 A 双层海权经济、航行自由巡航（FONOP）对冲、全套维多利亚定制美术与三模组软兼容联动均已实装并实机验证；长线平衡与更多事件将持续打磨，欢迎反馈与协作！

**《我们的海：海洋主权》**是面向 **Victoria 3（`1.15.*`）** 的独立海洋主权与蓝水航道控制 Mod，全面提升和平期与战时远洋舰队的战略与经济分量，并与 **[铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** 及 **[海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** 在任意加载顺序下实现零硬依赖软兼容联动。

**加载顺序：**与 **[铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**、**[海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** 及 Gora UI+ 等界面 Mod 在任意加载顺序下完全兼容。

---

## 开源协作 —— 欢迎加入 GitHub！

本项目已在 GitHub 开源，**诚邀各位玩家与 Modder 参与共建**平衡调优、观察者压测、事件与界面打磨或兼容补丁：

- **GitHub 仓库**：<https://github.com/NoFires/victoria3-mare-nostrum>
- 欢迎随时提交 Issue、平衡讨论或 Pull Request！

---

## 兼容性说明

- 采用独立命名空间（`mnms_*`），仅在 `gui/sea_region_panel.gui` 做单点观察者安全挂载，并在 AI 策略中增量注入 `fleet_compositions`。
- **零覆写**原版海盗/私掠任务、`custom_tooltip.gui`、`ship_designer_popup.gui` 或 `right_click_menu.gui`。
- 与 **[铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)** 及 **[海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)** 任意加载顺序零硬依赖联动。

---

## 当前版本内容（`v0.1.0`）

### 全图动态海域主权与交互式海域名录
- 动态遍历全图 106 处可航水域（天然兼容改图 Mod），按活跃集月度结算，并依邻接港口与国际贸易活跃度动态划分 **3 档航道价值**（**一级黄金主航道** / **次级贸易航道** / **边缘远洋海域**）。
- 日志面板内置**「帝国主权与宣称海域名录」**：直观展示星级、精确海域名、争议对手国旗与彩色控制度%，支持悬停地图高亮、点击一键定位视角与单海区放弃。
- 海区面板操作严格拆分为**「宣示公海主权」**（无主公海）与**「武装挑战主权」**（他国主权航道），操作前透明展示蓝水战力门槛、恶名、关系与摩擦代价。

### 舰船设计加权蓝水控制与三层离场衰减
- 核心制海权重向**主力舰**与**作战巡洋舰**倾斜：装甲厚度、船体耐久、武备造价、巡洋舰航速、旗舰加成、舰队探测/屏卫与港口续航距离均计入蓝水制海分；运兵船、补给舰、近岸防御舰与潜艇不计入公海主权，驱逐舰/鱼雷艇重度折减，杜绝廉价小船刷海权。
- **三层离场衰减**：舰队返港整修享有 2 个月宽限期，毗邻己方海军后勤中心或海岸要塞的海区缓慢衰减，无依托远洋稳步衰减，遭优势敌舰进驻则加速易主。

### 双层海权经济（方案 A）与海权承载上限
- **和平商业层（无 DLC 硬锁、无海盗账目污染）**：掌控海区网可获贸易优势、商贸与港口吞吐、海军威望红利及多节点串联叠加的月度**主权航道通航规费**；超出**海权承载力**上限后承受超线性外交影响力与舰队物资压力。
- **可选高风险「武装海上临检」（需 `ep2_content`）**：不覆写原版海盗/私掠任务，独立提供需将领统率、配备专属透明图标的武装临检任务，附带 30 天越界宽限与国际谴责事件。

### 无害通过、航行自由巡航（FONOP）与维多利亚海事外交
- 外国军舰短暂过境享 1 个月无害通过豁免；非豁免外国战舰持续滞留将实时稀释控制度与规费收益，并随紧张度升级引发危机。
- 新增《互惠自由航行协定》与《海洋护航特许状》两项配备专属图标的双边条约，以及 **14 个 100% 专属维多利亚油画配图的外交与风味事件**（含战略航道主权确立、公海截停与鸣炮示警、主权航道潜艇破交危机等）。

### 三模组深度战略协同
- **联动 [海军条约拓展](https://steamcommunity.com/sharedfiles/filedetails/?id=3838936983)**：守约缔约国享有 `+1` 海权承载力与至高 `+35` 会议表决权；海军假日生效期间宣示新海区招致双倍恶名；《潜艇议定书》赋予 `+6%` 制海权与 `+10%` 通航规费；遭理事院孤立制裁的弃儿国承受 `-30%` 制海投射、`-2` 海权承载力与 `-50%` 通航规费重创。
- **联动 [铁与蒸汽：海军大修](https://steamcommunity.com/sharedfiles/filedetails/?id=3726415174)**：军备竞赛动员赋予 `+10%` 蓝水投射，战时稳控一级主航道维系舰队士气并解锁二/三级远洋海权霸主，「无线电水文测绘」改装助益航道索敌。

---

## 版本信息

- **当前版本**：`v0.1.0`（早期测试版 Demo）
- **支持语言**：简体中文、English（完整双语本地化）
- **联机支持**：完全支持多人联机同步
- **支持游戏版本**：Victoria 3 **`1.15.*`**（已适配 `1.15.3`）
- **Steam 创意工坊**：<https://steamcommunity.com/sharedfiles/filedetails/?id=3854945281>
- **GitHub 开源地址**：<https://github.com/NoFires/victoria3-mare-nostrum>
