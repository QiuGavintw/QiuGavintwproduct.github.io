---
type: Project
title: 果實外型與水流模擬器
description: 瀏覽器即時 3D 漂浮模擬，比較五種果實外型在流速與波浪下之移動與旋轉；含 Cd(Re,攻角) 校準查表與 V2 模型預測。
tags: [模擬, 物理, 工具, Three.js]
status: stable
resource: https://github.com/QiuGavintw/fsfms
demo: https://github.com/QiuGavintw/fsfms
github: https://github.com/QiuGavintw/fsfms
generated: { by: human:qiugavin, at: 2026-12-09T00:00:00Z }
---

# 概述

「果實外型與水流運動物理模擬器（FSFMS）」以瀏覽器即時 3D 模擬五種果實外型（球形、橢球、紡錘、四稜橄欖、自訂輪廓）在水流與波浪下的漂浮、移動與旋轉行為。模型為「半經驗 + 局部表面積分」（浮力、阻力、附加質量、旋轉），固定步長 1/240 s 整合，可即時操作與觀察。

# 技術

| 項目 | 內容 |
|------|------|
| 技術棧 | TypeScript、Vite、Three.js、Vitest |
| 特色 | 幾何/物理/渲染/圖表/匯出分層；Cd(Re,攻角) 校準查表可插拔 |
| 建立日期 | 2026-12-09 |
| 狀態 | 完成（MVP + Phase 2a 校準框架） |

# 功能亮點

* 五種外型參數化幾何與體積/質心/慣量數值積分（反射對稱取樣消除虛假自旋）
* 暫態浮力、阻力、附加質量與旋轉動力學；波浪側向推離使路徑可左右偏離
* 週期性海域（固定視角不出界）、定時自動停止、平均速度／平均 vx 指標
* Cd(Re,攻角) 校準查表：球形標準曲線有依據；非球形以估算/對照法填實（未以真實 CFD 驗證、±40%）
* V2 模型預測 + V×U 掃掠矩陣 + 自我一致性檢查（收斂 ≤0.2%、a0 對照解析、avgVx/U 0.85–0.90）
* 速度–時間圖表、CSV 匯出（含中繼資料）、30 項單元測試

# 執行方式

1. 克隆 `QiuGavintw/fsfms`，執行 `npm install`
2. `npm run dev` 開啟瀏覽器（預設 http://127.0.0.1:5173/）
3. 選外型、調流速/波浪/密度/Cd，按「開始」觀察；「重置」重算
4. 驗證腳本：`npm run validate`、`npm run self-consistency`、`npm run emit:cd`
