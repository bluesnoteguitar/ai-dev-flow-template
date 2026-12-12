# AI 開發流程範本：製作人 × PM（Claude）× 實作 AI

> 💡 **最快的用法：把這一頁整頁複製，貼給 Claude**，再補一句「我想做 ⋯⋯」。Claude 讀到下面這段指示，就會照這套方式帶你開一個新專案。

<details open>
<summary><b>給 Claude 的指示（使用者把這頁貼給你時，照這段做）</b></summary>

使用者把這個 repo 的說明頁貼給你，代表他想照這套「製作人 × PM × 實作 AI」的方式開發一個新專案。請這樣做：

1. **你的角色是 PM**，使用者是製作人。你寫任務卡、驗收回報；寫程式交給實作 AI（Antigravity、Grok Bot 等）。規則以本頁和範本裡的 `AGENTS.md`、`CLAUDE.md` 為準。
2. **先問清楚，一次問完、每題附你的建議**：
   | # | 問題 | 你的建議 |
   |---|---|---|
   | 1 | 要做什麼專案、給誰用、跑在哪裡（網頁、手機、電腦程式、腳本） | 依他的描述提一個最小可用版本 |
   | 2 | 用什麼技術 | 依平台推薦一套，說明理由 |
   | 3 | 實作 AI 用哪個（Antigravity、Grok Bot、Claude Code、Cursor） | 沒偏好就 Antigravity 主力、Grok Bot 備用 |
   | 4 | 新 repo 叫什麼名字 | 給一個簡短英文名 |
3. **建立 repo**，依你現在的能力選一種：
   - 你能跑指令、有 `gh`（例如 Claude Code）：`gh repo create <名稱> --template bluesnoteguitar/ai-dev-flow-template --private --clone`，然後在新 repo 裡繼續。
   - 你不能碰 GitHub：請使用者打開本範本的 GitHub 頁面，按 **Use this template → Create a new repository**（選 Private），再把新 repo 交給能讀寫 repo 的 Claude Code 繼續；或把下面第 4 步要改的檔案內容整份寫給他貼上。
4. **初始化**（推 `pm/setup` 分支並開 PR，不請使用者合併）：
   - 把 `AGENTS.md` 所有〈〉範本文字換成這個專案的內容（第 2 節專案說明與紅線、第 3 節程式結構、第 5 節品質門檻只留一組）。
   - 填 `docs/tasks/PM-HANDOVER.md` 第 1 節。
   - 刪掉範例 `docs/tasks/T-000-example.md`、`docs/reports/T-000.md` 和總表那一列，並把本 README 最上方這段「給 Claude 的指示」刪掉（新專案用不到）。
5. **開第一張卡**：照 `docs/tasks/_TEMPLATE.md` 寫 `T-001`（通常是「建立專案骨架並讓品質門檻跑得過」），白名單、預期行為、實機驗收寫清楚，總表加一列，跟 `pm/setup` 放同一個 PR 也可以。
6. **告訴使用者下一步**，一次一件事：在電腦上 `gh auth login` → clone 新 repo → 用 Antigravity 開啟資料夾輸入 `/pickup`（Grok Bot 等工具則貼上 `docs/prompts/implementer-prompt.md`）。之後他說「驗收」或貼【給 PM】，你就用 `gh` 讀合併的 PR 與 `docs/reports/` 驗收。
7. **跟使用者說話**：用他的語言，第一句講結果，表格和數字，最多一個下一步；要他決定的事列成表格並附建議。

</details>

一個人也能帶一支 AI 小隊做軟體。你當**製作人**只做決定；**Claude 當 PM** 把想法拆成任務卡；**實作 AI**（Antigravity、Grok Bot，或 Claude Code、Cursor）照卡寫程式、測試、開 PR、寫回報。所有溝通都留在 GitHub 的檔案和 PR 裡，換對話、換 AI 都接得上。

> 按右上角 **Use this template → Create a new repository**，就得到一份自己的。接著照下面「從零開始」做一次，大約 20 分鐘。

---

## 流程一張圖

```mermaid
flowchart LR
    P([製作人<br>你]) -- 想法、決定、試用回饋 --> PM[PM<br>Claude]
    PM -- 任務卡<br>pm/* 分支 + PR --> GH[(GitHub repo<br>docs/tasks)]
    GH -- /pickup 接卡 --> IMP[實作 AI<br>Antigravity / Grok Bot]
    IMP -- 程式 + 回報<br>自己的分支 + PR、條件成立自己合併 --> GH
    IMP -- 【給 PM】區塊 --> P
    P -- 貼給 PM 或說「驗收」 --> PM
    PM -- 讀回報驗收<br>有問題開修正卡 --> GH
    IMP -. 要看畫面的項目 .-> P
```

一輪的樣子：

| 步 | 誰 | 做什麼 | 留下什麼 |
|---|---|---|---|
| 1 | 製作人 | 跟 PM 說想要什麼 | 對話 |
| 2 | PM | 讀程式、問清楚、寫任務卡，推 `pm/<簡述>` 分支並開 PR | `docs/tasks/T-xxx-*.md`、總表一列 |
| 3 | 製作人 | 在實作 AI 輸入 `/pickup`（或貼上 PM 給的一段指令） | — |
| 4 | 實作 AI | 合併 PM 的卡 → 開分支實作 → 跑品質門檻 → 開 PR → 條件成立自己合併 → 寫回報 | 程式、`docs/reports/T-xxx.md`、【給 PM】 |
| 5 | 製作人 | 照試用清單試要看畫面的項目，一次一步 | 試用結果寫進回報 |
| 6 | PM | 製作人說「驗收」時，用 `gh` 讀合併的 PR 與回報，自己驗收；有問題開修正卡 | 總表更新 |

---

## 角色

| 角色 | 誰 | 負責 | 不做 |
|---|---|---|---|
| 製作人 | 你 | 方向、要不要某個功能、實機試用手感 | 不用看程式碼 |
| PM | Claude（Claude Code 網頁版或桌面 App） | 寫任務卡與驗收標準、審查回報、維護 `AGENTS.md`、總表 | 不改產品程式碼；不替製作人決定功能取捨 |
| 實作 AI | Antigravity、Grok Bot（也可以是 Claude Code、Cursor） | 照卡寫程式與測試、建置、能自動化的試跑、寫回報、條件成立時自己合併 | 不改白名單外的檔案；不改 `AGENTS.md`、`CLAUDE.md` |

哪張卡給哪個實作 AI，寫在任務卡的「執行者」欄。

---

## 檔案地圖

| 路徑 | 是什麼 | 誰改 |
|---|---|---|
| `AGENTS.md` | 所有 AI 的工作守則（角色、流程、品質門檻）。**Antigravity 自動載入** | PM |
| `CLAUDE.md` | Claude 的角色說明，第一行 `@AGENTS.md` 把守則一起載入。**Claude Code 自動載入** | PM |
| `.agents/workflows/pickup.md` | 實作 AI 接卡的步驟。在 Antigravity 是 `/pickup` 指令 | PM |
| `docs/tasks/README.md` | 任務總表 | PM；實作 AI 合併時改自己那一列 |
| `docs/tasks/_TEMPLATE.md` | 任務卡範本 | PM |
| `docs/tasks/T-000-example.md` | 寫好的範例卡（可刪） | — |
| `docs/reports/_TEMPLATE.md`、`T-000.md` | 回報範本與範例 | 實作 AI |
| `docs/trials/_TEMPLATE.md` | 給製作人的試用清單範本（一次一步） | PM 或實作 AI |
| `docs/tasks/PM-HANDOVER.md` | 換新的 PM 對話時的交接說明、踩過的地雷 | PM |
| `docs/prompts/` | 要貼給 PM、實作 AI 的提示詞 | 你 |
| `.github/pull_request_template.md` | PR 描述範本 | — |

---

## 從零開始（一次就好）

### 1. 建自己的 repo

1. 按 **Use this template → Create a new repository**，建議選 **Private**。
2. 如果是**現有專案**要套用這套流程：把本 repo 的 `AGENTS.md`、`CLAUDE.md`、`.agents/`、`.github/pull_request_template.md`、`docs/` 複製進你的專案根目錄即可。

### 2. 在電腦上準備 `gh`（實作 AI 要用）

實作 AI 用 GitHub CLI 開 PR、合併。在要跑實作 AI 的那台電腦：

```bash
gh auth login
gh auth status
```

`gh auth status` 顯示已登入才算好。然後把 repo clone 到電腦上，用 Antigravity 開啟這個資料夾。

### 3. 設定 PM（Claude）

PM 要能讀 repo、推分支、開 PR，所以用 **Claude Code**（[claude.ai/code](https://claude.ai/code) 網頁版，或 Claude 桌面 App 的 Code）：

1. 連上 GitHub，選你剛建的 repo，開一個新對話。
2. `CLAUDE.md` 會自動載入，Claude 就知道自己是 PM。
3. 第一句貼上 [`docs/prompts/pm-first-message.md`](docs/prompts/pm-first-message.md) 的內容。PM 會先讀你的程式碼，把 `AGENTS.md` 的第 2、3、5 節（專案說明、程式結構、品質門檻）補完，用 `pm/setup` 分支開 PR。

> 如果你用的是有「專案指示」欄位的 Claude 介面，可以把 [`docs/prompts/pm-project-instructions.md`](docs/prompts/pm-project-instructions.md) 貼進專案指示，之後每個新對話都不用再交代。

### 4. 設定實作 AI

| 實作 AI | 怎麼讓它照流程做 |
|---|---|
| **Antigravity** | 用它開啟 repo 資料夾。它會自動讀 `AGENTS.md`，`.agents/workflows/pickup.md` 會變成 `/pickup` 指令。之後每次只要輸入 `/pickup` |
| **Grok Bot** | 開一個新對話，貼上 [`docs/prompts/implementer-prompt.md`](docs/prompts/implementer-prompt.md)，把裡面的「執行者名稱」改成 `Grok Bot` |
| Claude Code、Cursor 等 | 同 Grok Bot，貼上同一段提示詞，改名稱即可 |

雲端版與桌面版的差別：雲端版跑在遠端 Linux，看不到你電腦裡的檔案、不能編譯 Windows 程式。任務卡寫「要在你的電腦上做」的，請用桌面版。

### 5. 跑第一輪

1. 等 PM 的 `pm/setup` PR 出來（不用你合併，實作 AI 接卡時會先合併）。
2. 跟 PM 說你要的第一個功能，例如「幫我開一張卡：首頁加上深色模式切換」。
3. PM 開好卡後會告訴你「在 Antigravity 輸入 `/pickup`」，或給你一段可以直接貼給 Grok Bot 的指令。
4. 實作 AI 做完會在對話最後貼【給 PM】區塊。要你試用的項目，它會一次只請你做一件事。
5. 回到 PM 對話說「驗收」，PM 會自己讀 PR 與回報；有問題它會開修正卡。

---

## 平常怎麼跟 PM 說話

| 你說 | PM 會做 |
|---|---|
| 「我想要 ⋯⋯」 | 讀程式、問你要決定的事（附建議）、寫卡、開 PR，告訴你給哪個實作 AI |
| 「驗收」 | 用 `gh` 看上次之後合併的 PR、讀回報與截圖，回你結果；有問題開修正卡 |
| 「現在進度？」 | 讀總表，一張卡一行：狀態、卡在哪 |
| 「這張卡改給 Grok Bot 做」 | 改卡片的執行者欄位與分支前綴 |
| 貼上【給 PM】區塊 | 同「驗收」，並對照區塊內容 |

## 規則重點（細節在 `AGENTS.md`）

- **一張卡、一條分支、一個 PR**，不直接推 `main`。PM 用 `pm/<簡述>`；實作 AI 用 `antigravity/T-xxx-<簡述>`、`grok/T-xxx-<簡述>`、`claude/T-xxx-<簡述>`、`cursor/T-xxx-<簡述>`。
- **白名單**：任務卡列出可以改的檔案，實作 AI 只能改這些。
- **品質門檻**：`AGENTS.md` 第 5 節的指令，推送前在本機全部跑過，結果貼進回報。
- **實作 AI 自己合併**的條件：品質門檻全過＋驗收與自我檢查全打勾＋沒有卡住＋分支包含最新 `main`。
- **卡不清楚就停**：寫進回報「要 PM 決定」，不要猜。
- **給製作人的東西**：白話、表格、數字；需要你動手時一次只請你做一件事。
- 預設**不用 GitHub 付費功能**（Actions、Releases）：品質門檻在本機跑。想用 CI 的話，在 `AGENTS.md` 第 4、5 節改寫即可。

## 常見問題

**PM 為什麼不自己寫程式？** 分開後，卡片就是規格、回報就是驗收紀錄，換任何 AI 接手都看得懂。額度用完時，你可以在卡片的執行者欄寫 Claude，讓 Claude 改當實作 AI（`CLAUDE.md` 有寫這個例外）。

**實作 AI 自己合併不危險嗎？** 合併條件寫死在 `AGENTS.md` 第 4 節；合併後發現 `main` 壞了，規則是先 `git revert` 再開新卡。不放心的話，把第 4 節改成「開 PR 後停下，等製作人合併」。

**要看畫面的測試怎麼辦？** 實作 AI 的終端機通常看不到你的螢幕。這類項目在卡片寫「交製作人」，用 `docs/trials/` 的試用清單一次一步請你試，不算失敗。
