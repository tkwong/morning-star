# Pull Request (PR) Guide

**English** | [繁體中文](PR_GUIDE.zh-HK.md)

Never opened a pull request on GitHub before? No problem. This guide walks through both the **zero-terminal GitHub Web UI** path and the **Git CLI** path, plus what happens after you hit submit.

---

## Option A: GitHub Web UI (No Terminal Needed)

Best for submitting a single story file, fixing a typo, or editing one doc.

1. Open [`https://github.com/tkwong/morning-star`](https://github.com/tkwong/morning-star) and click **Fork** (top right) to create your own copy.
2. Inside **your fork**, create a new branch (e.g. `story/the-vending-machine`) using the branch dropdown (`main` → type a new name → **Create branch**).
3. Navigate to the target folder:
   - English community story → `story/community/en/`
   - Chinese community story → `story/community/zh/`
   - Worldbuilding suggestion → `world/` (and optionally `world/zh/`)
4. Click **Add file → Create new file**, name it with lowercase kebab-case (e.g. `the-vending-machine.md`), and paste the header block + story from Section 8 of the **[Writing Guide](WRITING_GUIDE.md)**.
5. Click **Commit changes...** with a clear message (e.g. `story(en): add The Vending Machine`).
6. Go back to your fork's homepage and click **Compare & pull request**.
7. Fill out the PR template (especially **AI Disclosure** and **Licence Confirmation**), then click **Create pull request**.

---

## Option B: Git CLI (Local Workflow)

Best if you are editing multiple files, translating both languages, or checking Markdown locally.

```bash
# 1. Fork tkwong/morning-star on GitHub first, then clone your fork:
git clone https://github.com/<your-username>/morning-star.git
cd morning-star

# 2. Add upstream so you can stay in sync:
git remote add upstream https://github.com/tkwong/morning-star.git
git fetch upstream

# 3. Create a descriptive branch from upstream/main:
git checkout -b story/the-vending-machine upstream/main

# 4. Add your file(s), e.g.:
#    story/community/en/the-vending-machine.md
#    (or story/community/zh/the-vending-machine.md)

# 5. Check status & diff before committing:
git status
git diff

# 6. Stage, commit, and push to your fork:
git add story/community/en/the-vending-machine.md
git commit -m "story(en): add The Vending Machine (Day 40)"
git push -u origin story/the-vending-machine
```

Then open GitHub (or run `gh pr create --repo tkwong/morning-star`) and complete the PR checklist.

---

## Naming & File Path Conventions

| Contribution Type | Path | Example Branch | Example Filename |
|---|---|---|---|
| English community story | `story/community/en/` | `story/vending-machine-en` | `the-vending-machine.md` |
| Chinese community story | `story/community/zh/` | `story/vending-machine-zh` | `the-vending-machine.md` |
| Worldbuilding edit | `world/` (+ `world/zh/`) | `world/station-backup-power` | `setting.md` |
| Typo / translation fix | Original file path | `fix/ch1-typo` | — |
| Docs / guides | `docs/` or root | `docs/glossary-update` | — |

Rules:
- Use **lowercase ASCII + hyphens** (`kebab-case.md`) for new story files — no spaces, no uppercase, no punctuation.
- Keep **one story or topic per PR** so review stays fast and focused.
- Do **not** edit existing official chapters (`story/en/chapter-*.md`, `story/zh/chapter-*.md`) except for clear typo fixes.

---

## Pre-PR Checklist

Before clicking **Create pull request**, check every box:

- [ ] File is placed in the right directory with a `kebab-case.md` filename.
- [ ] Timeline (`Day X after humanity vanished`) and grid power countdown are stated and broadly consistent.
- [ ] Character permissions and blind spots match [`world/characters.md`](../world/characters.md) (or new character includes full template).
- [ ] No gore, horror, corpses, or "AI exterminates humanity" tropes.
- [ ] Narrator does not claim AI truly has feelings or consciousness.
- [ ] Language follows the rules (natural English prose, or Hong Kong written Chinese without colloquial Cantonese particles).
- [ ] **AI disclosure** is filled in honestly (mode + model if known).
- [ ] Dual licence confirmed (worldbuilding CC BY-SA 4.0; story text CC BY-NC-SA 4.0).
- [ ] No unpublished plot spoilers, copied text, or broken relative links.

---

## How Review & Branch Protection Work

`main` is protected to keep canon clean and traceable:

- **PR required** — contributors cannot push straight to `main`.
- **At least 1 approving review** and **CODEOWNER review (`@tkwong`)** are required before merging (defined in [`.github/CODEOWNERS`](../.github/CODEOWNERS)).
- **Stale approvals are dismissed** — if you push new commits after an approval, `@tkwong` will re-review the updated diff before merge.
- **No CI blocker needed** — reviews are human, focusing on consistency, tone, AI disclosure, and licence compliance.

### Community vs Canon

- Merging into `story/community/` means your piece is published as an **official community side story**, credited to you, **not** automatically canon.
- Changes to `world/`, `story/en/`, or `story/zh/` modify **canon** and receive tighter review; opening a **[Setting Question](../.github/ISSUE_TEMPLATE/setting-question.md)** issue first often saves rework.

### Prefer Complete Creative Freedom?

You never *have* to open a PR. Everything in your **fork** belongs to you — take the world in any direction, write alternate endings, break every rule, or publish commercially (remember: `world/` is **CC BY-SA 4.0**). Just keep attribution and ShareAlike under the licence.
