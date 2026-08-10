# Kenny AI OS v1

Kenny AI OS 是一套給軟體工程師使用的個人 AI 工作流系統。

目標不是讓 AI 取代你，而是把日常工作固定成可重複、可累積、可搜尋的流程：

收到工作 → 選擇 Workflow → AI 協助 → 人工確認 → 產出結果 → 保存知識 → 下次重用

## v1 核心 Workflow

- `/debug`：分析 Error / Log / Config
- `/build`：把需求轉成實作方案
- `/review`：Review Code / Diff
- `/git`：整理 Commit / PR
- `/reply`：撰寫工作回覆
- `/doc`：將已解決問題整理成知識

## 建議使用方式

### 1. Debug

把以下 Prompt 與錯誤資訊一起提供給 AI：

`prompts/debug.md`

問題解決後，再使用：

`prompts/doc.md`

把處理結果存進 `knowledge/`。

### 2. 開發

需求：
`/build`

完成程式碼：
`/review`

準備提交：
`/git`

### 3. Knowledge Base

只保存「未來值得再次使用」的資訊，例如：

- 問題原因
- 驗證方式
- 修正方式
- SOP
- 常用指令
- 系統限制
- 特殊設定

不要把所有聊天記錄原封不動存進 Knowledge Base。

## 目錄

```text
kenny-ai-os-v1/
├── README.md
├── prompts/
├── knowledge/
├── projects/
├── templates/
└── inbox/
```

## 核心原則

1. AI 先分析，再執行。
2. Production、DB、Firewall、刪除資料、Restart Service 等高風險操作必須人工確認。
3. 每次問題處理完，判斷是否值得保存成 Knowledge。
4. Knowledge 文件要簡短、可搜尋、可再次執行。
5. 優先記錄「為什麼」與「如何驗證」，不要只保存最終指令。

## 下一階段

v2：
- Git Repository
- GitHub Issue / PR Workflow
- Project Context
- AI Coding Agent

v3：
- n8n / GitHub Actions
- Server Log Automation
- RAG / Vector Search
