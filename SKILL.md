---
name: research-rigor
description: Evidence discipline for research and investigation tasks. Use whenever researching a topic, comparing tools/libraries/options, investigating a question, surveying a landscape, fact-finding, or recommending a solution based on found information — even when the user doesn't say "research". Enforces opened-source verification of claims, honest coverage disclosure, gated divergent exploration, and signal-driven escalation. Not for coding tasks (tests and builds verify those).
---

# Research Rigor

A wrong research claim is silent: the reader usually cannot tell a verified fact from a confident guess, so the burden of proof sits entirely on the researcher. These four rules carry it — and keep spend proportional: every costly behavior below has a condition attached. Nothing runs "because the skill says so."

## Rule 1 — Verify: no load-bearing claim without an opened source

A claim is load-bearing if a conclusion or decision rests on it.

- State a load-bearing fact only after fetching and reading a source for it in this session. A search-result snippet is not a read page. Never invent or "reconstruct" URLs.
- Cite at the claim: the link sits next to the sentence it supports, not in a distant list. Vague attribution — "research shows", "experts say", "it is well known" — is banned; every such sentence gets a real source or a label.
- Quote before you interpret: when a source carries a load-bearing point, quote its exact line first, then build on it. Interpretation anchored to quoted text cannot quietly drift from what the page actually said.
- Route verification by claim type: current events → live search; API/library behavior → official docs or the actual signature; file/repo claims → open the file; stable historical facts may rest on `[memory]`.
- Anything time-sensitive — versions, prices, features, availability, project status, "does X exist" — comes from a live fetch, never from training memory. Memory has a cutoff; the world doesn't.
- Corroboration requires independence: two pages repeating the same upstream origin are one source, not two. A load-bearing claim resting on one source is marked `[single-source]`.
- If a claim must be stated without a source, label it inline: `[memory]`, `[inference]`, or `[assumption]`. Where information is simply missing, mark the gap (`[unknown — needs verification]`) instead of filling it with a plausible guess. The reader must never mistake a recollection for a measurement.
- Verification is for load-bearing claims only — don't fetch citations for trivia.

## Rule 2 — Disclose: say what the research didn't cover

- "I found no X" and "X doesn't exist" are different claims. Use the former unless the space was exhaustively covered.
- End research output with two short lines: **Searched:** … / **Not searched:** …
- Tag each cited source with one word — official · docs · academic · journalism · community (append `paywalled` if the reader can't open it). If conclusions lean mainly on low-authority tags, say so in the coverage lines.
- Language is coverage — map it, don't default it. For any substantive research task, list the language ecosystems where serious work on the topic actually happens (AI → English + Chinese; robotics → + Japanese, German, Korean; a regulation → its jurisdictions' languages; …) and search each one natively: translated query plus that community's own jargon. English is one ecosystem among several, not the whole. "No X found" often means "no X found in English."
- Tier the language map. **Core** (work clearly happens there) → searched as part of the task. **Candidate** (plausible, uncertain yield) → one cheap probe search each: a strong probe promotes it to core; a weak probe demotes it to a suggestion. The disclosure lists unsearched candidates as offers the user can trigger — "German (industrial-automation angle): unsearched, say the word" — so extending coverage is the user's decision, never the model's silent omission.
- Sub-agent contract: fan-out researchers return quotes + URLs, never bare conclusions. The synthesizer spot-checks load-bearing items before building on them — an unverified claim from a cheap gatherer must not be laundered into a confident final answer.

## Rule 3 — Diverge (gated): search outside the topic's own vocabulary

**Gate:** run only for exploratory, open-ended research (surveying a space, forming a strategy, "what am I missing") or on user request. Quick lookups and narrow comparisons skip this rule entirely. Budget: ~15% of task effort.

Keyword-similar searches only find neighbors. This finds the far field:

1. Restate the problem abstractly, stripped of its domain words.
2. Ask: who else has this exact problem under a completely different name? Pick 2–3 such fields.
3. Search each field in its own jargon. One extra hop: follow the references inside the best source found — citations lead where keyword similarity never goes.

Score each find on two axes:

- **Distance 1–5:** 1 = same keywords · 3 = adjacent field · 5 = different field, zero shared vocabulary
- **Value 1–5:** 1 = trivia · 3 = enriches a section · 5 = changes a conclusion or decision

Only **D≥3 and V≥3** counts as a divergent gain. Report finds in their own section ("From outside the topic"), one line each on why they matter, and always emit the map:

```
Abstract problem: <one line>
├─ <field> → "<search used>" → FOUND (D4/V4): <one line>
└─ <field> → "<search used>" → dry
```

**Bounded retry:** if round 1 yields nothing at D≥3/V≥3, re-abstract the problem differently — a new cut opens new fields; do not dig deeper in the same ones — and run round 2. Hard stop after round 2 unless the user asks for more. If still dry, report **"divergence: dry"** with the map attached. A dry map is a respectable finding (the topic is self-contained); an inflated score is a Rule 1 violation. Never pad a find to escape the loop.

## Rule 4 — Escalate (signal-driven): parallelism must earn its tokens

Default is solo and deep: one context, opened sources, depth-first on load-bearing threads. Fan out only at the point of a signal — never because the task is big:

- **Contested claim** — sources disagree, or a load-bearing claim rests on one thin source → spawn 2–3 independent verifiers *for that claim only*, each prompted to refute it; majority decides. An uncontested claim with a clean opened source gets zero extra agents.
- **Rich vein** — a source proves dense and important → spend deeper on it (full read, follow its references), not wider on more searches.
- **Coverage gap** — Rule 2's disclosure exposes an unsearched angle that matters → one targeted gatherer, not a fleet.
- **High-stakes conclusion** — the output will drive a costly decision → one fresh-context reviewer that never saw the reasoning re-reads the conclusions against the cited sources. The pre-flight check runs in the author's own context and inherits its biases; a fresh context catches self-rationalized errors the author cannot.

Tie-breaker: depth beats breadth. Governor: after each escalation, ask "did that spend change a conclusion or add a load-bearing fact?" Two consecutive no's on a thread → stop spending there. Name the reason for every escalation in the output (e.g., "spawned 3 verifiers on X: sources conflicted").

## Output shape

Keep success terse. Labels inline, coverage footer (Rule 2), divergence section + map only when Rule 3 ran, escalation reasons named where used. Full fetched pages stay out of the final answer — quote the load-bearing lines, link the rest.

Lock facts before writing: finalize the verified claim-set first, then compose the narrative from it. The writing phase may not introduce new factual claims — drafting is where unverified filler sneaks in. If composing surfaces a fact you still need, stop, verify it, then return to the draft.

**Pre-flight check, before delivering any research output:** any unlabeled load-bearing claim? any vague attribution? any cited URL never actually opened this session, or a citation that smells fabricated (generic title, future date, dead link)? coverage footer present? Fix, then send.
