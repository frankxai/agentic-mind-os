# Agentic Mind OS

**A local-first second brain and self-intelligence operating system for students, creators, founders, and lifelong learners.**

Agentic Mind OS is the lived personal layer of Mind Intelligence Systems. It turns daily reflection, source ingestion, and pattern recognition into a compounding personal canon powered by specialized agents and reusable skills.

## How It Works (Deep Architecture)

The system is built around a structured vault with 8 core folders that mirror human cognitive processes:

1. **00_Start_Here.md** — Onboarding, orientation, and the living map of your mind.
2. **01_Daily** — Morning capture, attention logging, quick reflections (wired to Attention module).
3. **02_Sources** — Ingestion and distillation of books, papers, conversations (wired to Learning + Memory).
4. **03_Concepts** — Atomic ideas and definitions (Belief + Identity).
5. **04_Patterns** — Recurring structures and insights (Metacognition + Decision-Making).
6. **05_Learning** — Active recall, spaced repetition, skill-building (Learning module).
7. **06_Projects** — Active work tied to goals and motivation.
8. **07_Identity** — Long-term self-narrative, values, and canon (Identity + Memory).
9. **08_Reviews** — Weekly/monthly synthesis and pruning (Metacognition + Behavior).

**Daily Flow**:
- Morning: 01_Daily + mind-cartographer.agent (Attention).
- Throughout day: Source ingestion → 02_Sources + source-distillation skill.
- Evening: 08_Reviews + pattern-analyst.agent.
- Weekly: memory-governor.agent + personal-canon-builder skill.

**Agent Interaction**:
Agents are modular, grounded in `models/human-mind/*.md`. Example prompt:
"Using the Memory and Metacognition modules from the human mind model, review this week's notes in 04_Patterns and 07_Identity. Identify 3 new beliefs forming and suggest updates to the personal canon."

All agents output structured JSON following schemas in the repo.

## Competitor Comparison

| Aspect                  | Agentic Mind OS                          | Obsidian                          | Roam Research                     | Notion AI                         | Mem                               |
|-------------------------|------------------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|-----------------------------------|
| **Core Philosophy**    | Agentic + cognitive model grounded      | Local graph + plugins            | Outliner + bidirectional links   | All-in-one workspace + AI        | AI-first memory                   |
| **Agent/Skill System** | First-class modular agents + SKILL.md packs | Community plugins (no standard) | Limited scripting                | Basic AI blocks                  | Strong AI but black-box           |
| **Human Mind Grounding**| Explicit 12-module model (attention, memory, etc.) | None                             | None                             | None                             | Implicit                          |
| **Research Integration**| Native packs + evidence tables          | Manual via plugins               | Basic                            | Databases + AI                   | Limited                           |
| **Reproducibility**    | Built-in schemas + prereg templates     | None                             | None                             | None                             | None                              |
| **Community**          | Shared packs, cohorts, Starlight Pro   | Strong plugin ecosystem          | Smaller community                | Large but generic                | Growing but closed                |
| **Local-First**        | True (Git + Markdown)                   | Excellent                        | Good                             | Hybrid                           | Hybrid                            |

Agentic Mind OS wins on structured agentic depth, cognitive grounding, and research-to-personal bridge.

## Agent Packs, Skill Packs & Workflows

**Agent Packs** (ready-to-use):
- `agents/mind-cartographer.agent.md` — Daily attention mapping.
- `agents/learning-architect.agent.md` — Learning path design.
- `agents/memory-governor.agent.md` — Canon maintenance.
- `agents/pattern-analyst.agent.md` — Insight extraction.

**Skill Packs** (reusable SKILL.md):
- `skills/daily-mind-capture/SKILL.md`
- `skills/weekly-review/SKILL.md`
- `skills/source-distillation/SKILL.md`
- `skills/active-recall-generator/SKILL.md`
- `skills/personal-canon-builder/SKILL.md`

**Research & Community Workflows**:
- `workflows/daily-capture.md` — Personal to research bridge.
- `workflows/weekly-review.md` — Metacognition loop.
- `workflows/source-to-canon.md` — Learning to identity.

Community members can fork packs, contribute new agents/skills via PRs to the awesome list, or join Starlight Pro cohorts for guided implementation.

## Schemas & Extensibility

- `schemas/note.schema.json`
- `schemas/pattern.schema.json`
- `schemas/review.schema.json`

Fully extensible. Add new agents or skills following the contract in `AGENTS.md`.

## Usefulness for Community & Research

- **Students/Creators**: Accelerates learning and output.
- **Researchers**: Personal canon feeds into literature review and claim graphs.
- **Community**: Shared packs create network effects. Anyone can contribute via the awesome list or by forking workflows.

See `AGENTS.md`, `HERMES.md`, `mindpack.yaml`, `vault-template/`, and the world-class interactive experience for the full living demo.

**Launch the Experience**: https://github.com/frankxai/mind-intelligence-systems/blob/main/experiences/world-class-brain-experience.html

All repos are on main with this level of depth.