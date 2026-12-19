---
title: "SAP B1 10.0 CONFIGURATION 搜尋整理（討論用）"
source: "SAP Help Portal（Setup / Express Configuration / Defining Authorizations）；SAP Learning（Configuration Wizard / Users and User Groups / General Authorizations）；SAP B1 Administrator's Guide (10.0)；How to Define Authorizations in SAP B1 10.0 (PDF)；Innormax / Seidor 部落格"
type: "網頁/PDF（搜尋摘要）"
date: "2026-12-19"
collected: "2026-12-19"
category: "CONFIGURATION"
---

# SAP Business One 10.0 CONFIGURATION — 搜尋整理（討論用）

> 目的：討論「CONFIGURATION」區怎麼整理。下為搜尋到的來源與重點（摘要），尚未組成頁面。

## 1. 系統/公司建立（Setup / Express Configuration）

- **Setup 區（Administration 模組的一部分）**：用於定義整個 B1 使用的設定與預設值（fields/defaults）；部分可事後修改，但大多數須在**系統初始化（system initialization）**時輸入。
- **Express Configuration Wizard**：登入 → Change Company → Choose/Create Company → New → **New Using Wizard** → 指定 Site User ID/密碼 → Express Configuration Wizard → Welcome... 用於準備公司使用（會設定會計、庫存、業務夥伴、銷售、採購等）。
- **Learning – Configuring a New Company with the Configuration Wizard**：用 Configuration Wizard 建立新公司並設定關鍵設定，需確認「key and irreversible settings」。
- **Learning – Running the Implementation Project and Company Setup Scenario（TB1200 內）**：用 Express Configuration Wizard 建立公司、跟進/更新 project plan、初始設定、記錄專案工時。
- **Administrator's Guide (10.0)**：Setup Wizard 用於乾淨環境安裝與升級；Service Layer / Web Client / EDS 可用 Setup Wizard 或 Components Wizard 安裝。
- **Installing 10.0 FP 2208+（HA）**：所有伺服器日期時間需同步，否則驗證會錯誤。

## 2. 初始設定/預設值（Initial Settings / Setup）

- **How to Configure the Initial Settings in SAP Business One (8.82 PDF)**：US 區域初始化所需的設定與定義（可參考程序，線上 help 有詳述）。
- **Setup 區**：定義欄位/預設值（跨模組使用），多為初始化時設定。

## 3. 使用者/使用者群組/密碼

- **Managing Users and User Groups（SAP Learning）**：管理使用者帳戶/設定（super users、user groups、password policies）。
- **Defining General Authorizations（SAP Learning）**：可先設定一位使用者授權，複製給其他銷售使用者（含經理），再微調經理額外授權。

## 4. 授權（Authorizations）

- **Defining Authorizations（Help Portal）**：依使用者角色/職責授權；選項含 **Full Authorization**（可顯示/修改該功能資料）與 **Read Only**（僅檢視）等。
- **How to Define Authorizations in SAP B1 10.0 (PDF)**：設定 UDVs（使用者定義欄位）需先對相關視窗/文件/Business Object 有授權。
- **Innormax / Seidor 部落格（2025-10）**：使用者角色/權限結構與設定實務（角色、權限、安全性）。

## 5. 工作流/審批（Workflow & Approval）

- 既有資料（Synesis / Help Portal / Demo 影片）提到：workflow and approval processes 為跨模組通用能力；可定義審級/條件/通知（參見 modules.html m-0）。

## 6. 延展/組件/API（Extensibility / Components）

- **Administrator's Guide**：Service Layer、Web Client、Electronic Document Service 的安裝（Setup Wizard / Components Wizard）。
- **Help Portal（Develop）**：Web Client 延展、Service Layer API、UI API、DI API、DB table reference、MCP Server 範例。
- 既有資料（Web Client 導覽 / Synesis）提到：ISV add-on、夥伴客製化、UDF/UDT。

## 7. 版本/升級/維運（Upgrade / Maintenance）

- Administrator's Guide：升級套件的 setup wizard（乾淨環境/既有環境升級）。
- FP/HA 安裝要求（時間同步等）。

## 待討論：CONFIGURATION 區的結構選項

- **選項 A（建議）**：獨立頁 `configuration.html`（CONFIGURATION）+ 7~8 個後端分頁（模式同 gl-core：總覽連結頁 + 每項分頁含 參數/設定、功能、操作介面、步驟、注意、來源）。
  - 候選分頁：① 安裝/Setup Wizard ② Express Configuration/公司建立 ③ 初始設定/預設值 ④ 使用者/群組/密碼 ⑤ 授權 ⑥ 工作流/審批 ⑦ 延展/組件/API ⑧（可選）升級/維運
- **選項 B**：把 CONFIGURATION 當 modules.html 的第 9 個模組卡（m-9），不獨立分頁。
- **選項 C**：先只做 CONFIGURATION 總頁（連結/概念/來源），後端分頁再視討論結果。

## 已知重疊

- modules.html 的 m-0「平台與管理」已涵蓋：多公司、匯率、初始設定、工作流/審批、授權、UDF/UDT、延展/API、DB 表參考。CONFIGURATION 頁可作為更深入的「操作/參數」頁，m-0 可連回它。
