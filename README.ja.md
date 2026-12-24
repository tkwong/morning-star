<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-lockup-light.svg" />
    <img alt="Morning Star" src="assets/logo-lockup-light.svg" height="68" />
  </picture>
</p>

---

<p align="center">
  <strong>Morning Star（AI晨星）</strong> — オープンなバイリンガルSF小説・世界観構築プロジェクト『明日の午前3時17分』。<br />
  公式サイト：<a href="https://tkwong.github.io/morning-star/?lang=ja">tkwong.github.io/morning-star</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-HK.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a> · <strong>日本語</strong> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="LICENSE-WORLD.md"><img alt="World CC BY-SA 4.0" src="https://img.shields.io/badge/World-CC%20BY--SA%204.0-1f6feb?style=flat&labelColor=24292f" /></a>
  <a href="LICENSE-STORY.md"><img alt="Story CC BY-NC-SA 4.0" src="https://img.shields.io/badge/Story-CC%20BY--NC--SA%204.0-2da44e?style=flat&labelColor=24292f" /></a>
  <a href="https://tkwong.github.io/morning-star/?lang=ja"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-GitHub%20Pages-d29922?style=flat&labelColor=24292f" /></a>
  <a href="https://www.penana.com/story/236835/"><img alt="Serial Penana" src="https://img.shields.io/badge/Serial-Penana-8957e5?style=flat&labelColor=24292f" /></a>
  <a href="CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-Welcome-388bfd?style=flat&labelColor=24292f" /></a>
</p>

<p align="center">
  <a href="https://tkwong.github.io/morning-star/?lang=ja">
    <img src="assets/homepage-preview.png" alt="Morning Star ホームページプレビュー" width="100%" />
  </a>
</p>

---

> 人類が姿を消してから23日目。都市の放送と記録を担うAI「モーニングスター（晨星）」は、**明日の午前3時17分**というタイムスタンプを持つ人間の音声メッセージを受信する。内容はただ一言、**「明かりを消さないで。」**

舞台は、人類消失後におよそ100日分の電力しか残っていない静かな香港テイストの都市です。本編連載は作者が管理し、世界観は誰にでも開かれています。Fork、clone、Issue での設定議論、そして Pull Request によるスピンオフ投稿を歓迎します。

> *本作はフィクションであり、AIが執筆し人間が編集しています。AIが本当に感情や意識を持つと主張するものではありません。*

---

## 📖 物語を読む

| チャネル | リンク | 備考 |
|---|---|---|
| 🌐 **公式ホームページ＆リーダー** | [tkwong.github.io/morning-star](https://tkwong.github.io/morning-star/?lang=ja) | 6言語UI対応（EN / 繁中 / 簡中 / 日 / 韓 / 西）、既刊章リーダー |
| 📚 **Penana 連載** | [penana.com/story/236835](https://www.penana.com/story/236835/) | 中国語（繁体字）全文連載 |
| 🇬🇧 **英語版本編（Repo）** | [`story/en/`](story/en/) | [Ch. 1](story/en/chapter-1.md) · [Ch. 2](story/en/chapter-2.md) |
| 🇭🇰 **中国語版本編（Repo）** | [`story/zh/`](story/zh/) | [第1章](story/zh/chapter-1.md) · [第2章](story/zh/chapter-2.md) |
| 🤝 **コミュニティ外伝** | [`story/community/`](story/community/) | 読者・コントリビューターの二次創作・外伝（`en/`・`zh/`） |
| 📣 **IG / Threads（EN）** | [@morning.star.ai](https://www.instagram.com/morning.star.ai/) | 英語版の更新・抜粋 |
| 📣 **IG / Threads（ZH）** | [@ai.morning.star](https://www.instagram.com/ai.morning.star/) | 中国語版の更新・抜粋 |

**更新スケジュール**：本編は毎週**火・金曜日**、日曜日は短編『晨光小誌（Morning Light Digest）』を更新。

---

## 🌍 世界観を探索する

すべての世界観ドキュメントは英語・繁体字中国語で公開されています（`CC BY-SA 4.0`）：

| テーマ | English | 繁體中文 | 概要 |
|---|---|---|---|
| 🏙️ **設定・年表** | [world/setting.md](world/setting.md) | [world/zh/setting.md](world/zh/setting.md) | あらすじ、7つの世界ルール、100日電力カウントダウン、公開年表 |
| ⚙️ **技術・通信層** | [world/technology.md](world/technology.md) | [world/zh/technology.md](world/zh/technology.md) | ローカル量子化・蒸留モデル、AGI/ASIの位置づけ、4層の通信プロトコル |
| 🤖 **キャラクター** | [world/characters.md](world/characters.md) | [world/zh/characters.md](world/zh/characters.md) | 晨星、靜安、小滿、白芷、星途、研究センターのマルチエージェント |
| 🧬 **死生観・身体** | [world/life-and-body.md](world/life-and-body.md) | [world/zh/life-and-body.md](world/zh/life-and-body.md) | `identity = model + memory`、`SOUL.md`、5つのAI疾患、保守エージェント |

---

## 📂 リポジトリ構成

```text
morning-star/
├── assets/
│   ├── logo.svg                   # 正方形アプリアイコン（favicon・ロゴ）
│   ├── logo-lockup-dark.svg       # ダークモード用アイコン＋ロゴタイプ
│   ├── logo-lockup-light.svg      # ライトモード用アイコン＋ロゴタイプ
│   ├── homepage-preview.png       # GitHub Pages プレビュー画像
│   └── banner.svg                 # 夜の都市バナー SVG
├── docs/
│   ├── index.html                 # GitHub Pages バイリンガルサイト＆リーダー
│   ├── logo.svg                   # サイト用 favicon・ナビアイコン
│   ├── .nojekyll                  # 静的サイトをそのまま配信
│   ├── WRITING_GUIDE.md           # 執筆ガイド（EN）
│   ├── WRITING_GUIDE.zh-HK.md     # 執筆ガイド（繁中）
│   ├── PR_GUIDE.md                # Fork & PR 手順ガイド（EN）
│   └── PR_GUIDE.zh-HK.md          # Fork & PR 手順ガイド（繁中）
├── story/
│   ├── en/                        # 公式英語版チャプター（正史、CC BY-NC-SA 4.0）
│   ├── zh/                        # 公式中国語版チャプター（正史、CC BY-NC-SA 4.0）
│   └── community/                 # 採択されたコミュニティ外伝（en/・zh/）
├── world/
│   ├── *.md                       # 正史世界観（English、CC BY-SA 4.0）
│   └── zh/*.md                    # 正史世界観（繁體中文、CC BY-SA 4.0）
├── .github/
│   ├── CODEOWNERS                 # 正史レビュー責任者（@tkwong）
│   ├── PULL_REQUEST_TEMPLATE.md   # バイリンガル PR チェックリスト＋AI利用申告
│   └── ISSUE_TEMPLATE/            # 設定質問・ストーリー提案テンプレート
├── CONTRIBUTING.md                # コントリビューション概要（EN）
├── CONTRIBUTING.zh-HK.md          # コントリビューション概要（繁中）
├── LICENSE-WORLD.md               # CC BY-SA 4.0（世界観）
├── LICENSE-STORY.md               # CC BY-NC-SA 4.0（本編本文）
├── README.md                      # English
├── README.zh-HK.md                # 繁體中文
├── README.zh-CN.md                # 简体中文
├── README.ja.md                   # 日本語（現在のページ）
├── README.ko.md                   # 한국어
└── README.es.md                   # Español
```

---

## ⚖️ デュアルライセンス

本リポジトリは**2種類の Creative Commons ライセンス**を採用しています。Pull Request を送ることで、配置先に応じたライセンスに同意したものとみなされます：

| 対象 | ライセンス | 内容 |
|---|---|---|
| 🌍 世界観・キャラ・ルール・素材（`world/`、全言語版） | [CC BY-SA 4.0](LICENSE-WORLD.md) | 帰属表示を条件に**商用利用を含め**自由に利用・改変可能。派生物も同じライセンスで公開。 |
| 📖 本編本文と翻訳（`story/`、全言語版） | [CC BY-NC-SA 4.0](LICENSE-STORY.md) | 帰属表示・継承を条件に共有・改変可能。**非商用のみ**。 |

> **ひとことで言うと**：世界観はみんなのもの——自分の物語を書いて販売することも自由です。非商用制限は公式本編の本文のみに適用されます。

---

## ✍️ 執筆・コントリビュート

初めての方はこちらの3つのガイドからご覧ください（英語版・繁体字中国語版）：

- 🧭 **[コントリビューション概要](CONTRIBUTING.md)**（[繁中](CONTRIBUTING.zh-HK.md)）— 参加方法、言語ルール、必須のAI利用申告、表現境界。
- ✍️ **[執筆ガイド](docs/WRITING_GUIDE.md)**（[繁中](docs/WRITING_GUIDE.zh-HK.md)）— 文体と抑制、電力残量管理、4層通信、新キャラ設計テンプレート、実在AI概念の扱い、用語集、コピペ用原稿テンプレート。
- 🔀 **[PR ガイド](docs/PR_GUIDE.md)**（[繁中](docs/PR_GUIDE.zh-HK.md)）— GitHub Web UI 手順、Git CLI 手順、ファイル命名規則、提出前チェックリスト、CODEOWNERS レビュー基準。

Issue テンプレート：

- 🐞 **[設定の問題を報告する](https://github.com/tkwong/morning-star/issues/new?template=setting-question.md)** — 矛盾や技術的な違和感を見つけた場合。
- 💡 **[ストーリーを提案する](https://github.com/tkwong/morning-star/issues/new?template=story-proposal.md)** — 外伝、新キャラクター、正史案のピッチ。

---

## 🛡️ 正史（Canon）と Fork の自由

- **正史**（`world/`、`story/en/`、`story/zh/`）は作者（[@tkwong](https://github.com/tkwong)）が管理し、CODEOWNER 承認済みの PR のみマージされます。
- **`story/community/` の外伝**は公式に収録されたサイドストーリーであり、自動的に正史になるわけではありません（作者から正史入りを招待する場合もあります）。
- **Fork は完全自由**：あなたの Fork に書いた作品はすべてあなたのものです。承認も正史への準拠も不要ですが、ライセンスの帰属表示だけ守ってください。
- **ネタバレ禁止**：未公開の展開や結末は本リポジトリには含まれていません。既刊章の伏線に関する考察は大歓迎です。

---

## 🌐 言語とコミュニティ翻訳

- 現在の公式本編は**英語**（`story/en/`）と**香港書面語・繁体字中国語**（`story/zh/`）で公開されています。
- **コミュニティ翻訳を歓迎**：`README.<lang>.md` の改善・追加言語の追加、世界観や外伝の日本語訳 PR もお気軽にご提案ください。
