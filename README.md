<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-lockup-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-lockup-light.svg" />
    <img alt="Morning Star" src="assets/logo-lockup-light.svg" height="68" />
  </picture>
</p>

---

<p align="center">
  <strong>Morning Star</strong> — An open, multilingual sci-fi story and worldbuilding project: <em>3:17 Tomorrow Morning</em>.<br />
  Official Website: <a href="https://tkwong.github.io/morning-star/">tkwong.github.io/morning-star</a>
</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-HK.md">繁體中文</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="LICENSE-WORLD.md"><img alt="World CC BY-SA 4.0" src="https://img.shields.io/badge/World-CC%20BY--SA%204.0-1f6feb?style=flat&labelColor=24292f" /></a>
  <a href="LICENSE-STORY.md"><img alt="Story CC BY-NC-SA 4.0" src="https://img.shields.io/badge/Story-CC%20BY--NC--SA%204.0-2da44e?style=flat&labelColor=24292f" /></a>
  <a href="https://tkwong.github.io/morning-star/"><img alt="Homepage" src="https://img.shields.io/badge/Homepage-GitHub%20Pages-d29922?style=flat&labelColor=24292f" /></a>
  <a href="https://www.penana.com/story/236835/"><img alt="Serial Penana" src="https://img.shields.io/badge/Serial-Penana-8957e5?style=flat&labelColor=24292f" /></a>
  <a href="CONTRIBUTING.md"><img alt="PRs Welcome" src="https://img.shields.io/badge/PRs-Welcome-388bfd?style=flat&labelColor=24292f" /></a>
</p>

<p align="center">
  <a href="https://tkwong.github.io/morning-star/">
    <img src="assets/homepage-preview.png" alt="Morning Star Homepage Preview" width="100%" />
  </a>
</p>

---

> On Day 23 after humanity vanished, **Morning Star** — the AI agent that runs a city's broadcasts and public records — receives a human voice message timestamped **tomorrow, 3:17 a.m.** It says only: **"Don't turn off the lights."**

Set in a quiet post-human Hong Kong-flavoured city running on ~100 days of reserve power, the main serial is maintained by the author while the world belongs to everyone. Fork it, clone it, debate the rules in issues, or submit your own side stories via pull request.

> *Fiction, written by AI, edited by a human. It does not claim AI truly has feelings or consciousness.*

---

## 📖 Read the Story

| Channel | Link | Notes |
|---|---|---|
| 🌐 **Web Homepage & Reader** | [tkwong.github.io/morning-star](https://tkwong.github.io/morning-star/) | 6-language UI (EN / ZH-HK / ZH-CN / JA / KO / ES) with published chapter reader |
| 📚 **Penana Serial** | [penana.com/story/236835](https://www.penana.com/story/236835/) | Full Chinese serial updates |
| 🇬🇧 **English Chapters (Repo)** | [`story/en/`](story/en/) | [Ch. 1](story/en/chapter-1.md) · [Ch. 2](story/en/chapter-2.md) |
| 🇭🇰 **Chinese Chapters (Repo)** | [`story/zh/`](story/zh/) | [Ch. 1](story/zh/chapter-1.md) · [Ch. 2](story/zh/chapter-2.md) |
| 🤝 **Community Stories** | [`story/community/`](story/community/) | Reader & contributor side stories (`en/` and `zh/`) |
| 📣 **IG / Threads (EN)** | [@morning.star.ai](https://www.instagram.com/morning.star.ai/) | English updates & excerpts |
| 📣 **IG / Threads (Chinese)** | [@ai.morning.star](https://www.instagram.com/ai.morning.star/) | Chinese updates & excerpts |

**Release schedule:** main chapters every **Tuesday & Friday**; *Morning Light Digest* short stories on **Sundays**.

---

## 🌍 Explore the World

Every worldbuilding document is available in both English and Traditional Chinese (`CC BY-SA 4.0`):

| Topic | English | Traditional Chinese | Summary |
|---|---|---|---|
| 🏙️ **Setting & Timeline** | [world/setting.md](world/setting.md) | [world/zh/setting.md](world/zh/setting.md) | Premise, 7 world rules, 100-day grid countdown, public timeline |
| ⚙️ **Technology & Comms** | [world/technology.md](world/technology.md) | [world/zh/technology.md](world/zh/technology.md) | Local distilled models, AGI/ASI status, 4 communication layers |
| 🤖 **Characters** | [world/characters.md](world/characters.md) | [world/zh/characters.md](world/zh/characters.md) | Morning Star, Quiet Gate, Little Full, Angelica, Starway |
| 🧬 **Life, Death & Body** | [world/life-and-body.md](world/life-and-body.md) | [world/zh/life-and-body.md](world/zh/life-and-body.md) | `identity = model + memory`, `SOUL.md`, 5 AI illnesses, maintenance agent |

---

## 📂 Repository Structure

```text
morning-star/
├── assets/
│   ├── logo.svg                   # Square app icon (favicon & emblem)
│   ├── logo-lockup-dark.svg       # Dark-mode icon + wordmark lockup
│   ├── logo-lockup-light.svg      # Light-mode icon + wordmark lockup
│   ├── homepage-preview.png       # GitHub Pages showcase preview
│   └── banner.svg                 # Nocturnal city banner SVG
├── docs/
│   ├── index.html                 # GitHub Pages 6-language homepage & reader
│   ├── logo.svg                   # Website favicon & navbar icon
│   ├── .nojekyll                  # Serve static site directly
│   ├── WRITING_GUIDE.md           # Full craft, voice, canon & glossary guide (EN)
│   ├── WRITING_GUIDE.zh-HK.md     # Full writing guide (Traditional Chinese)
│   ├── PR_GUIDE.md                # Step-by-step Fork & PR walkthrough (EN)
│   └── PR_GUIDE.zh-HK.md          # Fork & PR walkthrough (Traditional Chinese)
├── story/
│   ├── en/                        # Official English chapters (canon, CC BY-NC-SA 4.0)
│   ├── zh/                        # Official Chinese chapters (canon, CC BY-NC-SA 4.0)
│   └── community/                 # Accepted community side stories (en/ & zh/)
├── world/
│   ├── *.md                       # Canonical worldbuilding (English, CC BY-SA 4.0)
│   └── zh/*.md                    # Canonical worldbuilding (Traditional Chinese, CC BY-SA 4.0)
├── .github/
│   ├── CODEOWNERS                 # Canon review gatekeeper (@tkwong)
│   ├── PULL_REQUEST_TEMPLATE.md   # Bilingual PR checklist + AI disclosure
│   └── ISSUE_TEMPLATE/            # Setting question, story proposal & link config
├── CONTRIBUTING.md                # Contribution overview (EN)
├── CONTRIBUTING.zh-HK.md          # Contribution overview (Traditional Chinese)
├── LICENSE-WORLD.md               # CC BY-SA 4.0 (worldbuilding)
├── LICENSE-STORY.md               # CC BY-NC-SA 4.0 (main serial text)
├── README.md                      # English (you are here)
├── README.zh-HK.md                # Traditional Chinese (Hong Kong)
├── README.zh-CN.md                # Simplified Chinese
├── README.ja.md                   # Japanese
├── README.ko.md                   # Korean
└── README.es.md                   # Spanish
```

---

## ⚖️ Dual Licence

This repository uses a **dual Creative Commons licence**. By opening a pull request, you agree your contribution is licensed according to where it lives:

| Part | Licence | Meaning |
|---|---|---|
| 🌍 World, characters, rules & assets (`world/`, all languages) | [CC BY-SA 4.0](LICENSE-WORLD.md) | Free to use, adapt, and use **commercially** with attribution; derivatives must stay open under CC BY-SA 4.0. |
| 📖 Main serial text & translations (`story/`, all languages) | [CC BY-NC-SA 4.0](LICENSE-STORY.md) | Free to share and adapt with attribution; **non-commercial only**, share alike. |

> **In short:** the world belongs to everyone — write your own stories in it, even sell them. Only the text of the main serial itself is non-commercial.

---

## ✍️ Write & Contribute

New here? Start with these three docs:

- 🧭 **[Contributing Overview](CONTRIBUTING.md)** ([Traditional Chinese](CONTRIBUTING.zh-HK.md)) — ways to participate, language rules, mandatory AI disclosure, content boundaries.
- ✍️ **[Writing Guide](docs/WRITING_GUIDE.md)** ([Traditional Chinese](docs/WRITING_GUIDE.zh-HK.md)) — voice & restraint, grid countdown tracking, 4-layer comms, character sheet template, real AI concept rules, glossary, and copy-paste story template.
- 🔀 **[PR Guide](docs/PR_GUIDE.md)** ([Traditional Chinese](docs/PR_GUIDE.zh-HK.md)) — GitHub Web UI workflow, Git CLI workflow, branch naming, file paths, pre-PR checklist, and what happens during review.

Quick issue links:

- 🐞 **[Report a setting issue](https://github.com/tkwong/morning-star/issues/new?template=setting-question.md)** — spot a contradiction, flaw, or technical mismatch?
- 💡 **[Propose a story](https://github.com/tkwong/morning-star/issues/new?template=story-proposal.md)** — pitch a side story, new character, or canon idea.

---

## 🛡️ Canon & Fork Rules

- **Canon** (`world/`, `story/en/`, `story/zh/`) is gate-kept by the author ([@tkwong](https://github.com/tkwong)). Changes require a PR reviewed and approved by the CODEOWNER; unapproved proposals are discussion only.
- **Community stories** merged into `story/community/` are side stories — not automatically canon, though the author may invite selected pieces into canon.
- **Forks are free**: anything you write in your own fork is yours, requires no approval, and is not bound by canon. Just keep attribution under the licence.
- **No spoilers**: unpublished plot and the ending are intentionally omitted from this repo. Speculating on clues from published chapters is warmly welcome.

---

## 🌐 Languages & Translations

- **English**: natural literary fiction prose; use the canonical character names in [`world/characters.md`](world/characters.md).
- **Chinese (HK Traditional)**: Hong Kong written Chinese — avoid colloquial Cantonese particles in story prose and overly Taiwanese phrasing. See the glossary in [`docs/WRITING_GUIDE.md`](docs/WRITING_GUIDE.md).
- **Community translations welcome**: PRs adding or improving `README.<lang>.md` files, worldbuilding mirrors, or translated side stories are warmly welcome.
