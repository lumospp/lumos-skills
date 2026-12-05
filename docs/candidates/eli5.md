# ELI5 — upstream candidate and evolution notes

- Status: candidate / not yet a published Lumos Skill
- Recorded: 2026-12-05
- Upstream: [ELI5 SKILL.md](https://github.com/anthropics/claude-plugins-community/blob/main/eli5/skills/eli5/SKILL.md)
- Plugin metadata: [plugin.json](https://github.com/anthropics/claude-plugins-community/blob/main/eli5/.claude-plugin/plugin.json)
- Author per metadata: Thariq Shihipar
- Upstream plugin version: 1.0.0
- Observed SKILL.md Git blob SHA: `ff6b33c9b3277c493e03e47fad327c6ad318e1d5` (blob, not commit)
- License: plugin metadata declares MIT; repository-root LICENSE is Apache-2.0; no eli5/LICENSE found. Resolve applicable terms and notices before redistributing or adapting upstream source.
- This note links to the upstream implementation; it does not redistribute it.

## Why keep it

ELI5 makes explanations accessible to someone without prior knowledge, using a visual-first HTML artifact with little text. It complements Feynman-style explanation, but is not itself a complete Feynman learning loop: the learner still needs to retrieve, explain, apply and correct their understanding.

Potential recurring uses: ordinary people's AI literacy, technical onboarding, robotics/product explanations for non-engineers, architecture communication, personal learning, and explaining difficult ideas to family members.

## Try the upstream behavior first

- Claude Code: use the installed plugin's /eli5 command as supported by the client.
- Codex / other agents: ask “用 ELI5 的方式解释 X”; for reproducible upstream behavior, ask the agent to read the linked SKILL.md first. A natural-language request alone is not proof of loading a Skill.
- Prefer a visual explanation when it reduces actual comprehension cost; plain text may be sufficient for simple ideas. Do not invent facts to fit a metaphor.

## Candidate Lumos evolution (hypotheses, not requirements)

Goal: reduce the learner's cognitive burden without damaging the causal model.

Possible complementary abilities:
- First principles: isolate the core mechanism and the problem it solves.
- Learning by connection: map new knowledge onto a genuinely familiar experience; distinguish the mapping from the literal mechanism.
- Visual reasoning: show relationships, processes or interactions only when they add information.
- Analogy boundary / counterexample: show where the analogy stops working and correct the most likely misconception.
- Feynman-style retrieval and transfer: invite the learner to explain it back, predict an outcome or apply it to a new case, when appropriate.
- Evidence discipline: use research or evidence-audit for important factual uncertainty; a clear picture is not evidence.
- Reality feedback: use reader comprehension, actual task completion and recurring confusion to determine what to change.

Compose with existing [thinking-router](../../thinking-router/SKILL.md), [progressive-elaboration](../../progressive-elaboration/SKILL.md), [research](../../research/SKILL.md) and [evidence-audit](../../evidence-audit/SKILL.md) only when needed. Do not mechanically stack every model or conflate understanding with decision-making.

## Lightweight validation before promotion

Try real cases across AI literacy (e.g. AI hallucination or RAG), engineering communication (e.g. robot localization), and personal learning (a genuinely unfamiliar concept). Compare plain explanation with upstream ELI5, then try a targeted improvement only if the baseline reveals a problem.

Record the audience, topic, explanation format, misconception or friction, and observed comprehension/transfer feedback. If available, ask the reader to restate the mechanism or complete a realistic task without help. These are proposed tests, not completed experiments.

Promote to a platform-neutral canonical Skill only when repeated use demonstrates added value and the upstream licensing/provenance questions are resolved. Keep original reference, modifications and validation separate; do not add a marketplace entry yet.
