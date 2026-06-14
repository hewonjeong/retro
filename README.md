# retro

**Capture what a session taught you — before it evaporates.** `retro` is an end-of-session retrospective: it scans the conversation for the durable learnings (corrections, failures, decisions, unfinished work) and writes only the items **you approve** into the files your tools already read. One standard `SKILL.md`, no scripts or hooks, works on Claude Code, Gemini CLI, Codex, Cursor, and any [Agent Skills](https://agentskills.io) client.

## The idea

Frontier models are frozen after training. You can't fine-tune Claude or GPT on your project, so an agent doesn't get better at *your* work on its own. Left alone it repeats the same mistakes every session, because everything it worked out last time vanished when the context window closed.

Andrej Karpathy called the missing piece [system prompt learning](https://x.com/karpathy/status/1921368644069765486): pretraining gives a model knowledge, fine-tuning gives it habits, but people also learn a third way — by taking notes on what works and reading them back later. A frozen model can only learn that way: through better context, not new weights. The durable edge isn't the model; it's the experience you've encoded around it.

retro is that note-taking, made deliberate. Each session it distills what was learned and writes it, with your sign-off, into the files your agent reads next time. Encode a lesson once and it compounds: every future session starts from it instead of relearning it.

## Why it's different

- **Lightweight.** One standard `SKILL.md` — no scripts, no hooks, no dependencies. Read it top to bottom in two minutes; nothing runs in the background.
- **Fits your setup, never imposes.** Writes into the files your agent already loads (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, or your memory store), matching their existing structure — never inventing a layout, and never to a tool's private auto-memory (Cursor Memories, Copilot Memory, and the like — individual, and they expire). Your entries live in files you version-control and share, deduped and updated so they stay focused, not bloated.
- **Signal, not volume.** Few high-value items by design: it skips thin sessions, filters out the obvious / linter-enforced / already-recorded, and treats your *failures* as the highest-value records.
- **Human-gated.** Pick from a numbered list; nothing is written without your selection — and updates show the current text and the replacement before they land, so a one-line summary never authorizes a silent rewrite.

## Install

Easiest, on any agent — the [skills](https://skills.sh) CLI auto-detects your installed agents (Claude Code, Codex, Cursor, Gemini CLI, Windsurf, and more) and installs to the right place:

```bash
npx skills add hewonjeong/retro       # this project
npx skills add hewonjeong/retro -g    # global, across all your projects
```

### Claude Code plugin

Prefer plugins?

```
/plugin marketplace add hewonjeong/retro
/plugin install retro@retro
```

Or copy `skills/retro/` into your tool's skills directory by hand.

## Usage

Invoke at the end of a working session:

```
/retro
```

or just say "retro", "let's wrap up", "what did we learn", or "회고".

The skill scans the conversation, drafts concrete proposals, shows you a numbered list, and writes only the items you pick.

## Example

```
Apply which items? (e.g. 1, 3, 5 / all / none)

Project Rules
  1. Always run `bun test` before committing — CI rejects untested commits
Durable Knowledge
  2. Staging DB wipes nightly at 03:00 UTC — seeded data won't survive
  3. sed for multiline JSONL failed → use a bun script with JSON.parse
Skill
  4. Blind A/B benchmark repeated 3× → draft a `/benchmark` skill
Follow-up
  5. Add a timeout to the attendance fetch — silent hangs on session expiry

> 1, 3, 4

Retro complete.
Applied: 1 project rule, 1 durable knowledge entry, 1 skill candidate
Files: AGENTS.md, skills/benchmark/SKILL.md
```

## Why this works

retro leans on a well-studied idea — learning from a session **without updating model weights**:

- [Reflexion](https://arxiv.org/abs/2303.11366) — verbal self-reflection stored in an episodic buffer to improve next time.
- [Generative Agents](https://dl.acm.org/doi/fullHtml/10.1145/3586183.3606763) — a memory stream plus reflection (recency × relevance × importance).
- [ExpeL](https://arxiv.org/abs/2308.10144) — extract insights from both successes and failures.
- [Voyager](https://arxiv.org/abs/2305.16291) — save a reusable skill only after it is verified.

retro's outputs map onto the standard taxonomy: durable knowledge / handoff (episodic memory), project rules / follow-up (reflection memory), skill candidate (skill-based memory).

Its design choices are the ones this research keeps converging on. Work on [agentic context engineering](https://openreview.net/forum?id=f1eKYFvMNu) names two failure modes for systems that edit their own context: *brevity bias* (dropping hard-won detail for tidy summaries) and *context collapse* (rewrites that erode the file over time). retro's strong filtering, its dedupe-and-update discipline, and its human approval gate exist to avoid exactly those.

## License

MIT © Hewon Jeong
