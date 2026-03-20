# 系統架構 — SONAR AI 輿情情報與智慧稿件平台

> Architecture Document for SONAR — AI-Powered News Intelligence & Content Generation Platform

---

## 架構總覽

SONAR 採用 **前後端分離** 的架構設計，iOS 原生 App 透過 RESTful API 與 Python 後端通訊，後端整合多個 AI 模型與外部資料源，完成從資料採集到智慧分析的完整流程。

```
┌────────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                  │
│                                                                        │
│   ┌────────────────────────────────────────────────┐                   │
│   │              iOS App (SwiftUI)                  │                   │
│   │                                                 │                   │
│   │  ┌─────────┐ ┌─────────┐ ┌─────────┐          │                   │
│   │  │ViewModel│ │ViewModel│ │ViewModel│  × 10+    │                   │
│   │  └────┬────┘ └────┬────┘ └────┬────┘          │                   │
│   │       └───────────┴───────────┘                │                   │
│   │                   │                             │                   │
│   │          ┌────────▼────────┐                   │                   │
│   │          │  APIService     │                   │                   │
│   │          │  (Centralized)  │                   │                   │
│   │          └────────┬────────┘                   │                   │
│   └───────────────────┼────────────────────────────┘                   │
│                       │ HTTPS + JWT                                    │
└───────────────────────┼────────────────────────────────────────────────┘
                        │
┌───────────────────────┼────────────────────────────────────────────────┐
│                  SERVICE LAYER                                          │
│                       │                                                 │
│   ┌───────────────────▼───────────────────────────────────────────┐    │
│   │                  FastAPI Application                           │    │
│   │                                                               │    │
│   │  ┌─────────────────────────────────────────────────────────┐  │    │
│   │  │              Route Handlers (40+ endpoints)              │  │    │
│   │  │                                                         │  │    │
│   │  │  /api/v1/news/*        新聞查詢、刷新、篩選              │  │    │
│   │  │  /api/v1/briefing/*    AI 晨報生成、歷史查詢             │  │    │
│   │  │  /api/v1/verdicts/*    判決搜尋、回溯、重分類            │  │    │
│   │  │  /api/v1/templates/*   PIO 新聞稿模板、生成              │  │    │
│   │  │  /api/v1/alerts/*      關鍵字推播規則管理                │  │    │
│   │  │  /api/v1/official/*    官方頻道發布                      │  │    │
│   │  │  /api/sot/*            SOT 腳本工作室全套 API            │  │    │
│   │  │  /api/v1/jurisdiction  轄區查詢                          │  │    │
│   │  └─────────────────────────────────────────────────────────┘  │    │
│   │                           │                                   │    │
│   │  ┌───────────┬───────────┼───────────┬───────────────────┐   │    │
│   │  │           │           │           │                   │   │    │
│   │  ▼           ▼           ▼           ▼                   ▼   │    │
│   │ NewsCore  Briefing    SOT Script  Verdict         Jurisdiction│    │
│   │ Engine    Generator   Generator   Service         Service    │    │
│   │ (5,505L) (in core)   (sot_api)   (verdict_       (lookup)   │    │
│   │                                   storage)                   │    │
│   └──────────────────────────┬────────────────────────────────────┘    │
│                              │                                         │
│   ┌──────────────────────────▼────────────────────────────────────┐    │
│   │                   AI Engine Layer                              │    │
│   │                                                               │    │
│   │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐       │    │
│   │  │  OpenAI      │  │  OpenAI      │  │  Google      │       │    │
│   │  │  GPT-4o      │  │  GPT-4o-mini │  │  Gemini 2.0  │       │    │
│   │  │              │  │              │  │  Flash       │       │    │
│   │  │ • SOT 腳本   │  │ • 晨報摘要   │  │ • 新聞稿     │       │    │
│   │  │ • 事實打包   │  │ • 判決分類   │  │   (替代方案) │       │    │
│   │  │ • 排程優化   │  │ • 新聞稿     │  │              │       │    │
│   │  └──────────────┘  └──────────────┘  └──────────────┘       │    │
│   └───────────────────────────────────────────────────────────────┘    │
│                              │                                         │
│   ┌──────────────────────────▼────────────────────────────────────┐    │
│   │               Background Job Queue                             │    │
│   │                                                               │    │
│   │  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐    │    │
│   │  │ News   │ │ Trans- │ │Verdict │ │  AI    │ │ Push   │    │    │
│   │  │Refresh │ │ lation │ │ Sync   │ │ Index  │ │ Send   │    │    │
│   │  │ Worker │ │ Worker │ │ Worker │ │ Worker │ │ Worker │    │    │
│   │  └────────┘ └────────┘ └────────┘ └────────┘ └────────┘    │    │
│   │                                                               │    │
│   │  特性: 心跳監控 · 過期回收 · 冪等執行 · 分散式鎖              │    │
│   └───────────────────────────────────────────────────────────────┘    │
│                                                                        │
└───────────────────────────────┬────────────────────────────────────────┘
                                │
┌───────────────────────────────┼────────────────────────────────────────┐
│                          DATA LAYER                                     │
│                               │                                        │
│   ┌───────────────────────────▼────────────────────────────────────┐   │
│   │                  PostgreSQL (Supabase)                          │   │
│   │                                                                │   │
│   │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │   │
│   │  │   News     │ │  Briefing  │ │  Verdict   │ │    SOT     │ │   │
│   │  │            │ │            │ │            │ │            │ │   │
│   │  │ snapshots  │ │ daily_     │ │ verdict_   │ │ projects   │ │   │
│   │  │ items      │ │ briefings  │ │ items      │ │ materials  │ │   │
│   │  │ clusters   │ │            │ │ categories │ │ segments   │ │   │
│   │  │ full_text  │ │            │ │ summaries  │ │ scripts    │ │   │
│   │  └────────────┘ └────────────┘ └────────────┘ └────────────┘ │   │
│   │                                                                │   │
│   │  ┌────────────┐ ┌────────────┐ ┌────────────┐                │   │
│   │  │   Alert    │ │  Official  │ │    Jobs    │                │   │
│   │  │            │ │  Channel   │ │            │                │   │
│   │  │ rules      │ │ agencies   │ │ job_queue  │                │   │
│   │  │ hits       │ │ posts      │ │ job_runs   │                │   │
│   │  │ devices    │ │ media      │ │            │                │   │
│   │  └────────────┘ └────────────┘ └────────────┘                │   │
│   └────────────────────────────────────────────────────────────────┘   │
│                                                                        │
│   ┌─────────────────── External Data Sources ─────────────────────┐   │
│   │                                                                │   │
│   │  ┌────────────┐ ┌────────────┐ ┌────────────┐ ┌────────────┐ │   │
│   │  │  60+ RSS   │ │  司法院    │ │  政府      │ │   APNs     │ │   │
│   │  │  新聞來源   │ │  判決 API  │ │  開放資料   │ │  推播服務   │ │   │
│   │  └────────────┘ └────────────┘ └────────────┘ └────────────┘ │   │
│   └────────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────────┘
```

---

## iOS App 架構

採用 **MVVM (Model-View-ViewModel)** 模式搭配 SwiftUI 宣告式 UI：

```
iOS App
├── Models/              資料模型定義
│   ├── NewsItem             新聞文章
│   ├── BriefingResult       晨報內容
│   ├── VerdictItem          法院判決
│   ├── SOTModels            腳本專案 / 素材 / 段落
│   ├── NewsCluster          事件群組
│   └── JurisdictionResult   轄區查詢結果
│
├── ViewModels/          業務邏輯層
│   ├── NewsListViewModel         新聞列表 + 篩選
│   ├── DailyBriefingViewModel    晨報載入 + 顯示
│   ├── VerdictSearchViewModel    判決搜尋 + 篩選
│   ├── SOTProjectListViewModel   SOT 專案管理
│   ├── SOTScriptStudioViewModel  SOT 腳本編輯
│   ├── QuickDraftViewModel       PIO 新聞稿生成
│   ├── AlertCenterViewModel      通知中心
│   └── OfficialChannelViewModel  官方頻道
│
├── Views/               SwiftUI 視圖元件
│   ├── News/                新聞瀏覽相關畫面
│   ├── Briefing/            晨報相關畫面
│   ├── SOT/                 SOT 工作室畫面
│   ├── Verdict/             判決搜尋畫面
│   └── Settings/            設定畫面
│
├── Services/            網路與系統服務
│   ├── APIService           統一 API 呼叫層
│   ├── PushNotificationManager  APNs 推播管理
│   └── AppConfig            環境設定
│
└── App Entry
    └── policenewsApp.swift  App 進入點 + 生命週期
```

---

## Backend 模組架構

```
backend/
├── api_server.py          主 API 伺服器 (FastAPI, 2,690 行)
│                          路由註冊、中介層、CORS、啟動事件
│
├── news_core.py           新聞核心引擎 (5,505 行)
│                          來源管理、RSS/HTML 解析、快照生成
│                          AI 分類、來源健康監控
│
├── news_aggregator.py     新聞聚合器
│                          多來源並行採集、去重合併
│
├── news_storage.py        資料儲存層 - SQLite (8,565 行)
├── news_storage_pg.py     資料儲存層 - PostgreSQL
│                          CRUD、查詢、快照管理、事件歸併
│
├── news_draft_service.py  智慧 PIO 新聞稿服務
│                          模板管理、AI 生成、Few-shot 學習
│
├── sot_api.py             SOT 腳本生成器 API
│                          專案管理、素材、排程、腳本生成
│
├── verdict_storage.py     判決儲存與分析
│                          司法院 API 同步、AI 分類、摘要生成
│
├── jurisdiction_service.py 轄區比對服務
│                          四層地址匹配演算法
│
├── official_press_templates.py 官方新聞稿模板
│
├── job_queue.py           背景任務佇列系統
│                          心跳、過期回收、任務排程
│
├── news_refresh_lock.py   分散式鎖機制
│                          防止並行刷新衝突
│
└── config/
    ├── sources.json       新聞來源設定 (60+ 來源)
    └── asian_sources.json 亞洲國際來源設定
```

---

## 排程任務時間表

系統透過 Cron Job 驅動每日自動化流程：

```
Time (TST)    Task                     Description
──────────────────────────────────────────────────────────────
01:00         Verdict Sync             同步司法院前日刑事判決
01:10         Verdict Backfill         歷史判決回溯補齊 (7天)
03:00         Verdict AI Summary       生成 50 字新聞式摘要
03:30         Verdict AI Classify      AI 分類 + 高價值標記
04:00         Verdict Brief Gen        高價值判決簡報生成
05:30         Daily Briefing           AI 晨報自動生成
06:30         News Aggregation         全來源新聞聚合採集
```

---

## 關鍵設計決策

### 為什麼選擇 FastAPI？
FastAPI 的 async 支援非常適合同時向 60+ 來源發送請求的場景，搭配 Uvicorn 在單機上即可處理高並發。型別提示也讓 API 文件自動生成。

### 為什麼 SQLite + PostgreSQL 雙後端？
開發時使用 SQLite 零設定快速迭代，生產環境無縫切換到 PostgreSQL (Supabase)，透過抽象層實現零程式碼修改切換。

### 為什麼選擇 SwiftUI 而非 React Native？
目標用戶為台灣警政單位，公發設備以 iPhone 為主。原生 SwiftUI 提供最佳的 APNs 推播整合與 iOS 系統級體驗。

### AI 多模型策略
不綁定單一 AI 供應商：OpenAI 用於需要高品質的任務（SOT 腳本），GPT-4o-mini 用於大量處理（分類、摘要），Gemini 作為備援與成本優化方案。

---

## 部署架構

```
Render.com
├── Web Service: security-news-api
│   ├── Python 3.12 + FastAPI
│   ├── 3-4 Uvicorn Workers
│   └── Environment Variables (secrets managed by Render)
│
├── Cron Jobs
│   ├── news-refresh-daily (06:30 TST)
│   ├── verdict-sync-daily (01:00 TST)
│   └── verdict-ai-index-daily (03:00 TST)
│
└── Background Worker
    └── Translation + Push notification processing
```

---

## 安全設計

- **Token-based Auth**：敏感 API 端點需要 refresh token 驗證
- **敏感欄位過濾**：日誌自動遮蔽 token、API key、password 等欄位
- **Feature Flag**：伺服器端功能開關（如影片上傳功能）
- **Rate Limiting**：每用戶冷卻時間防止濫用
- **環境變數管理**：所有機密資訊透過環境變數注入，不進版控

---

<p align="center">
  <sub>Architecture designed and implemented by a solo full-stack developer</sub>
</p>
