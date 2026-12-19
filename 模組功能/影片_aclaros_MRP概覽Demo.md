---
title: "SAP Business One - MRP Overview Demo in 10 Minutes（aclaros 影片逐字稿歸納）"
source: "https://www.youtube.com/watch?v=y_FB9h2b4AM"
type: "影片"
date: "2022-08-03"
collected: "2026-12-19"
category: "模組功能-MRP"
---

# SAP Business One - MRP Overview Demo in 10 Minutes（影片逐字稿歸納）

> 來源：aclaros（SAP B1 合作夥伴）官方教學影片，2022-08-03。以下重點由字幕逐字稿歸納。

## MRP 是什麼
物料需求規劃（MRP）是一組規劃技術，考慮：
- 现有库存水位
- 過去、現在與未来的庫存需求與供給

以計算庫存需要在什麼時候採購或生產。考量因素包括：
- **最小訂量（Minimum Order Quantities）**
- **訂量間隔（Order Intervals）**
- **前置時間（Lead Times）**與容忍天數（tolerance days）

MRP 執行（run）的輸出：
- 一組「重新訂貨或生產物料」的建議（recommendations）
- 對即將逾期物料（past due）的警示（alerts）

根據 MRP 結果可以加速物料到達、透過排程變更吸收生產 delays。

## MRP 前導：物料主資料（Item Master Data）必要条件
1. **MRP 相關 flag**：物料必須標記為 MRP-relevant。持續採購/備貨的物料通常要標記；特殊訂單、稀少物料可能不標記（可能需要預付款或其他管控）
2. **採購方法（Procurement Method）**：決定 MRP 建議是採購訂單（外購品）還是生產訂單（自製品）
3. **偏好供應商（Preferred Vendor）**：外購品預設向偏好供應商採購（建立 PO 時可更改）
4. **Order Interval**：因供應商協議或生產限制需固定間隔採購時設定
5. **Order Multiple**：因包裝需求需按特定倍數採購/生產時設定（避免拆箱）
6. **Lead Time 與 Tolerance Days**：納入供應商運送時間或所需生產天數——對判斷能否滿足客戶需求日關鍵
7. **最小/最大庫存水位**：可在物料層級或倉庫層級設定

## MRP 精靈（Wizard）六步驟
1. **場景（Scenario）**：定義新場景或選取既有場景。可為不同目的建不同場景（如：採購原料與包裝 vs 生產成品）
2. **場景細節與時間範圍**：規劃期間、檢視週期；可決定公司日曆（holiday calendars）是否影響生產/採購訂單的釋放日或到期日。自製品預設考慮**累計前置時間（cumulative lead times）**；也可忽略（所有釋放日 ASAP，不考慮組件何時到達）
3. **選取物料**：依物料群組（item group）、屬性、使用者自訂欄位或偏好供應商選取要建議的物料
4. **庫存資料來源**：決定以合併公司視圖或特定倉庫檢視庫存/需求/供給；可排除特定倉庫（如退貨倉的庫存不可銷售）
5. **文件資料來源**：定義要納入的需求與供給來源——所有產生需求/供給的文件、銷售預測、庫存水位控制都可選
   - **智能預測（Intelligent Forecast）**：可手動輸入銷售預測，也可用智能预测功能產生——基於歷史銷售模式，分析季節性或指數增長來預測未來銷售；可操縱歷史銷售、檢視「若過去跑預測 SAP 會建議什麼」，以建立對預測演算法的信心或依需求調整
6. **MRP 結果**：產出建議。執行前可選擇讓 SAP 建議「採購訂單」或「採購申請」（若公司有獨立的請購流程，可統一 consolidating）

## 學習建議
- 使用 SAP B1 示範資料庫（demo database）實際操作案例
- 搭配 SAP Help Portal 的《How to Configure and Use MRP in SAP Business One》PDF 指南