---
title: "How to Configure and Use MRP in SAP Business One（SAP 官方 How-to Guide）"
source: "https://help.sap.com/doc/df83341c66ca42f492d7c5f611b042a8/10.0/en-US/How_to_Configure_and_Use_MRP_in_SAP_Business_One.pdf"
type: "網頁/PDF（官方指南）"
date: "10.0 版本指南（持續更新）"
collected: "2026-12-19"
category: "模組功能-MRP"
---

# How to Configure and Use MRP in SAP Business One（SAP 官方指南）

SAP 官方 10.0 版 How-to Guide，PDF 格式，涵蓋 MRP 的設定與使用。

## 指南重點（依搜尋收錄摘要與官方 Application Help 目錄）

### MRP 的計算基礎
SAP B1 計算「要繼續銷售成品且不延遲」所需的數量，考慮的資源包括：
- 初始庫存（on-hand quantity）
- 未結文件（銷售訂單、採購訂單、生產訂單）
- 銷售預測
- 前置時間、最小訂量、訂量倍數、庫存水位（最小/最大）

### Application Help 中的 MRP 章節結構（10.0）
- **Managing Forecasts**：Forecasts Window、Generate Forecasts、Setup Window、Generating an Intelligent Forecast
- **Running MRP**：Prerequisites, Processes, and Wizard
  - MRP Wizard 六步驟：Scenario Selection → Scenario Details → Item Selection → Inventory Data Source → Documents Data Source → MRP Results
- **Examples of Working with MRP**：
  - Cumulative Lead Time Calculations（累計前置時間計算）
  - Holidays, Lead Time, and Order Interval in MRP Calculations
  - BOMs and Future Data in MRP Planning
  - Order Recommendations（訂單建議）
  - Inventory Transfer Request（庫存移轉請求）
- **Warehouse Selection and Recommendation Algorithm**（倉庫選擇與建議演算法）
- **Generating Documents from Saved Recommendations**（從儲存的建議產生文件）

### 操作入口
- SAP 主選單 → Modules → Materials → MRP（或 Resources → MRP）
- 搭配《SAP Business One 10.0 Application Help》的 MRP 相關頁面使用

## 搭配資源
- 官方影片：SAP Business One - MRP Overview Demo in 10 Minutes（https://www.youtube.com/watch?v=y_FB9h2b4AM）
- SAP Learning TB1000 課程章節：Running the Production and MRP Processes（https://learning.sap.com/courses/managing-logistics-in-sap-business-one/running-the-production-and-mrp-processes）
- 示範資料庫（Localized Demo Databases，於 SAP Help Portal 下載）可實際演練