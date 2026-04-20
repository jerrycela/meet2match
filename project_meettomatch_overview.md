---
name: MeetToMatch 專案概覽
description: Meet2Match 專案的核心目標、參考平台分析、技術架構決策與實作路徑
type: project
originSessionId: c23b211e-3f34-4772-92dd-77e7250c9c1c
---
## 專案目標

為 G-EIGHT 遊戲展（geight.io）建立線上商務媒合系統，讓參展廠商可以在展前/展中透過系統約會議進行商務洽談。

**Why:** G8 展主辦單位需要一個專屬的媒合平台，讓來參展的廠商與展覽廠商能有效率地安排 B2B 會議。
**How to apply:** 以 G-EIGHT 品牌視覺為基礎設計前端（design-tokens.yaml），功能聚焦在展會 B2B 媒合排程。

## G-EIGHT 展會資訊

- 全名：G-EIGHT 遊戲展（台灣最具代表性的獨立遊戲展）
- 2025 年第四屆，12/12-14，花博爭豔館
- 規模：每年 180+ 原創作品參展
- 含 B2C（一般觀眾）與 B2B（產業商務洽談）
- 參展者來自台灣、日本、韓國
- 設計風格：暖色調陶土色 + 粗黑邊框 + 像素風，design tokens 存於 /design-tokens.yaml

## 參考平台：MeetToMatch

- 2009 年成立，2026 年被 1SP Agency 收購
- 服務 60+ 遊戲產業活動（GDC、Gamescom、PG Connects、BitSummit 等）
- 核心差異化：垂直產業深耕 + 白手套服務（人工 + 自動 nudging）
- 商業模式：主辦方授權（per event）+ 自營活動門票 + 分級存取（免費/付費）

### MeetToMatch 已知弱點（我們的機會）

1. 推薦/媒合演算法弱（手動搜尋為主，非 AI 驅動）
2. 無跨活動 CRM 或關係延續
3. 無主辦方分析儀表板
4. 行事曆同步僅單向
5. 無全年社群層（2026 路線圖項目）

## 技術架構決策

- **前端**: Next.js (App Router) + Tailwind CSS + Shadcn/UI
- **後端/資料庫**: Supabase (PostgreSQL) — 多對多關係、Row Level Security 處理排程衝突
- **邏輯流轉**: n8n — 非同步任務（通知、CRM 更新）
- **AI 輔助**: Claude API — 智慧推薦媒合

## 五大核心模組

1. **身份與目錄** — 多層級 Profile（個人/公司/產品）、需求標籤系統
2. **排程引擎**（最核心）— 時段管理、衝突檢查、地點分配
3. **溝通與通知** — 邀請流、自動提醒（Email/WhatsApp/Web Push）
4. **活動管理後台** — 白牌化、數據監控
5. **行事曆同步** — Google Calendar / Outlook 匯出

## 實作難度評估

- 容易：Profile CRUD、搜尋過濾、AI 推薦串接
- 挑戰：併發處理（同時預約衝突）、時區換算（跨國展會）

## 競爭對手

Grip（AI 大規模分析）、Brella（投資生態）、b2match（歐洲展會）、Swapcard（展覽買賣）、Whova（通用活動）、Eventdex（中小型）
