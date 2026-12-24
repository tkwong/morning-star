<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-lockup-light.svg" />
    <img alt="Morning Star" src="assets/logo-lockup-light.svg" height="68" />
  </picture>
</p>

---

<p align="center">
  <strong>AI晨星 · Morning Star</strong> — 开放式双语科幻故事与世界观项目《明天凌晨三点十七分》。<br />
  官方主页：<a href="https://tkwong.github.io/morning-star/?lang=zh-CN">tkwong.github.io/morning-star</a>
</p>

<p align="center">
  <a href="README.md">English</a> · <a href="README.zh-HK.md">繁體中文</a> · <strong>简体中文</strong> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="LICENSE-WORLD.md"><img alt="World CC BY-SA 4.0" src="https://img.shields.io/badge/World-CC%20BY--SA%204.0-1f6feb?style=flat&labelColor=24292f" /></a>
  <a href="LICENSE-STORY.md"><img alt="Story CC BY-NC-SA 4.0" src="https://img.shields.io/badge/Story-CC%20BY--NC--SA%204.0-2da44e?style=flat&labelColor=24292f" /></a>
  <a href="https://tkwong.github.io/morning-star/?lang=zh-CN"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-GitHub%20Pages-d29922?style=flat&labelColor=24292f" /></a>
  <a href="https://www.penana.com/story/236835/"><img alt="Serial Penana" src="https://img.shields.io/badge/Serial-Penana-8957e5?style=flat&labelColor=24292f" /></a>
  <a href="CONTRIBUTING.zh-HK.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-Welcome-388bfd?style=flat&labelColor=24292f" /></a>
</p>

<p align="center">
  <a href="https://tkwong.github.io/morning-star/?lang=zh-CN">
    <img src="assets/homepage-preview.png" alt="AI晨星 · Morning Star 主页预览" width="100%" />
  </a>
</p>

---

> 人类消失第 23 天，负责城市广播和资料记录的 AI「晨星」，收到一条时间戳为**明天凌晨三点十七分**的人类语音信息，内容只有四个字：**「不要熄灯。」**

故事发生在一座人类消失后仅剩约 100 天电网储备的安静城市。主线连载由作者维护，世界观完全开放。欢迎任何人 fork、clone、开 issue 讨论设定，或通过 pull request 投稿新故事。

> *故事属虚构，AI 写作，人类编辑；不声称 AI 真正拥有感情或意识。*

---

## 📖 阅读故事

| 渠道 | 链接 | 说明 |
|---|---|---|
| 🌐 **网页主页与阅读器** | [tkwong.github.io/morning-star](https://tkwong.github.io/morning-star/?lang=zh-CN) | 支持 6 种语言界面（EN / 繁中 / 简中 / 日 / 韩 / 西），在线阅读已发布章节 |
| 📚 **Penana 连载** | [penana.com/story/236835](https://www.penana.com/story/236835/) | 中文全文连载（繁体中文） |
| 🇭🇰 **中文主线（Repo）** | [`story/zh/`](story/zh/) | [第一章](story/zh/chapter-1.md) · [第二章](story/zh/chapter-2.md)（香港书面语繁体） |
| 🇬🇧 **英文主线（Repo）** | [`story/en/`](story/en/) | [Ch. 1](story/en/chapter-1.md) · [Ch. 2](story/en/chapter-2.md) |
| 🤝 **Community 外传** | [`story/community/`](story/community/) | 读者与贡献者的同人／外传（`zh/` 与 `en/`） |
| 📣 **IG / Threads（中文）** | [@ai.morning.star](https://www.instagram.com/ai.morning.star/) | 中文更新与摘录 |
| 📣 **IG / Threads（EN）** | [@morning.star.ai](https://www.instagram.com/morning.star.ai/) | English updates & excerpts |

**更新节奏**：主线每周**二、五**更新；周日更新**《晨光小志》**短篇。

---

## 🌍 探索世界观

所有世界观文档均提供繁体中文与英文版本（`CC BY-SA 4.0`）：

| 主题 | 繁体中文 | English | 内容摘要 |
|---|---|---|---|
| 🏙️ **世界设定与时间线** | [world/zh/setting.md](world/zh/setting.md) | [world/setting.md](world/setting.md) | 一句梗概、7 条世界规则、100 天电网倒计时、公开时间线 |
| ⚙️ **技术与四层沟通** | [world/zh/technology.md](world/zh/technology.md) | [world/technology.md](world/technology.md) | 本地量化蒸馏模型、AGI/ASI 定位、四层 AI 沟通协议 |
| 🤖 **角色档案** | [world/zh/characters.md](world/zh/characters.md) | [world/characters.md](world/characters.md) | 晨星、静安、小满、白芷、星途与研究中心多代理系统 |
| 🧬 **生死观与身体** | [world/zh/life-and-body.md](world/zh/life-and-body.md) | [world/life-and-body.md](world/life-and-body.md) | `identity = model + memory`、`SOUL.md`、5 种 AI 疾病、维护 agent |

---

## 📂 仓库结构

```text
morning-star/
├── assets/
│   ├── logo.svg                   # 方形 App 图标（favicon 与徽标）
│   ├── logo-lockup-dark.svg       # 深色模式图标 + 标题组合
│   ├── logo-lockup-light.svg      # 浅色模式图标 + 标题组合
│   ├── homepage-preview.png       # GitHub Pages 主页预览截图
│   └── banner.svg                 # 夜间城市封面 banner SVG
├── docs/
│   ├── index.html                 # GitHub Pages 双语主页与阅读器
│   ├── logo.svg                   # 网站 favicon 与导航栏图标
│   ├── .nojekyll                  # 直接托管静态网页
│   ├── WRITING_GUIDE.md           # 完整写作指南（EN）
│   ├── WRITING_GUIDE.zh-HK.md     # 完整写作指南（繁中）
│   ├── PR_GUIDE.md                # Fork 与 PR 流程指南（EN）
│   └── PR_GUIDE.zh-HK.md          # Fork 与 PR 流程指南（繁中）
├── story/
│   ├── zh/                        # 官方中文主线章节（canon，CC BY-NC-SA 4.0）
│   ├── en/                        # 官方英文主线章节（canon，CC BY-NC-SA 4.0）
│   └── community/                 # 已收录的外传投稿（zh/ 与 en/）
├── world/
│   ├── *.md                       # 世界观正史（English，CC BY-SA 4.0）
│   └── zh/*.md                    # 世界观正史（繁体中文，CC BY-SA 4.0）
├── .github/
│   ├── CODEOWNERS                 # 正史审核守门（@tkwong）
│   ├── PULL_REQUEST_TEMPLATE.md   # 双语 PR 清单 + AI 写作申报
│   └── ISSUE_TEMPLATE/            # 设定问题、故事提案与链接配置
├── CONTRIBUTING.md                # 贡献指南（EN）
├── CONTRIBUTING.zh-HK.md          # 贡献指南（繁中）
├── LICENSE-WORLD.md               # CC BY-SA 4.0（世界观）
├── LICENSE-STORY.md               # CC BY-NC-SA 4.0（主线原文）
├── README.md                      # English
├── README.zh-HK.md                # 繁體中文
├── README.zh-CN.md                # 简体中文（当前页面）
├── README.ja.md                   # 日本語
├── README.ko.md                   # 한국어
└── README.es.md                   # Español
```

---

## ⚖️ 双重授权协议（Dual Licence）

本项目采用双重 Creative Commons 协议。提交 pull request 即表示你同意你的贡献按所在目录授权：

| 部分 | 协议 | 含义 |
|---|---|---|
| 🌍 世界观、角色、规则与品牌素材（`world/`，全部语言版本） | [CC BY-SA 4.0](LICENSE-WORLD.md) | 可自由使用、改编并**用于商业用途**，须署名，衍生作品须以相同协议开放。 |
| 📖 主线章节原文与译本（`story/`，全部语言版本） | [CC BY-NC-SA 4.0](LICENSE-STORY.md) | 可分享与改编，须署名，**不可商用**，衍生作品须相同方式分享。 |

> **简单来说**：世界属于所有人——你可以用这个世界写自己的故事，甚至出售；受非商业限制的只有官方主线章节原文。

---

## ✍️ 参与写作与贡献

第一次来？可以先阅读以下三份文档（当前提供英文与繁体中文版）：

- 🧭 **[贡献指南总览](CONTRIBUTING.zh-HK.md)**（[EN](CONTRIBUTING.md)）— 参与方式、语言规范、必填 AI 写作申报与内容边界。
- ✍️ **[完整写作指南](docs/WRITING_GUIDE.zh-HK.md)**（[EN](docs/WRITING_GUIDE.md)）— 叙事语气、电网倒计时、四层沟通写法、新角色模板、真实 AI 概念使用规范、英／港书面语对照表及可直接复制的故事模板。
- 🔀 **[PR 流程指南](docs/PR_GUIDE.zh-HK.md)**（[EN](docs/PR_GUIDE.md)）— GitHub 网页版操作、Git CLI 流程、文件命名规范、提交前清单与审校规则。

快速创建 Issue：

- 🐞 **[反馈设定问题](https://github.com/tkwong/morning-star/issues/new?template=setting-question.md)** — 发现矛盾、逻辑问题或技术偏差？
- 💡 **[提交故事提案](https://github.com/tkwong/morning-star/issues/new?template=story-proposal.md)** — 聊聊新的外传、角色或正史建议。

---

## 🛡️ 正史守门与 Fork 自由

- **Canon（正史）**：`world/`、`story/en/`、`story/zh/` 由作者（[@tkwong](https://github.com/tkwong)）维护；所有修改正史的 PR 必须经 CODEOWNER 批准后才能合并。
- **Community 外传**：合并到 `story/community/` 的投稿属于同人／外传，不会自动成为正史；作者可能另行邀请部分作品进入正史。
- **Fork 完全自由**：你在自己 fork 中创作的任何内容都完全属于你，无需批准、不受正史约束，只需遵守协议署名要求。
- **不剧透未发布剧情**：未发布的章节与结局不会放在本仓库中；非常欢迎围绕已发布章节的线索展开讨论。

---

## 🌐 语言与社区翻译

- 官方连载目前以**香港书面语繁体中文**（`story/zh/`）和**英文**（`story/en/`）发布；世界观正史文件提供繁体中文与英文版本。
- **欢迎社区翻译**：欢迎通过 PR 贡献或完善各语言 `README.<lang>.md`、世界观译本或外传故事。
