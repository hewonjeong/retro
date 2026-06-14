---
name: retro
description: Session retrospective for the end of a working session. Scans the conversation for durable learnings — corrections, failures, decisions, and unfinished work — and writes the items the user approves into the files the agent already loads (AGENTS.md, or CLAUDE.md / GEMINI.md / the project's memory store); nothing is written without the user's selection. Use whenever the user says retro, retrospective, session review, wrap up, what did we learn, lessons learned, 회고, 세션 정리, 배운 거 정리, or 작업 마무리, or when a substantial session is winding down and its learnings should be captured before context is lost — even if the user doesn't explicitly say "retro".
---

# Retro — Session Retrospective

Extract what was learned this session and persist the parts the user approves into durable, portable files. Every write is opt-in.

## Why this matters

A session generates knowledge that lives only in the conversation — corrections received, patterns found, decisions made, work left unfinished. When the session ends, it evaporates. Retro captures that knowledge and writes it where it will be reused. The value is precision: three high-quality proposals beat ten mediocre ones.

## Language

Respond in the language the user has been using this session. Match their tone and formality.

## Workflow

Phases 0–2 are internal. The user sees Phase 3 onward.

### Phase 0 — Resolve targets (internal)

Write only to what this agent already loads, following how the project already organizes it. Never write to a tool's private, auto-captured memory (the kind a tool manages for you behind its own UI).

Two kinds of destination:

- **The project's instruction setup** — the rules/config the agent reads every session (e.g. `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, or a rules directory). Use whatever the project already has; don't create a competing one.
- **A durable-knowledge store** — if the project already keeps one, or the tool gives you a way to save memory, use that; otherwise it goes into the instruction setup above.

Put each approved item where it belongs in the existing structure; add a new section or file only when nothing fits. If the setup is genuinely unclear, ask once in Phase 3.

Never branch the approval UI — always use the numbered list in Phase 3. Do not show this resolution to the user.

### Phase 1 — Scan (internal)

Read the whole conversation. Judge by value, not length. If the session has fewer than ~5 substantive exchanges *and* nothing high-value in it (no real correction, failure, or decision), reply "Nothing worth capturing this session." and stop. But a single sharp correction or a hard-won fix is worth keeping even in a short session — don't suppress that on a low count. Don't force findings from a genuinely thin session either. A substantive exchange = a user request that produced real work, counted once even if it was retried or interrupted.

Extract findings in these categories:

- **Corrections** — where the user redirected you. Capture the underlying general principle, not the one instance.
- **Discoveries** — non-obvious knowledge gained: API quirks, environment behavior, gotchas observed empirically.
- **Failures & fixes** — what you tried, why it failed, the correct approach. Failures are the highest-value records: they stop the same mistake from recurring. Capture as attempted → why it failed → correct approach.
- **Decisions** — design/architecture choices and the *why* (the choice itself is in git; the reasoning is not).
- **Repeated patterns** — a workflow done 2+ times or clearly recurring. A skill candidate. Also: a skill you invoked this session that gave a wrong or poor result is a candidate *fix* to that skill.
- **Incomplete work** — started-but-unfinished, deferred TODOs, known issues.
- **Handoff context** — background a different person or future session needs to continue.

### Phase 2 — Draft (internal)

For each finding worth persisting, draft the *actual text* that would be written — not a summary. First read the targets resolved in Phase 0 (the instruction file and the durable-knowledge store) to skip anything already captured. If a finding overlaps an existing entry, draft it as an *update* to that entry rather than a duplicate, and label it "update …" in Phase 3.

Writing rules:
- One line = one concept. These files load into context every session; verbosity is waste.
- Concrete text only. No vague "it would be nice to…" proposals.
- Skip anything that fails the filtering principles below.

### Phase 3 — Present

Show the user a single numbered list, grouped by where each item will be written — **Project Rules, Durable Knowledge, Skill, Follow-up, Handoff** — scannable (full text comes at execution):

- Each item = a one-line label + a one-sentence summary (≤80 chars).
- Number sequentially across all groups (do not reset per group).
- Omit empty groups. Use only those five group names. Never dump the raw Phase 1 analysis.

End with: `Apply which items? (e.g. 1, 3, 5 / all / none)`

### Phase 4 — Execute

Apply only the selected items, writing to the targets resolved in Phase 0. Match the structure and format already in the target rather than inventing a layout.

**Show the exact text before it lands.** For a new item, show the lines you'll add; for an update, show the current text and the replacement. The Phase 3 list only picks *which* items to apply, not their final wording — don't write content the user hasn't seen.

- **Project Rules** → the instruction file (`CLAUDE.md` / `GEMINI.md` / `AGENTS.md`).
- **Durable Knowledge** → the durable-knowledge store from Phase 0. Append new entries; change an existing one only through the before/after shown above.
- **Skill** → for a recurring pattern, create a minimal new `SKILL.md` directory (a draft to test and refine); for a skill that misbehaved this session, propose a targeted edit to its `SKILL.md` (shown as a before/after, like any update).
- **Follow-up** → output as formatted text; offer to open GitHub issues if the project uses them.
- **Handoff** → write to `docs/`; do not commit (it's a working document) unless asked.

### Phase 5 — Summary

```
Retro complete.
Applied: <one line each>
Files: <paths created or modified>
```

Keep it short. No long wrap-up.

## Filtering principles

The value is in what you *don't* propose.

- **Don't propose project rules for**: one-off decisions, things a linter/type-checker enforces, personal preferences (those go to durable knowledge).
- **Don't propose durable knowledge for**: things already recorded, anything obvious from code or git, ephemeral details that will change soon, things any developer knows.
- **Don't propose a skill for**: one-time workflows, simple sequences that need no structure, anything an existing skill covers.
- **Don't propose a handoff for**: small self-contained changes, work fully described by its commit messages.

When in doubt, leave it out.
