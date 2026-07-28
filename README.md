# research-rigor

A small, single-file [Agent Skill](https://agentskills.io/specification) that raises the quality of AI research tasks by attacking the two things that quietly degrade them: **unverified claims** (hallucination the reader can't detect) and **echo-chamber coverage** (searches that never leave the topic's own vocabulary).

One `SKILL.md`, ~1,000 tokens when loaded, no scripts, no dependencies. It is a discipline, not a pipeline.

## The problem

A wrong claim in code gets caught — the test fails, the app breaks. A wrong claim in research is **silent**: the reader usually cannot verify every statement, so confident guesses pass as facts and quietly lower the value of the whole output. Separately, ordinary research clusters around the query's own keywords, so the findings that live in *other fields' vocabulary* — often the most valuable ones — are never found at all.

## The four rules

| Rule | What it does | When it runs |
|---|---|---|
| **1 · Verify** | No load-bearing claim without a source actually opened this session; unverified statements get inline labels (`[memory]`, `[inference]`, `[assumption]`). Time-sensitive facts (versions, prices, features) are always fetched, never recalled. | Always |
| **2 · Disclose** | Every output states what was searched and what wasn't — including a *tiered language map*: core ecosystems searched natively, uncertain candidates probed cheaply, and unsearched candidates offered back as suggestions the user can trigger. "Found no X" ≠ "X doesn't exist" (often it means "no X in English"). Sub-agents return quotes + URLs, never bare conclusions. | Always |
| **3 · Diverge** | A budgeted (~15%) pass that searches *outside* the topic's vocabulary: abstract the problem, ask "who else has this problem under a different name?", search those fields' jargon. Finds are scored Distance×Value (only D≥3/V≥3 counts), every pass emits an auditable map, and retries are bounded to two rounds — a **dry map is a valid result**; a padded find is a violation. | Exploratory research only, or on request |
| **4 · Escalate** | Parallel sub-agents must earn their tokens: contested claim → adversarial verifiers *for that claim only*; rich source → go deeper, not wider; coverage gap → one targeted gatherer; high-stakes conclusion → one fresh-context reviewer (the author's own review inherits the author's biases). Depth beats breadth on ties; two spends that change no conclusion → stop. | Only when a signal fires |

## Cost profile

| Task type | Overhead | What runs |
|---|---|---|
| Quick lookup / narrow comparison | ~5–10% | Verify + Disclose |
| Exploratory research project | ~20–35% | All four rules |

The always-on cost is only the skill's description in the agent's skill list (~70 tokens). The body loads on research-shaped tasks only.

## Install

**Claude Code (personal, all projects):**

```bash
mkdir -p ~/.claude/skills/research-rigor && cp SKILL.md ~/.claude/skills/research-rigor/
```

**Claude Code (single project):** copy to `.claude/skills/research-rigor/SKILL.md` in the repo.

**Other agents:** the file follows the open [Agent Skills](https://agentskills.io/specification) format (`SKILL.md` with `name` + `description` frontmatter); any compatible host (Codex, Gemini CLI, Cursor, etc.) can load it as-is.

## Prior art, and what's actually different

Citation discipline for AI research is **not** a new idea — credit where due:

- [obra/superpowers](https://github.com/obra/superpowers) — `verification-before-completion` ("evidence before claims"), aimed at coding-task completion.
- [199-biotechnologies/claude-deep-research-skill](https://deepwiki.com/199-biotechnologies/claude-deep-research-skill/4.3-anti-hallucination-protocol) — a thorough citation-enforcement protocol (per-claim citations, fabrication-pattern detection, DOI/URL verification).
- [daymade/claude-code-skills · deep-research](https://github.com/daymade/claude-code-skills/blob/main/deep-research/SKILL.md) — a 7-phase lead-agent + sub-agent research pipeline with source-quality gates.
- [Aedelon/claude-code-blueprint · anti-hallucination](https://github.com/Aedelon/claude-code-blueprint) — verification routing by claim type, a confidence taxonomy, and a pre-response self-check.
- [assafkip/research-mode](https://github.com/assafkip/research-mode) — a toggleable anti-hallucination mode: epistemic humility, source attribution, and evidence-first (quote-before-interpretation) responses.
- [BASHCAT's skill-design writeup](https://hackmd.io/@BASHCAT/H1NX3dcTZl) (Traditional Chinese) — the fresh-context final-review practice: the author of a piece of work is biased toward it and cannot see its own hallucinations; an independent subagent "consistently catches problems the main conversation completely missed".
- [laolaoshiren/claude-code-skills-zh](https://github.com/laolaoshiren/claude-code-skills-zh) (Chinese) — editing skills built on phase separation: "先锁定事实再处理语气" (lock facts first, then handle tone) and propose-confirm-execute workflows that keep rewriting from silently mutating facts.
- Russian-community skill guides ([Habr](https://habr.com/ru/articles/1011524/), [vc.ru](https://vc.ru/ai/2804382-claude-skills-gajd-po-skill-md-deep-research-i-instrumentam)) — the explicit gap-marker practice: write "[NEEDS CLARIFICATION]" instead of guessing when input data is insufficient.

Rules 1–2 of this skill are a deliberately lean restatement of that shared ground — and deliberately absorb its best lightweight mechanisms with credit: claim-adjacent citations and the vague-attribution ban (199-biotechnologies), verification routing by claim type and the pre-flight self-check (Aedelon), source-type tags (daymade), quote-before-interpretation (research-mode), fact-locking before narrative (Chinese editing skills), explicit gap markers (Russian community practice), and source-independence for corroboration. The infrastructure-heavy parts — DOI-resolution APIs, source-percentage quotas, authority scores, a mandatory counter-review phase — are intentionally left to those projects; they compose with this skill rather than compete with it. What was — at time of writing — absent from the closest comparable projects, and is the actual contribution here:

1. **Scored, bounded divergent exploration** (Rule 3): a method for finding value *outside* the topic's keyword neighborhood, with an audit map and an honest dry-exit instead of an unbounded "search until significant" loop.
2. **Signal-driven escalation** (Rule 4): parallelism as a per-need tool with named reasons and a marginal-value governor — where existing pipelines make fan-out the default architecture.
3. **Smallness**: one file that gates every expensive behavior, versus multi-phase frameworks.

If you need heavyweight citation forensics (DOI resolution, bibliography validation), use the 199-biotechnologies protocol — or both; they compose.

## Honest limitations

- **Instructions, not enforcement.** This shapes model behavior; it cannot guarantee it. There is no external gate — by design, since research verification (doing the fetch) is itself a model behavior.
- **Self-scored rubric.** D/V scores are model judgment against anchored definitions, not measurements. The map exists precisely so a lazy or inflated pass is visible to the reader.
- **Correlated blind spots.** Parallel verifiers share training data and can agree in error; an actually-opened source always outranks agreeing agents.
- **Divergence variance.** Some topics have no valuable far-field neighbors. The bounded loop and dry-map exit make that outcome cheap and explicit instead of hidden.

## License

[MIT](LICENSE)
