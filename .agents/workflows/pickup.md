---
description: 接下一張任務卡（實作 AI）
---

1. `gh auth status`，失敗就停下請製作人登入 gh。
2. `git checkout main && git pull`。
3. 合併 PM 的卡：對每個遠端 `pm/*` 分支，若只改 `docs/tasks/**`、`docs/trials/**`、`docs/prompts/**`、`AGENTS.md`、`CLAUDE.md`、`.agents/workflows/**`，就 `git merge --no-ff origin/pm/<名稱>` 並推送 `main`，再刪除該遠端分支（若有對應的 PR，用 `gh pr merge` 合併也可以）；改到其他檔案的就略過並告訴製作人。
4. 重新讀 `AGENTS.md`（剛合併的 PM 分支可能改過它），再讀 `docs/tasks/README.md`，挑「執行者＝自己、狀態＝待執行、前置都已合併」中卡號最小的一張。狀態是「範例」的不算。沒有就告訴製作人「目前沒有待做的卡」並結束。
5. 開自己的分支（前綴見 `AGENTS.md` 第 4 節），在分支裡把總表那一列改成「執行中」，照 `AGENTS.md` 與任務卡實作、在本機跑第 5 節、開 PR、條件成立就自己合併、寫回報。
6. 結束時在對話最後貼【給 PM】區塊，並告訴製作人：卡號、PR、要他試用的項目（一次一步）。
