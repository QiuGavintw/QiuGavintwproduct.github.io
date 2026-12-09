---
okf_version: "0.2"
---

# Qiu Gavin 作品集知識庫

本知識庫以 [Open Knowledge Format (OKF) v0.2](https://github.com/GoogleCloudPlatform/open-knowledge-format) 整理作品集全部專案，含技術說明、功能亮點與連結。

## 專案

* [澎湖頭足探險](projects/cephalopod.md) - 澎湖真實頭足類互動教育遊戲（16 物種、海洋圖鑑、保育知識）
* [打字訓練中心](projects/typing-practice.md) - 國高中生英文打字訓練 Web App（課程、遊戲化、錯誤分析）
* [搜尋演算法視覺化](projects/search-visualizer.md) - 順序搜尋與二分搜尋動畫視覺化工具
* [排序演算法視覺化](projects/sorting-visualizer.md) - 氣泡、選擇、插入、合併、貪心五種排序動畫
* [挖金礦 Gold Miner](projects/gold-miner.md) - 經典鉤爪挖掘小遊戲（10 關卡、商店升級、音效粒子）
* [午餐小天使](projects/lunch-angel.md) - 高中生校園午餐 LINE 聊天機器人（Node.js 後端）
* [台灣麻將](projects/mahjong.md) - 四人台灣 16 張麻將單機遊戲（AI 玩家、完整規則、Canvas 牌桌）
* [二元樹視覺化](projects/binary-tree.md) - 互動式 BST 教學工具（插入、搜尋、刪除、四種走訪動畫）
* [合唱比賽計時計分系統](projects/choir-scoring.md) - 合唱比賽計時與評分工具（三評審加權、超時扣分、排名與匯出）

## 外部專案（獨立 Repo）

* [澎湖縣長候選人政見分析](projects/penghu-magistrate-candidates.md) - 2026 澎湖縣長選舉 6 位候選人政見蒐集、TF-IDF 相似度分析與 OKF 知識庫
  - 網頁版：[GitHub Pages](https://qiugavintw.github.io/penghu-magistrate-candidates/)
  - 資料集：[GitHub Repo](https://github.com/QiuGavintw/penghu-magistrate-candidates)
  - 來源：澎湖縣選舉委員會選舉公報、候選人官方 Facebook、主流媒體
  - 功能：米色主題互動網頁、TF-IDF bigram 相似度矩陣、OKF v0.2 知識庫、GitHub Actions 每日自動刷新

* [教室座位編排工具](projects/storing-seat.md) - 純前端教室座位抽號排座工具，支援 CSV/Excel 匯入、多格式匯出
   - 線上版：[GitHub Pages](https://qiugavintw.github.io/storing-seat/)
   - 資料集：[GitHub Repo](https://github.com/QiuGavintw/storing-seat)

* [果實外型與水流模擬器（FSFMS）](projects/fsfms.md) - 瀏覽器即時 3D 漂浮模擬，比較五種外型在流速/波浪下之移動與旋轉；含 Cd(Re,攻角) 校準查表與 V2 模型預測
   - 線上版：[GitHub Pages](https://qiugavintw.github.io/fsfms/)
   - 原始碼：[GitHub Repo](https://github.com/QiuGavintw/fsfms)
   - 執行：直接開線上版體驗；本機 `npm install` 後 `npm run dev`；驗證腳本 `npm run validate` / `npm run self-consistency`
   - 技術：TypeScript、Vite、Three.js、Vitest（30 項單元測試）

## 關於

Qiu Gavin（QiuGavintw）- 以純前端技術打造互動遊戲、演算法視覺化與教育工具，所有作品皆可直接在瀏覽器體驗。
