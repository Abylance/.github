<div align="center">

<!-- Banner -->
<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:06b6d4,100:8b5cf6&height=200&section=header&text=Abylance&fontSize=72&fontColor=ffffff&fontAlignY=38&desc=Taiwan%20Stock%20Intelligence%20Platform&descAlignY=60&descSize=18&animation=fadeIn" alt="Abylance"/>

<!-- Badges -->
![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Self--hosted-brightgreen?style=flat-square&logo=githubactions&logoColor=white)
![License](https://img.shields.io/badge/使用範圍-私人非營利-orange?style=flat-square)
![Access](https://img.shields.io/badge/存取權限-Private%20Repo-red?style=flat-square&logo=githubactions)

<br/>

**每分鐘掃描台灣全市場近兩千支股票，即時產出動能訊號與風險評估**

[產品介紹](#-產品) · [技術架構](#-技術架構) · [運作流程](#-每日運作流程) · [快速啟動](#-快速啟動)

</div>

---

## 📦 產品

Abylance 由兩個緊密協作的系統組成，從盤中訊號到研究面板全面覆蓋台股交易研究流程。

<table>
<tr>
<td width="50%" valign="top">

### ⚡ Abylance Realtime
**盤中動能訊號引擎**

每分鐘對全台灣市場進行多維度掃描，整合量能爆發、價格位置、交易品質與每日精選地位，自動產出訊號並計算進場參數。

**核心能力**
- 🔍 全市場 1,960+ 支股票即時掃描
- 📊 訊號分類：`triggered` / `watch` / `recovery_triggered`
- 🎯 自動計算進場價、停損價、目標價、風報比
- 🏆 Tier 1–4 信號品質分級
- 📡 TWSE + TPEX 官方日線 + 永豐 Shioaji 盤中資料

</td>
<td width="50%" valign="top">

### 🔬 Abylance Invest
**台股智能研究觀察平台**

整合多日選股邏輯、籌碼資料與 AI 研究助理，提供觀察名單追蹤、正式入選績效、個股深度研究與市場概況可視化。

**核心能力**
- 📋 Top20 觀察名單即時管理與追蹤
- 📈 正式入選事件歷史與 T+N 績效追蹤
- 💹 個股 K 線、籌碼、選股條件一站式研究
- 🤖 內建 AI 助理（Claude / Gemini / Copilot / Ollama）
- 🖥️ 維運監控儀表板與 Pipeline 健康狀態

</td>
</tr>
</table>

---

## 🏗 技術架構

```mermaid
graph TD
    subgraph SRC["外部資料來源"]
        A1["🏛 TWSE / TPEX<br/>官方日線 OHLCV"]
        A2["📡 永豐 Shioaji API<br/>盤中即時報價"]
    end

    subgraph SVC["核心服務 Core Services"]
        B1["⚡ collector<br/>合約同步 · Tick · Snapshot<br/>分鐘 K 棒聚合"]
        B2["🔍 analyzer<br/>動能評分引擎<br/>訊號分類 · 複合信號"]
        B3["🗓 scheduler<br/>每日資料管線<br/>盤後結算 · 選股重建"]
    end

    subgraph DB["資料層"]
        C[("🗄 PostgreSQL<br/>Single Source of Truth")]
    end

    subgraph WEB["應用層"]
        D1["🚀 FastAPI<br/>RESTful API · AI Orchestrator"]
        D2["🖥 Next.js<br/>研究面板 · 可視化 · AI 助理"]
    end

    A1 -->|日線 OHLCV| B1
    A1 -->|日線 OHLCV| B3
    A2 -->|即時 Tick / Snapshot| B1

    B1 -->|寫入分鐘 K · 快照| C
    B2 -->|讀取分鐘 K| C
    B2 -->|寫入訊號 · 候選清單| C
    B3 -->|讀寫日線 · 籌碼 · 選股| C

    C -->|查詢| D1
    D1 <-->|API| D2

    style SRC fill:#0d1b2e,stroke:#334155,color:#94a3b8
    style SVC fill:#0d1b2e,stroke:#334155,color:#94a3b8
    style DB  fill:#0d1b2e,stroke:#334155,color:#94a3b8
    style WEB fill:#0d1b2e,stroke:#334155,color:#94a3b8
    style C   fill:#1e3a5f,stroke:#06b6d4,color:#e2e8f0
    style B1  fill:#1a2e1a,stroke:#10b981,color:#e2e8f0
    style B2  fill:#1a2e1a,stroke:#10b981,color:#e2e8f0
    style B3  fill:#1a2e1a,stroke:#10b981,color:#e2e8f0
    style A1  fill:#1e1b3a,stroke:#8b5cf6,color:#e2e8f0
    style A2  fill:#1e1b3a,stroke:#8b5cf6,color:#e2e8f0
    style D1  fill:#1e2a3a,stroke:#06b6d4,color:#e2e8f0
    style D2  fill:#1e2a3a,stroke:#06b6d4,color:#e2e8f0
```

### 模組邊界

| 層 | 職責 | 限制 |
|---|---|---|
| `app/collectors/` | 資料採集與寫入 | 不可呼叫 analyzer 邏輯 |
| `domain/` | 純計算，無 I/O | 不可 import infra 或 shioaji |
| `app/analyzers/` | 訊號分析編排 | 不可直接呼叫 Shioaji client |
| `infra/db/` | PostgreSQL 存取 | Repository pattern，不跨表呼叫 |

---

## 🕐 每日運作流程

```mermaid
gantt
    title Abylance 每日自動化流程
    dateFormat HH:mm
    axisFormat %H:%M

    section 盤前 (Scheduler)
    官方日線收集 TWSE/TPEX   :08:00, 30m
    籌碼 & 股票基本資料更新   :08:10, 20m
    技術特徵計算               :08:20, 10m
    精選名單產出               :08:25, 10m

    section 盤中 (Collector + Analyzer)
    Shioaji 連線 & 合約同步   :09:00, 5m
    即時 Tick / Snapshot 收集  :09:05, 265m
    每分鐘動能掃描與訊號產出   :09:10, 260m

    section 盤後 (Scheduler)
    官方收盤資料補齊           :17:00, 30m
    籌碼資料更新               :17:10, 20m
    訊號績效結算               :17:20, 10m
    選股名單重建               :17:25, 10m
    核心訂閱標的更新           :17:30, 5m
```

---

## 🛠 技術棧

<table>
<tr>
<th>類別</th>
<th>技術</th>
<th>用途</th>
</tr>
<tr>
<td><b>後端核心</b></td>
<td>Python 3.12 · uv · psycopg3</td>
<td>資料收集、訊號分析、排程管理</td>
</tr>
<tr>
<td><b>資料庫</b></td>
<td>PostgreSQL 16</td>
<td>唯一跨服務通訊媒介，時序資料分表</td>
</tr>
<tr>
<td><b>前端</b></td>
<td>Next.js 15 · TypeScript · App Router</td>
<td>研究面板、可視化、AI 助理介面</td>
</tr>
<tr>
<td><b>API</b></td>
<td>FastAPI · Pydantic</td>
<td>RESTful 資料 API、AI Orchestrator</td>
</tr>
<tr>
<td><b>部署</b></td>
<td>Docker Compose · Self-hosted Runner</td>
<td>容器化部署、CI/CD 自動化</td>
</tr>
<tr>
<td><b>資料來源</b></td>
<td>TWSE · TPEX · 永豐 Shioaji API</td>
<td>官方日線 OHLCV + 盤中即時報價</td>
</tr>
<tr>
<td><b>AI 整合</b></td>
<td>Claude · Gemini · GitHub Copilot · Ollama</td>
<td>研究助理多模型支援</td>
</tr>
<tr>
<td><b>品質保障</b></td>
<td>SonarQube · Trivy · TypeScript</td>
<td>程式碼品質、容器漏洞掃描、型別安全</td>
</tr>
</table>

---

## 🚀 快速啟動

**前置需求**：Docker、永豐 API 金鑰、PostgreSQL DSN

```bash
# 1. 複製環境設定
cp .env.example .env
# 填入 SJ_API_KEY / SJ_SEC_KEY / DATABASE_URL

# 2. 啟動所有服務
docker compose up -d --build

# 3. 初始化股票合約資料（首次執行）
uv run sync_stocks_pg

# 4. 查看服務狀態
docker compose logs -f collector   # 資料收集
docker compose logs -f analyzer    # 訊號分析
docker compose logs -f scheduler   # 每日排程
```

研究面板啟動後位於 `http://localhost:8888/market`

---

## 📊 系統規模

<div align="center">

| 指標 | 數值 |
|:---:|:---:|
| 即時掃描股票數 | **1,960+** |
| 訊號更新週期 | **每 60 秒** |
| 獨立運行服務 | **5 個容器** |
| 資料來源 | **3 個官方 / 即時 API** |
| 每日自動化作業 | **全程無人值守** |

</div>

---

## ⚖️ 使用聲明

> **本專案為個人私有專案，僅供作者本人研究與學習使用。**

- 🔒 **非公開**：本 Repository 為 Private，程式碼、資料與訊號輸出均不對外公開或分享
- 💰 **非營利**：本系統不收取任何費用，不提供任何形式的付費訂閱或商業服務
- 🚫 **非投顧**：本系統產出之訊號僅為作者個人輔助參考，不構成投資建議，亦不對任何第三方提供投資顧問服務
- 📋 **資料來源合規**：行情資料來源於作者本人開戶之合法券商 API（永豐金證券 Shioaji）及 TWSE/TPEX 公開資訊，僅供個人非商業用途使用
- ⚠️ **投資風險**：股票投資有風險，本系統之任何輸出不代表獲利保證，作者不負任何投資損失責任

本專案之開發與使用符合中華民國《證券投資信託及顧問法》對個人非商業用途之規範。若日後有對外服務或商業化之需求，將依法取得相應資格後方進行。

---

<div align="center">

**Abylance** · Built with precision · Powered by data

*台灣股票智能分析平台 · 私人非營利專案*

</div>
