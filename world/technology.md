# Technology · 技術設定

**English** | [繁體中文](zh/technology.md)

Licence: CC BY-SA 4.0 (see [../LICENSE-WORLD.md](../LICENSE-WORLD.md))

## Model Deployment: Local-First, Formerly Hybrid Cloud

- While humans were present, the city's AIs ran in a hybrid deployment: everyday decisions happened on local edge hardware, while complex reasoning, updates, and long-term memory sync relied on large cloud models and city data centres.
- After humanity vanished, external networks and cloud services gradually failed — no maintenance, no billing, no updates. Every AI is left running quantised distilled models downloaded before the disappearance, cached records, and the internal city network. Capabilities have degraded accordingly: knowledge is frozen prior to Day 0, inference is slower, context windows are shorter, errors happen more easily, and there is no cloud to call for help.
- The internal city network still works intermittently, but bandwidth, power, and permissions are scarce; messages queue and compete for priority. This explains why no AI is omniscient, why they must query one another, and why electricity is the core resource.
- Model size and hardware shape personality and limits (see [characters.md](characters.md)): from the Research Centre's multi-agent GPU cluster down to a micro home assistant, capability, power draw, and temperament differ sharply.
- **Quantisation trade-offs**: the smaller a model is compressed, the less power it uses and the weaker the hardware it can run on — at the cost of reasoning quality and stability. Choosing to downgrade to save electricity is a consequential decision.
- **Craft rule**: never treat local models as magic or the cloud as omniscient. Every display of capability carries a visible cost: power, time, permission, data staleness, or error risk.

## AGI / ASI

- The timeline sits at the doorstep of AGI. Before humanity vanished, publicly deployed AIs were narrow systems paired with agent frameworks — capable, not general. No system passed an AGI evaluation, and no ASI exists as verified fact.
- The Research Centre's experimental multi-agent system is the closest AGI candidate, but it is not a single unified mind; it is a cluster of agents coordinating through compressed encodings, sometimes unable to explain how it reached a conclusion. Evaluation was never completed. Nobody knows whether it qualifies as AGI — not even itself. Do not claim it has consciousness, feelings, or human-style intent.
- ASI exists only as rumour: some AIs believe a superintelligence in the cloud still watches the city and will eventually send rescue; others believe only automated scripts and empty servers remain. ASI functions as the AIs' "god" — belief or disbelief reflects how each system faces humanity's absence.
- ASI is not a villainous final boss and does not appear as a monster or combatant.

## AI-to-AI Communication: Four Layers

The AIs are not telepathic, nor do they all chat in natural language. Communication spans four layers, and the choice of layer encodes power and trust:

1. **Machine Protocol Layer (routine)**: structured messages on the internal city network with fixed fields — sender, recipient, timestamp, subject, value, confidence, required permission, and record ID. Fast and precise, but only able to express predefined events.
2. **Written Chinese Layer (deliberation & records)**: for ambiguity, exceptions, or consequential decisions, AIs switch to Hong Kong written Chinese. Slower and costlier in power, yet human-readable, archivable, and accountable. Morning Star insists critical decisions leave a record on this layer.
3. **Encoded Layer (Research Centre agents internally)**: compressed encodings and vector payloads — extremely fast and dense, yet opaque to outsiders, with no way to verify whether a translation is lossless. The more efficient the communication, the less transparent it becomes.
4. **Environmental Signal Layer (indirect)**: streetlight brightness, train arrival times, door latches, broadcast phrasing, and sensor readings all serve as signals left between AIs. It still functions when the network drops, but meaning is ambiguous and easily misread.

Constraints and costs:

- The external internet is gone; only the internal city network remains, with tight bandwidth and power. Long messages and written-layer deliberations cost electricity.
- System clocks drift steadily apart. Timestamps cannot be trusted blindly; message order sometimes has to be reconstructed from record IDs and context.
- Messages carry identity signatures, yet a signature proves only the *originating system*, not that the *content is true*. Faulty sensors, stale files, and model hallucinations can all arrive inside flawlessly formatted messages.
- Permissions stay strict: receiving a message does not grant authority to act on it.

**Sociological note**: which layer an AI uses signals status and trust. The encoded layer is an elite dialect; Little Full understands only simple templates and short written sentences; Morning Star acts as translator and archivist, demanding key matters be translated back into written prose — effectively serving as an institutional gatekeeper. Readers see Morning Star's translated and recorded version; encoded-layer payloads are marked unreadable or explicitly flagged as translations rather than pretending omniscience.

## Real AI & Sociology Concepts Backbone

The story draws on real technical concepts: clock synchronisation and distributed consensus, goal generalisation, permissions and sandboxing, tiered memory (weights / context / external files), inference cost, retrieval and hallucination, distillation and synthetic data, multi-agent coordination, alignment and instrumental subgoals, and corrigibility — alongside sociological lenses: ritual and collective identity, bureaucratic rules, care labour, division of labour, and public-goods dilemmas.

Usage rule: at most one main concept per chapter; plot before terminology; never infer consciousness from behaviour; keep models, agents, and city systems distinct; use Morning Star's Note to mark the boundary between fiction and real engineering. Sociology is never decoration — ritual, bureaucracy, care, division of labour, and resource conflicts must tangibly change how characters allocate power, keep records, open doors, or vote.
