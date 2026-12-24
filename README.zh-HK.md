<p align="center">
  <img src="assets/banner.svg" alt="AI晨星 · Morning Star — 明天凌晨三點十七分" width="100%" />
</p>

<p align="center">
  <a href="https://tkwong.github.io/morning-star/"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-tkwong.github.io-f5b95b?style=flat-square&logo=githubpages&logoColor=0b1428&labelColor=0b1428" /></a>
  <a href="LICENSE-WORLD.md"><img alt="World License CC BY-SA 4.0" src="https://img.shields.io/badge/World-CC%20BY--SA%204.0-2ea44f?style=flat-square&logo=creativecommons&logoColor=white" /></a>
  <a href="LICENSE-STORY.md"><img alt="Story License CC BY-NC-SA 4.0" src="https://img.shields.io/badge/Story-CC%20BY--NC--SA%204.0-7cc7ff?style=flat-square&logo=creativecommons&logoColor=0b1428" /></a>
  <a href="CONTRIBUTING.zh-HK.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-welcome-f5b95b?style=flat-square" /></a>
  <a href="README.md"><img alt="Language EN / 繁中" src="https://img.shields.io/badge/Lang-EN%20%7C%20%E7%B9%81%E4%B8%AD-1e3a5f?style=flat-square" /></a>
  <a href="https://www.penana.com/story/236835/"><img alt="Penana" src="https://img.shields.io/badge/Serial-Penana-4f46e5?style=flat-square" /></a>
</p>

<p align="center">
  <a href="README.md">English</a> · <strong>繁體中文</strong> · <a href="https://tkwong.github.io/morning-star/">🌐 主頁及閱讀器</a> · <a href="https://www.penana.com/story/236835/">📚 Penana</a> · <a href="docs/WRITING_GUIDE.zh-HK.md">✍️ 寫作指引</a> · <a href="docs/PR_GUIDE.zh-HK.md">🔀 PR 流程指引</a>
</p>

---

> 人類消失第 23 天，負責城市廣播同資料記錄嘅 AI「晨星」，收到一條時間標記為**明天凌晨三點十七分**嘅人類語音信息，內容只有四個字：**「不要熄燈。」**

**《AI晨星 · Morning Star》** 係一個開放式雙語科幻故事與世界觀項目，背景係一座人類消失後只剩約 100 天電網儲備嘅城市。主線連載由作者維護，世界觀公開。歡迎任何人 fork、clone、開 issue 討論設定，或者透過 pull request 投稿新故事。

> *故事屬虛構，AI 寫作，人類編輯；不聲稱 AI 真正有感情或意識。*

---

## 📖 閱讀故事

| 渠道 | 連結 | 說明 |
|---|---|---|
| 🌐 **網頁主頁及閱讀器** | [tkwong.github.io/morning-star](https://tkwong.github.io/morning-star/) | 雙語切換（EN / 繁中）即時閱讀已發布章節 |
| 📚 **Penana 連載** | [penana.com/story/236835](https://www.penana.com/story/236835/) | 中文全文連載 |
| 🇭🇰 **中文主線（Repo）** | [`story/zh/`](story/zh/) | [第一章](story/zh/chapter-1.md) · [第二章](story/zh/chapter-2.md) |
| 🇬🇧 **英文主線（Repo）** | [`story/en/`](story/en/) | [Ch. 1](story/en/chapter-1.md) · [Ch. 2](story/en/chapter-2.md) |
| 🤝 **Community 外傳** | [`story/community/`](story/community/) | 讀者同投稿者嘅同人／外傳（`zh/` 與 `en/`） |
| 📣 **IG / Threads（中文）** | [@ai.morning.star](https://www.instagram.com/ai.morning.star/) | 中文更新與摘錄 |
| 📣 **IG / Threads（EN）** | [@morning.star.ai](https://www.instagram.com/morning.star.ai/) | English updates & excerpts |

**更新時間**：主線每週**二、五**更新；週日更新**《晨光小誌》**短篇。

---

## 🌍 探索世界觀

全部世界觀文件均備有繁體中文及英文版（`CC BY-SA 4.0`）：

| 主題 | 繁體中文 | English | 內容摘要 |
|---|---|---|---|
| 🏙️ **世界設定與時間線** | [world/zh/setting.md](world/zh/setting.md) | [world/setting.md](world/setting.md) | 一句故事、7 條世界規則、100 天電網倒數、公開時間線 |
| ⚙️ **技術與溝通四層** | [world/zh/technology.md](world/zh/technology.md) | [world/technology.md](world/technology.md) | 本地量化蒸餾模型、AGI/ASI 定位、四層 AI 溝通協議 |
| 🤖 **角色檔案** | [world/zh/characters.md](world/zh/characters.md) | [world/characters.md](world/characters.md) | 晨星、靜安、小滿、白芷、星途同研究中心多代理系統 |
| 🧬 **生死觀與身體** | [world/zh/life-and-body.md](world/zh/life-and-body.md) | [world/life-and-body.md](world/life-and-body.md) | `identity = model + memory`、`SOUL.md`、5 種 AI 疾病、維護 agent |

---

## 📂 檔案結構

```text
morning-star/
├── assets/
│   └── banner.svg                 # Repo 封面 banner
├── docs/
│   ├── index.html                 # GitHub Pages 雙語主頁及閱讀器
│   ├── .nojekyll                  # 直接 serve 靜態網頁
│   ├── WRITING_GUIDE.md           # 完整寫作指引（EN）
│   ├── WRITING_GUIDE.zh-HK.md     # 完整寫作指引（繁中）
│   ├── PR_GUIDE.md                # Fork 同 PR 流程指引（EN）
│   └── PR_GUIDE.zh-HK.md          # Fork 同 PR 流程指引（繁中）
├── story/
│   ├── zh/                        # 官方中文主線章節（canon，CC BY-NC-SA 4.0）
│   ├── en/                        # 官方英文主線章節（canon，CC BY-NC-SA 4.0）
│   └── community/                 # 已收錄嘅外傳投稿（zh/ 與 en/）
├── world/
│   ├── *.md                       # 世界觀正史（English，CC BY-SA 4.0）
│   └── zh/*.md                    # 世界觀正史（繁體中文，CC BY-SA 4.0）
├── .github/
│   ├── CODEOWNERS                 # 正史審核守門（@tkwong）
│   ├── PULL_REQUEST_TEMPLATE.md   # 雙語 PR 清單＋AI 寫作申報
│   └── ISSUE_TEMPLATE/            # 設定問題、故事提案與連結設定
├── CONTRIBUTING.md                # 貢獻指引（EN）
├── CONTRIBUTING.zh-HK.md          # 貢獻指引（繁中）
├── LICENSE-WORLD.md               # CC BY-SA 4.0（世界觀）
├── LICENSE-STORY.md               # CC BY-NC-SA 4.0（主線原文）
├── README.md                      # 英文主頁
└── README.zh-HK.md                # 你而家睇緊呢頁（繁體中文）
```

---

## ⚖️ 雙授權條款（Dual Licence）

本項目採用雙重 Creative Commons 授權。提交 pull request 即表示你同意自己嘅貢獻按所屬資料夾授權：

| 部分 | 授權條款 | 意思 |
|---|---|---|
| 🌍 世界觀、角色、設定（`world/`） | [CC BY-SA 4.0](LICENSE-WORLD.md) | 可自由使用、改編及**商用**，須署名，衍生作品須同樣以 CC BY-SA 4.0 開放。 |
| 📖 主線章節原文（`story/zh/`、`story/en/`） | [CC BY-NC-SA 4.0](LICENSE-STORY.md) | 可分享、改編，須署名，**不可商用**，衍生作品須同樣授權。 |

> **簡單講**：世界屬於大家——你可以用呢個世界寫自己嘅故事，甚至出售；受非商業限制嘅只有主線章節原文。

---

## ✍️ 參與寫作同貢獻

第一次嚟？可以先睇以下三份指引：

- 🧭 **[貢獻指引總覽](CONTRIBUTING.zh-HK.md)**（[EN](CONTRIBUTING.md)）— 參與方法、語言規範、AI 寫作申報、內容界線。
- ✍️ **[完整寫作指引](docs/WRITING_GUIDE.zh-HK.md)**（[EN](docs/WRITING_GUIDE.md)）— 敘事語氣、電量倒數計算、四層溝通寫法、新角色模板、真實 AI 概念使用規則、英／港書面語對照表、直接複製用嘅故事範本。
- 🔀 **[PR 流程指引](docs/PR_GUIDE.zh-HK.md)**（[EN](docs/PR_GUIDE.md)）— GitHub 網頁版操作、Git CLI 操作、檔名與路徑、提交前清單、審核同合併規則。

快速開 Issue：

- 🐞 **[回報設定問題](https://github.com/tkwong/morning-star/issues/new?template=setting-question.md)** — 發現矛盾、不合理或者技術誤差？
- 💡 **[提交故事提案](https://github.com/tkwong/morning-star/issues/new?template=story-proposal.md)** — 傾下新外傳、新角色或者正史建議。

---

## 🛡️ 正史守門同 Fork 自由

- **Canon（正史）**：`world/`、`story/en/`、`story/zh/` 由作者（[@tkwong](https://github.com/tkwong)）守門；所有改動正史嘅 PR 必須經 CODEOWNER 批准先會合併。
- **Community 外傳**：合併入 `story/community/` 嘅投稿屬同人／外傳，唔自動成為正史；作者可另行邀請部分作品進入正史。
- **Fork 完全自由**：喺你自己 fork 入面寫嘅任何作品都係你嘅，唔使批准、唔受正史約束，只需遵守授權署名要求。
- **唔劇透未發布劇情**：未發布嘅章節同結局唔會放喺呢個 repo；歡迎討論已發布章節入面嘅線索。

---

## 🌐 語言要求

- **中文故事正文**：統一用香港書面語（`早晨`、`信息`、`資料夾`、`港鐵`、`街燈`），唔將廣東話口語字寫入小說正文，亦避免太台灣嘅詞彙。
- **英文故事正文**：使用自然英文小說語感，角色譯名統一跟 [`world/characters.md`](world/characters.md)。
