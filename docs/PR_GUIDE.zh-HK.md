# PR 流程指引 · Pull Request Guide

[English](PR_GUIDE.md) | **繁體中文**

未喺 GitHub 開過 Pull Request？唔使擔心。呢份指引分開教你 **GitHub 網頁版（唔使開 terminal）** 同 **Git CLI** 兩種方法，仲有提交之後點審核。

---

## 方法 A：GitHub 網頁版（免 Terminal）

最適合提交單一篇故事、改錯字或者修訂一份文件。

1. 打開 [`https://github.com/tkwong/morning-star`](https://github.com/tkwong/morning-star)，按右上角 **Fork**，複製一份去你自己嘅帳號。
2. 喺**你自己嘅 fork** 入面開新分支（撳 `main` 下拉選單 → 輸入例如 `story/the-vending-machine` → **Create branch**）。
3. 進入目標資料夾：
   - 中文外傳 → `story/community/zh/`
   - 英文外傳 → `story/community/en/`
   - 世界觀建議 → `world/zh/`（建議同步 `world/`）
4. 按 **Add file → Create new file**，用英文小寫加連字號改檔名（例如 `the-vending-machine.md`），貼上 **[寫作指引](WRITING_GUIDE.zh-HK.md)** 第 8 節嘅檔頭同故事正文。
5. 按 **Commit changes...**，寫清楚 commit message（例如 `story(zh): add The Vending Machine`）。
6. 返去你 fork 嘅首頁，按 **Compare & pull request**。
7. 填妥 PR 模板（特別係 **AI 寫作申報** 同 **授權確認**），按 **Create pull request**。

---

## 方法 B：Git CLI（本地操作）

適合同時改幾份檔案、做中英雙語版本，或者喺本地檢查排版。

```bash
# 1. 先喺 GitHub Fork tkwong/morning-star，再 clone 你自己個 fork：
git clone https://github.com/<your-username>/morning-star.git
cd morning-star

# 2. 加入 upstream 方便同步最新進度：
git remote add upstream https://github.com/tkwong/morning-star.git
git fetch upstream

# 3. 由 upstream/main 開一條清楚命名嘅分支：
git checkout -b story/the-vending-machine upstream/main

# 4. 新增或修改檔案，例如：
#    story/community/zh/the-vending-machine.md

# 5. Commit 之前先檢查改動：
git status
git diff

# 6. Stage、commit 同 push 去你嘅 fork：
git add story/community/zh/the-vending-machine.md
git commit -m "story(zh): add The Vending Machine (Day 40)"
git push -u origin story/the-vending-machine
```

之後去 GitHub 網頁（或行 `gh pr create --repo tkwong/morning-star`）填妥 PR 清單就完成。

---

## 分支、路徑同檔名規範

| 貢獻類型 | 目標資料夾 | 分支命名例子 | 檔名例子 |
|---|---|---|---|
| 中文 community 外傳 | `story/community/zh/` | `story/vending-machine-zh` | `the-vending-machine.md` |
| 英文 community 外傳 | `story/community/en/` | `story/vending-machine-en` | `the-vending-machine.md` |
| 世界觀建議 | `world/zh/`（＋ `world/`） | `world/station-backup-power` | `setting.md` |
| 錯字／翻譯修正 | 原檔案路徑 | `fix/ch1-typo` | — |
| 文件／指引 | `docs/` 或根目錄 | `docs/glossary-update` | — |

規則：
- 新故事檔名統一用**英文小寫加連字號**（`kebab-case.md`），唔加空格、大寫或特殊符號。
- **一個 PR 只做一件事**（一篇故事或一個設定主題），審核會快好多。
- 除非係明確錯字，否則唔好直接修改官方已發布章節（`story/zh/chapter-*.md`、`story/en/chapter-*.md`）。

---

## 提交 PR 前檢查清單

按 **Create pull request** 前，請逐項核對：

- [ ] 檔案擺啱資料夾，檔名係 `kebab-case.md`。
- [ ] 已標明「人類消失第幾天」同大約剩餘電量，並同倒數一致。
- [ ] 角色權限同盲點符合 [`world/zh/characters.md`](../world/zh/characters.md)（新角色已填完整模板）。
- [ ] 冇血腥、恐怖、屍體或「AI 滅人類」情節。
- [ ] 旁白冇宣稱 AI 真正有感情或意識。
- [ ] 語言符合規範（中文故事用香港書面語，唔夾雜廣東話口語字；英文自然流暢）。
- [ ] **AI 寫作申報** 已如實填寫（模式同模型名稱）。
- [ ] 已確認雙授權條款（世界觀 CC BY-SA 4.0；故事原文 CC BY-NC-SA 4.0）。
- [ ] 冇未發布劇透、侵權抄襲或無效相對連結。

---

## 審核與分支保護（Branch Protection）點運作？

`main` 分支設有保護規則，確保正史整潔可追查：

- **必須經 PR 合併**——外部貢獻者唔可以直接 push 入 `main`。
- **最少 1 個 approval** 同 **CODEOWNER 審核（`@tkwong`）**（定義於 [`.github/CODEOWNERS`](../.github/CODEOWNERS)）。
- **Dismiss stale approvals**：如果批核之後你再 push 新 commit，舊 approval 會自動失效，要由 `@tkwong` 重新睇過先可以合併。
- 審核重點係設定一致、語氣克制、AI 申報同授權條款是否清晰。

### Community 外傳 vs 正史（Canon）

- 合併入 `story/community/` 即係成為官方收錄嘅**讀者外傳**，保留你嘅署名，**唔會自動變成正史**。
- 改動 `world/`、`story/en/`、`story/zh/` 屬於修改正史，審核較嚴；建議先開 **[設定問題](../.github/ISSUE_TEMPLATE/setting-question.md)** Issue 傾好方向再改。

### 想完全自由創作？

你唔一定要開 PR。喺你自己嘅 **fork** 入面，所有故事都完全屬於你——想寫另一個結局、改晒規則、甚至商業出版都可以（記住 `world/` 係 **CC BY-SA 4.0**），只需要保留署名同相同方式分享就可以。
