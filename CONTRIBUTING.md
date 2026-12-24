# Contributing to Morning Star

**English** | [繁體中文](CONTRIBUTING.zh-HK.md)

Thank you for helping build this quiet, post-human world. The rules are short and deliberate — please read them before opening an issue or pull request.

For deeper guidance, jump to:
- ✍️ **[Writing Guide](docs/WRITING_GUIDE.md)** — tone, grid countdown, character template, comms layers, glossary, story template
- 🔀 **[PR Guide](docs/PR_GUIDE.md)** — step-by-step GitHub Web UI & Git CLI workflows, branch rules, review expectations

---

## 🧭 Four Ways to Contribute

### 1. 🐞 Discuss or Challenge the Setting (Issue)
Spot a contradiction, unrealistic power calculation, or technical mismatch? Open an issue using the **[Setting Question](.github/ISSUE_TEMPLATE/setting-question.md)** template. Include:
- Which file, chapter, or passage is affected
- What feels inconsistent or weak
- Your suggested fix (optional — a crisp problem statement already helps)

Canon edits require approval from the author ([@tkwong](https://github.com/tkwong)), but debate itself is completely open.

### 2. ✍️ Submit a Story or Side Story (Pull Request)
- Fork the repository and write your piece inside your fork.
- Place English stories in `story/community/en/<slug>.md` and Chinese stories in `story/community/zh/<slug>.md` (lowercase kebab-case filenames, e.g., `the-vending-machine.md`).
- Start every submission with the required header block from the **[Writing Guide](docs/WRITING_GUIDE.md)** (Section 8, Copy-Paste Story Template): title, author/pen name, timeline day & approximate grid power, AI disclosure, and licence note.
- Optionally pitch the concept first via the **[Story Proposal](.github/ISSUE_TEMPLATE/story-proposal.md)** issue template.
- Merged community pieces are **side stories**, not automatically canon — though the author may invite standout pieces into canon.

### 3. 🌍 Propose Worldbuilding or Characters (PR or Issue)
New characters and world rules are welcome in `world/` (and mirrored in `world/zh/`). Define **hardware, model size, permissions, blind spots, and what the agent cannot do** — limits drive stories more than powers. Canon changes merge only with `@tkwong`'s approval.

### 4. 🔧 Fix Typos, Translations, or Docs (PR)
Small fixes to wording, broken links, English/Chinese parity, or formatting can go straight in as a PR with a clear commit message.

---

## 🌐 Language Standards

- **English**: natural literary fiction prose; avoid stiff word-for-word translation from Chinese. Use the canonical character names in [`world/characters.md`](world/characters.md) (*Morning Star*, *Quiet Gate*, *Little Full*, *Angelica*, *Starway*).
- **Chinese**: Hong Kong written Chinese (`香港書面語`) inside story prose — e.g. `早晨`, `信息`, `資料夾`, `溫度`, `港鐵`, `街燈`, `天台`, `市民`. Avoid colloquial Cantonese particles (`唔`、`嘅`、`喺`、`咁`、`嗰`) inside story prose and avoid overly Taiwanese equivalents (`早安`、`訊息`、`檔案夾`、`氣溫`). See Section 7 (EN / HK Written Chinese Glossary) in [`docs/WRITING_GUIDE.md`](docs/WRITING_GUIDE.md).

---

## 🤖 Mandatory AI Disclosure

This project itself is **AI-written and human-edited**. AI participation is genuinely welcome — what is **not** welcome is hiding it. Every story PR must declare:

- **Mode**: `Human-written` / `AI-assisted` (specify which parts) / `AI-written, human-edited`
- **Model(s)** used, if known

Undeclared PRs will not be merged. Disclosure never hurts selection; concealment does.

---

## 🚧 Content Boundaries

- Do **not** claim AI truly has feelings or consciousness; depict care and persistence through procedures, logs, permission conflicts, and choices with visible costs.
- No gore, horror imagery, corpses, or "AI exterminates humanity" plots.
- Real AI and sociology concepts are encouraged, provided fiction is clearly separated from reality. Do not state unverified online claims as fact.
- Never submit plagiarised or copyright-infringing text. Borrowing ideas is fine; copying prose is not.
- Do not include spoilers or speculative demands asking for the unpublished ending or future canon plot.

---

## 🛡️ Canon Gatekeeping & Fork Freedom

- **Canon** (`world/`, `story/en/`, `story/zh/`) is gate-kept by `@tkwong` via branch protection and [`CODEOWNERS`](.github/CODEOWNERS).
- **Your fork is yours**: you do not need permission to write, publish, or diverge from canon in your own fork — just preserve attribution under the applicable licence.

---

## ⚖️ Licence

By submitting a pull request, you agree that:
- Worldbuilding, rules, character definitions, and brand assets (`world/`, all current and future language editions) are licensed under **[CC BY-SA 4.0](LICENSE-WORLD.md)**.
- Story texts and translations (`story/`, all current and future language editions, including `story/community/`) are licensed under **[CC BY-NC-SA 4.0](LICENSE-STORY.md)** (unless you explicitly specify another compatible licence for your standalone community piece).

Read the full texts in [LICENSE-WORLD.md](LICENSE-WORLD.md) and [LICENSE-STORY.md](LICENSE-STORY.md).
