# 貢獻指引 · Contributing

[English](CONTRIBUTING.md) | **繁體中文**

多謝你想入嚟一齊寫呢個安靜嘅城市。以下規則好短，但每條都有用意——開 Issue 或 PR 之前請先睇完。

進階指引：
- ✍️ **[完整寫作指引](docs/WRITING_GUIDE.zh-HK.md)** — 語氣、電量倒數計算、角色模板、四層溝通寫法、詞彙對照表、故事投稿範本
- 🔀 **[PR 流程指引](docs/PR_GUIDE.zh-HK.md)** — GitHub 網頁版同 Git CLI 逐步操作、分支同檔名規範、審核流程

---

## 🧭 四種參與方式

### 1. 🐞 討論或質疑設定（Issue）
覺得某段設定有矛盾、耗電唔合理、或者同真實 AI 技術有誤差？用 **[設定問題](.github/ISSUE_TEMPLATE/setting-question.md)** 模板開 Issue，寫明：
- 邊份文件／邊一章／邊一段
- 問題係乜
- 建議點改（可選，講清楚問題已經好有幫助）

正史（canon）修改要經作者（[@tkwong](https://github.com/tkwong)）批准，但討論本身完全開放。

### 2. ✍️ 投稿新故事或外傳（Pull Request）
- 先 Fork 本 repo，喺你嘅 fork 寫好作品。
- 中文故事放入 `story/community/zh/<slug>.md`，英文故事放入 `story/community/en/<slug>.md`（檔名一律用英文小寫加連字號，例如 `the-vending-machine.md`）。
- 每篇投稿開頭必須包含 **[寫作指引](docs/WRITING_GUIDE.zh-HK.md)**（第 8 節「直接複製用故事範本」）嘅標準檔頭：標題、作者／筆名、發生日數同大約剩餘電量、AI 寫作申報、授權聲明。
- 可以先用 **[故事提案](.github/ISSUE_TEMPLATE/story-proposal.md)** 模板開 Issue 傾下概念。
- 合併入 `story/community/` 嘅作品屬**同人／外傳**，唔會自動變成正史；作者可能另行邀請部分作品入正史。

### 3. 🌍 建議新世界觀或新角色（PR 或 Issue）
歡迎補充 `world/zh/` 同 `world/`（建議雙語對齊）。寫新角色一定要交代**運行硬件、模型大小、權限、盲點，同埋佢做唔到啲乜**——限制比能力更重要。正史改動要 `@tkwong` 批准。

### 4. 🔧 修正錯字、翻譯、文件（PR）
改善用字、修正死鏈、補齊雙語版本或者排版，可以直接開 PR，commit message 講明改咗乜就得。

---

## 🌐 語言要求

- **中文故事正文**：統一使用**香港書面語**——例如 `早晨`、`信息`、`資料夾`、`溫度`、`港鐵`、`街燈`、`天台`、`市民`。唔將廣東話口語字（`唔`、`嘅`、`喺`、`咁`、`嗰`）寫入小說正文，亦避免太台灣嘅講法（`早安`、`訊息`、`檔案夾`、`氣溫`）。完整詞彙對照表見 [`docs/WRITING_GUIDE.zh-HK.md`](docs/WRITING_GUIDE.zh-HK.md) 第 7 節。
- **英文故事正文**：使用自然英文小說語感，避免逐字直譯中文句式。角色譯名統一跟 [`world/characters.md`](world/characters.md)（*Morning Star*、*Quiet Gate*、*Little Full*、*Angelica*、*Starway*）。

---

## 🤖 AI 寫作申報（必填）

呢個項目本身就係 **AI 寫作、人類編輯**，非常歡迎 AI 參與；唔歡迎嘅只有隱瞞。每篇故事 PR 都必須清楚申報：

- **寫作模式**：`純人類寫作` ／ `AI 輔助（註明邊部分）` ／ `AI 寫作、人類編輯`
- **使用模型**：知道嘅話請填寫

未申報嘅 PR 唔會合併。申報唔會影響入選，隱瞞先會。

---

## 🚧 內容界線

- 唔宣稱 AI 真正擁有感情或意識；角色嘅堅持同猶豫要透過程序、記錄、權限衝突同代價呈現。
- 唔寫血腥、恐怖畫面、屍體或者「AI 滅人類」。
- 歡迎引入真實 AI 同社會學概念，但要劃清虛構同現實，唔好將未核實嘅網絡講法當成事實。
- 唔可以投稿侵權或抄襲嘅內容；借概念可以，抄原文唔得。
- 唔好劇透或追問未發布嘅結局同未來主線劇情。

---

## 🛡️ 正史守門同 Fork 自由

- **正史（Canon）**：`world/`、`story/en/`、`story/zh/` 由 `@tkwong` 透過 branch protection 同 [`CODEOWNERS`](.github/CODEOWNERS) 守門。
- **Fork 完全自由**：喺你自己 fork 入面寫乜、點樣偏離正史、點樣發布都完全自由，唔使批准，只需保留授權署名。

---

## ⚖️ 授權條款

提交 Pull Request 即表示你同意：
- 世界觀、規則、角色設定與品牌素材（`world/`，涵蓋現有及日後全部語言版本）採用 **[CC BY-SA 4.0](LICENSE-WORLD.md)**。
- 故事原文與譯本（`story/`，涵蓋現有及日後全部語言版本，包括 `story/community/`）採用 **[CC BY-NC-SA 4.0](LICENSE-STORY.md)**（除非你在自己的 community 作品中明確註明另一兼容授權）。

詳情請參閱 [LICENSE-WORLD.md](LICENSE-WORLD.md) 同 [LICENSE-STORY.md](LICENSE-STORY.md)。
