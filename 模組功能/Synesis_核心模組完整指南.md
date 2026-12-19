---
title: "SAP Business One 核心模組總覽（Synesis 完整指南）"
source: "https://www.synesisintl.com/blog/sap-business-one-features-modules-guide.html"
type: "網頁"
date: "2026-02-22"
collected: "2026-12-19"
category: "模組功能"
---

# SAP Business One 核心模組總覽（Synesis International 完整指南）

SAP B1 已獲全球超過 83,000 家企業採用。它將財務、CRM、庫存、銷售與營運整合進單一系統，消除資料孤島（data silos）——每筆交易都流動於統一資料庫，讓主管單位即時掌握全貌，並免除重複輸入。

## 模組一覽表

| 模組 | 關鍵功能 |
|------|----------|
| **Financials 財務** | 總帳、應收應付、多幣別、預算、固定資產、銀行與對帳 |
| **Sales and CRM 銷售與 CRM** | 報價、銷售訂單、出貨、發票、商業機會、活動與客戶定價 |
| **Purchasing 採購** | 採購申請、採購訂單、收貨、到岸成本（landed costs）、供應商管理 |
| **Inventory and warehouse 庫存與倉儲** | 多倉庫與貨位、批號與序號、循環盤點、物料成本計價 |
| **Production and MRP 生產與 MRP** | 物料清單（BOM）、生產訂單、物料需求規劃、組件發料 |
| **Service 服務** | 服務合約、設備卡、服務呼叫、保固追蹤 |
| **Reporting and analytics 報表與分析** | Crystal Reports、儀表板、SAP HANA 即時分析 |
| **Web client and mobile** | 瀏覽器存取、行動App、開放 API（Service Layer）整合 |

## 財務管理（Financial Management）
- 完整總帳：分錄、科目管理、預算追蹤
- 應收應付與採購/銷售模組緊密整合——每張發票、付款、銷貨退回都即時更新財務狀態
- **多幣別**：支援國際交易，自動匯率更新
- **銀行模組**：對帳、付款處理、現金流預測
- **固定資產**：折舊、估值、處置的全生命週期追蹤
- 原生支援 28 種語言、50+ 國家在地化

## 銷售與配銷（Sales and Distribution）
- 完整 order-to-cash 週期：報價 → 訂單 → 出貨 → 發票
- 報價管理：定價規則、折扣結構、出貨條件
- 報價轉訂單時自動檢查庫存可用性、依庫存與生產排程計算交期、產出倉庫揀貨文件
- **定價管理強項**：數量折扣層級、客戶专属價目表、 promotes 折扣、長期合約的一攬子協議（blanket agreements）

## 採購與供應鏈（Purchasing and Procurement）
- 完整 procure-to-pay 週期
- 採購申請可由 MRP 自動產生或手動建立
- 支援多重審批工作流、供應商評分校驗、含部分收貨與退貨的採購訂單管理
- 供應商管理：追蹤供應商表現、比價、依品類維護偏好供應商清單
- 收貨流程直接整合庫存與會計——每次收貨同時更新庫存水位、估值與應付帳款

## 庫存與倉儲管理（Inventory and Warehouse）
- 支援多倉庫、貨位（bin locations）、序號與批號追蹤
- 計價方法：移動平均、FIFO、批号专属、標準成本
- 倉庫間移轉具完整稽核軌跡
- **循環盤點（cycle count）**：依區域/品類/ABC 分類定期盤點，不需停產即可維持準確度

| 庫存功能 | 作用 | 製造業效益 |
|----------|------|-----------|
| 序號與批號追蹤 | 從收貨到出貨追蹤單項或生產批次 | 召回、合規、品質稽核的完整追溯 |
| 多倉庫 | 以貨位層級管理不限數量的倉庫 | 優化儲存、縮短揀貨時間 |
| 庫存估值 | 移動平均/FIFO/批号/標準成本 | 精確的銷貨成本與邊際分析 |
| 循環盤點 | 依區域/品類/ABC 定期盤點 | 不停產維持準確度 |
| 揀貨與包裝 | 由銷售訂單產生揀貨單與裝箱單 | 簡化履約、減少出貨錯誤 |

## 生產規劃與 MRP（Production Planning and MRP）
- 多層 BOM：定義每個成品所需的原料、半成品與人工
- 生產訂單可手動建立，或由 MRP 執行自動產生（分析需求預測、目前庫存水位、前置時間、安全庫存）
- **MRP 精靈**：規劃人員逐步產生採購與生產建議；考慮未結銷售訂單、現有採購單、進行中生產訂單、最小訂量
- **產能規劃（resource capacity planning）**：避免過度承諾設備或人力
- **製程路線（routing）**：描繪車間作業順序

## CRM
- 內建 CRM，提供 360 度客戶互動視圖
- **_lead management_**：從首次接觸、資格確認到商業機會
- **機會管道（opportunity pipeline）**：依階段、機率、成交日可視化預測預期營收
- **活動管理**：記錄電話、會議、Email、任務
- 服務合約與保固：到期追蹤、自動續約提醒

## 報表與進階分析
- 內建儀表板：拖放式 KPI、趨勢分析、從彙總數字 drill-down 到明細交易
- 視覺化查詢 builder（不需寫程式）
- 整合 SAP Crystal Reports（像素級精准報表）與 Microsoft Power BI
- Web Client 的 linked views 內容分析

## 服務管理（Service Management）
- 服務呼叫：優先級、指派技師、追蹤至解決
- 知識庫：儲存常見問題解決方案
- 服務合約：定義回應時間承諾與涵蓋設備，SLA 有風險時自動升級

## 客製化與延展
- 使用者自訂欄位與資料表（UDF/UDT）：不需修改核心系統即可新增資料
- 自訂警示與審批工作流自動化商業規則