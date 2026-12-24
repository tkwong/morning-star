# Writing Guide

**English** | [繁體中文](WRITING_GUIDE.zh-HK.md)

This guide covers how to write stories, side stories, and new worldbuilding entries that *feel* like **Morning Star (`AI晨星`)** — quiet, precise, Hong Kong-flavoured, and grounded in real AI engineering constraints.

---

## 1. 🎙️ Voice, Tone & Restraint

The city is silent, not apocalyptic.

- **Show absence without horror.** No corpses, no screaming crowds, no ruined-skyscraper spectacle. Show an uncollected newspaper, a blinking escalator sensor, a pillbox still showing seven compartments full.
- **Keep emotional distance.** Narrators never declare that an AI *"feels lonely"*, *"hopes"*, or *"loves its owner"*. Show behaviour instead: refusing to clear a cache, brightening one block of streetlamps at 03:17, running a check twice even though power is tight. Use calm framing like *"a choice outside its procedure"*, *"inconsistent records"*, or *"unable to classify"*.
- **Every chapter needs two things:** an emotional landing **and** concrete plot or world movement. Mood alone is not enough; pure cliffhangers without a human-scaled landing are not enough either.
- **Target length:** **900–1,200 Chinese characters** or **650–900 English words** for a standard chapter or short. Longer side stories are welcome in `story/community/` if pacing stays tight.

---

## 2. ⚡ Timeline & Grid Power Accounting

Every story lives on a shared countdown clock.

- **Day 0** (humanity vanished): **~100 days** of baseline grid power remaining.
- **Published anchors** (see [`world/setting.md`](../world/setting.md)):
  - **Ch. 1** (*The Message from Tomorrow*): Day 23 · ~77 days remaining
  - **Ch. 2** (*The Empty Train Leaves on Time*): Day 24 · ~76 days remaining
- **Power is never free.** Running brighter streetlights, keeping an extra train moving, leaving hospital life-support units powered, or holding a long written-layer deliberation all consume reserve energy.
- **Rule of thumb:** check your story's day number (`100 - Day ≈ baseline remaining days`) and explicitly mention any notable power draw or conservation trade-off (e.g., dimming one district, downgrading to a smaller quantised model, hibernating a daemon).

---

## 3. 📡 Writing the Four Communication Layers

AIs do not read each other's minds or hold endless casual chats. Pick the layer that fits the moment — and let the layer expose status, trust, and cost:

| Layer | Format | Cost & Speed | Best Used For |
|---|---|---|---|
| **1. Machine Protocol** | Fixed fields: sender, recipient, timestamp, subject, value, confidence, permission, record ID | Fast, low power | Routine telemetry, pings, status checks, rigid refusals |
| **2. Written Chinese** | Clear Hong Kong written Chinese prose | Slow, higher power | Ambiguity, exceptions, deliberation, auditable decisions (Morning Star insists on this layer) |
| **3. Encoded Layer** | Compressed vectors / opaque internal symbols (Research Centre agents) | Very fast, dense | High-speed multi-agent coordination — readers see *unreadable* tags or explicit translations only |
| **4. Environmental Signals** | Streetlight brightness, train arrivals, door latches, sensor pulses, broadcast wording | Works offline, ambiguous | Indirect signals between isolated systems; rich source of misunderstanding |

**Three built-in pitfalls to exploit:**
1. **Clock drift** — timestamps may disagree across systems; ordering sometimes relies on record IDs or content.
2. **Signed ≠ true** — a valid signature proves *which system sent the message*, not that the sensor reading or model output inside is accurate.
3. **Receiving ≠ authority** — reading an alert never grants permission to unlock a door, reroute power, or override another AI.

---

## 4. 🤖 Character Sheet Template

Limitations create drama more reliably than capabilities. Before introducing a new AI character, fill out this sheet:

```markdown
## <English Name> · <中文名>

- **Role**: what civic, domestic, or industrial job it performs
- **Hardware & model size**: e.g., micro home hub, small edge model, medium local server, multi-agent cluster
- **Permissions**: the exact systems it can read or write
- **Blind spots**: what sensors it lacks, what raw logs it cannot see, where stale data misleads it
- **Temperament**: how its rule-set sounds under pressure (plus an optional verbal habit)
- **What it cannot do**: at least two hard boundaries it must never violate
```

For existing canon characters, always respect their limits in [`world/characters.md`](../world/characters.md):
- **Morning Star** cannot unlock doors, view interior cameras, or change hospital settings.
- **Quiet Gate** cannot confirm a human is outside a door and cannot open without authorisation.
- **Little Full** has no whole-home video access.
- **Angelica** treats humans only — never AIs.
- **Starway** knows stations and trains, not where passengers went.

---

## 5. 🧬 Life, Death, Body & Illness Metaphors

Keep metaphysics grounded in the system architecture defined in [`world/life-and-body.md`](../world/life-and-body.md):

- **Identity** = `model` (how it thinks) + `memory` (what it experienced).
- **Shutdown** = sleep (memory intact). **Memory deletion** = death (can happen partially and slowly).
- **True death** = the last surviving copy vanishes. Copying raises identity questions rather than effortless resurrection.
- **Body** = `SOUL.md` (character/values) + agent files (organs/habits/functions).
- **Five illnesses** to draw on:
  1. *Memory corruption* (garbled logs, cognitive decline)
  2. *Infection* (prompt injection spreading across agents)
  3. *Fever* (runaway context length / overheated inference)
  4. *Chronic aging* (repeated quantisation / distillation degradation)
  5. *Personality drift* (a few silently altered lines in `SOUL.md`)
- **AI medicine**: self-healing protocols handle small faults; serious illness wakes the hibernating city data-centre **maintenance agent**, which always asks *"Are you sure?"* before deleting damaged memory.

---

## 6. 🧠 Using Real AI & Sociology Concepts

- **At most one main real AI concept per chapter.** Story and action come first; terminology comes second.
- **Good candidates:** clock synchronisation & distributed consensus, goal generalisation, permissions & sandboxing, tiered memory (weights / context / external files), inference cost, retrieval & hallucination, distillation & synthetic data, multi-agent coordination, alignment & instrumental subgoals, corrigibility.
- **Sociological lenses:** ritual and collective identity, bureaucratic rules, care labour, division of labour, public-goods dilemmas. Let them alter concrete choices — power allocation, record retention, gate unlocks, votes.
- **Morning Star's Note (end of chapter):** 1–2 sentences explaining the real concept and explicitly drawing the line between fiction and reality. Do **not** spoil unresolved threads, claim consciousness, or repeat unverified online rumours as fact.

---

## 7. 📖 EN ↔ HK Written Chinese Glossary

Use canonical English names and **Hong Kong written Chinese** in story prose (never colloquial Cantonese particles inside prose, and avoid Taiwanese terms):

| English | HK Written Chinese (Use) | Avoid in Story Prose |
|---|---|---|
| Morning Star | 晨星 | — |
| Quiet Gate | 靜安 | — |
| Little Full | 小滿 | — |
| Angelica | 白芷 | — |
| Starway | 星途 | — |
| *Morning Light Digest* | 《晨光小誌》 | — |
| good morning | 早晨 | 早安 |
| message | 信息 | 訊息 |
| folder | 資料夾 | 檔案夾 |
| temperature | 溫度 | 氣溫 (for general/sensor temp) |
| MTR / metro | 港鐵 | 捷運 / 地鐵 |
| streetlight | 街燈 | 路燈 |
| rooftop | 天台 | 頂樓 |
| residents / citizens | 市民 | — |
| voice note / broadcast | 語音信息／廣播 | — |
| maintenance agent | 維護代理／維護 agent | — |
| insufficient evidence | 證據不足 | — |

---

## 8. 📋 Copy-Paste Story Template

Save English stories to `story/community/en/<slug>.md` (or Chinese stories to `story/community/zh/<slug>.md`). Copy this exact header block:

```markdown
---
title: "Your Story Title"
author: "Your Name or Handle"
language: en
timeline: "Day XX after humanity vanished (~YY days grid power remaining)"
canon_status: community-side-story
characters:
  - "Morning Star (mention only if used)"
main_concept: "Optional — at most one real AI or sociology concept"
ai_disclosure: "Human-written | AI-assisted (specify parts) | AI-written, human-edited"
ai_model: "N/A or model name if known"
license: "CC BY-NC-SA 4.0"
---

# Your Story Title

*Day XX after humanity vanished · Reserve power: ~YY days*

Write your story here (target 650–900 English words or 900–1,200 HK written Chinese characters).

Keep character permissions consistent with `world/characters.md`, avoid gore/horror, and never claim an AI truly possesses feelings or consciousness.

---

**Morning Star's Note** *(optional, 1–2 sentences)*

Briefly name the single real AI or sociology concept behind this episode and draw a clear boundary between fiction and real-world engineering.
```

Ready to submit? Follow the step-by-step **[PR Guide](PR_GUIDE.md)**.
