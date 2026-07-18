# AI Sticker Generator (CMP-Powered)

一個基於 **Compose Multiplatform (CMP)** 的高性能架構構建的跨平台 AI 貼圖生成應用。該項目旨在實現從網頁端、桌面端到移動端的無縫貼圖創作體驗，結合 Bun/Elysia 的極速後端與 PostgreSQL 的穩定數據存儲。

---

## 🚀 技術堆疊 (Tech Stack)

### 前端 (CMP)

* **Framework:** Compose Multiplatform (Kotlin)
* **Networking:** Ktor Client
* **Image Loading:** Coil (KMP Version)
* **Concurrency:** Kotlin Coroutines & Flow

---

## 🏗️ 專案架構

* `/composeApp`: 核心 CMP 前端代碼，包含 UI 元件、狀態管理與業務邏輯。
* `/shared`: KMP 共用模組，存放數據模型 (Data Models) 與共用網絡請求邏輯。

---

## ⚡ 核心功能

1. **AI 生成:** 通過 Prompt 快速生成高品質 Sticker 圖像。
2. **跨平台支援:** 同一套 Kotlin 代碼支援 Android、iOS、Desktop 與 Web (Wasm)。
3. **高性能管理:** 結合 PostgreSQL 實現高併發用戶行為與貼圖記錄追蹤。
4. **現代化開發:** 利用 ArkType 確保數據契約的嚴謹與類型安全。

---

## 🛠️ 開發指南

### 環境需求

* JDK 17+
* Kotlin Multiplatform Plugin
* Bun (最新版)
* PostgreSQL 數據庫環境

### 啟動專案

1. **後端:**
```bash
cd backend
bun install
bun run dev

```


2. **前端:**
使用 Android Studio 或 IntelliJ IDEA 打開專案，執行 `./gradlew run` (Desktop) 或對應的 Mobile Build Task。

---

## 📈 未來規劃

* [ ] 集成 **Model Context Protocol (MCP)** 以擴展 AI 工具鏈。
* [ ] 增加 Sticker 編輯器與素材合成功能。
* [ ] 實現基於 Web Desktop OS 的離線緩存優化。

---

*Created on 2026-07-18*
