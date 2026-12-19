---
title: "SAP Business One Production Process Overview Demo（影片逐字稿歸納）"
source: "https://www.youtube.com/watch?v=KFQGQ0_IN2U"
type: "影片"
date: "2022-04-24"
collected: "2026-12-19"
category: "模組功能-生產"
---

# SAP Business One Production Process Overview Demo（10 分鐘內，影片逐字稿歸納）

> 來源：aclaros 教學影片「SAP Business One Tutorial for Beginners」 Production and Manufacturing 章節，2022-04-24。以下重點由字幕逐字稿歸納。

## 生產模組適用情境
- 製造成品（finished goods）的公司
- 以組合（bundles）銷售物品的公司
- 組裝（assembly）業務

## 物料清單（Bill of Materials, BOM）
在 BOM 中定義頂層物料（top level item，又稱 finished material / parent）及其組件（components，又稱 child items）。

### 四種 BOM 類型
1. **Sales BOM（銷售 BOM）**：僅用於銷售文件，代表一組打包出售的物品；組件數量可變動。銷售文件選取 parent 後所有 children 列為 sub-items；可更新 parent 或 children 數量，但不能刪除 children 或新增 sub-items。毛利（gross profit）僅以 child items 計算
2. **Assembly BOM（組裝 BOM）**：與 Sales BOM 相似，差異是 children 不出現在銷售文件中（只显示 parent）；加入文件時會更新 children 的庫存水位；毛利計算基準取 children base prices 的加總，顯示在 parent 列
3. **Template BOM（模板 BOM）**：無限制，parent 與 children 可為任何類型物料；可用於銷售與採購文件；選取 parent 後所有 children 出現，可刪除/新增/複製列並任意修改
4. **Production BOM（生產 BOM）**：用於生產訂單文件；parent 是成品（finished goods）、children 是組件

## 資源（Resources）
- 資源主資料代表生產中使用的資源：員工工時、機器產能或其他生產所需要素
- 關鍵資訊是**產能（capacity）**：顯示資源按日期的可用性（例如某天有多少可用工時）
- 建立生產訂單輸入 due date 後，SAP B1 知道該日的可用產能

## 生產訂單（Production Order）流程
生产订单文件記錄欲生產的物料、組件及其發料方式。步驟：
1. 選取生產訂單類型與 parent item
2. 輸入 parent item 數量
3. 輸入生產訂單到期日（production completion date）
4. （可選）將銷售訂單指派給生產訂單
5. 組件依 BOM 設定出現；可新增/刪除組件、修改基本數量、倉庫與發料方式（issue method）
6. 新增（Add）生產訂單

### 生產過程
- 生產開始後，開啟生產訂單並將狀態改為 **Released**
- 手動發料：右鍵 context menu → **Issue Components**（可按 routing stage、物料、資源、倉庫過濾）
- 生產結束時：**Report Completion**（右鍵 context menu）——將成品收入庫存並計算生產成本

## 相關官方教材（SAP Learning TB1000）
- SAP Business One Version 10.0 - Basic Production Process Training（https://www.youtube.com/watch?v=JAUYkHPhe-g，2022-03-14）：新增生產訂單、完成基本生產流程；組件以 Issue for Production 文件發料（Manual 或 Backflush）；Backflush 法在建立 Receipt from Production 時自動發料
- Production Order with Routing（https://www.youtube.com/watch?v=xsqqLsLUT0E，2022-03-14）：帶製程路線的生產訂單基於含 routing 的 BOM，由 stages 組成；各 stage 可含多個組件列與不同資源；可設定 stage 間依賴並更新 stage 日期；可依產能配置資源
- FUJIFILM MicroChannel Production Module Training（https://www.youtube.com/watch?v=Guop4bimln8，2020-05-31，57 分鐘完整版）：章節含系統初始化、資源主資料、產能規劃、BOM 類型、管理 BOM 組件、標準成本管理、建立生產訂單、發料與收料、拆卸與重工（disassembly and rework）、報表與 make-to-order