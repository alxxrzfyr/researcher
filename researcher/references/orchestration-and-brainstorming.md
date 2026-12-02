# Orchestration and brainstorming

Read on **Explore** or **Deep** runs when splitting work across tracks, merging returns, brainstorming grounded options, or running a Layer-2 semantic audit. For source quality, freshness/prominence triage, statistical comparability, conflicts, and the four failure modes, read [source and evidence checks](source-and-evidence-checks.md).

## Execution table

| Stage | Explore | Deep |
|---|---|---|
| 1. Recon | 1 fast search on unfamiliar topics | same |
| 2. Fan-out | 2-3 orthogonal lenses | 3-5 tracks (2-3 on slower reasoning models) |
| 3. Budget | 4-6 steps/track | 8-12 steps/track |
| 4. Merge | streaming ledger + origin dedupe | same |
| 5. Refine | max 1 gap-directed follow-up round | same |
| 6. Verify | Layer 1 (`verify-citations.mjs`) | Layer 1 + Layer 2 (when decision-critical/data-heavy) |
| 7. Deliver | BLUF + Ground + Options + Stress-test + `Unresolved` + Next branches | BLUF + sections + `Unresolved` (+ optional artifact) |

## 1. Recon, fan-out, and modality routing

- **Clarify only genuine ambiguity:** Ask one question only if a missing population, comparator, geography, or timeframe flips the answer with no safe default; include your default in the question. Otherwise state a 1-line assumption and start.
- **Recon first (unfamiliar domains only):** Run 1-2 quick queries to capture real vocabulary, identifiers, governing custodians, and 3-6 prominent sources before splitting. Lock a 1-line scope inherited by all tracks: `Question | scope | as-of & cadence | trusted source classes | out of scope`. Never narrate recon in the final output.
- **Orthogonal tracks only:** Never fan out `Lookup`/`Focused`. Every track owns a distinct sub-question, custodian class, or lens with explicit exclusion boundaries naming sibling ownership. On slower reasoning models, cut track count to 2-3 rather than stretching latency.
- **Modality routing:**
  - Static web, docs, PDFs, APIs, repos, archives -> `research` subagent (default).
  - Live dashboards, JS-rendered/paginated/interactive/authenticated pages -> `browser` subagent (pass URL pattern + interaction goal; combine search+browse in one track when coupled).
  - Subagents unavailable or errored -> run tracks directly under the same step cap; tag ledger rows `[direct]`; never silently drop a track.

## 2. Four-part worker brief and partial returns

Give every track all four parts:
1. **Objective & freshness:** Narrow sub-question, population/scope, `as-of` date, version/vintage target.
2. **Search strategy:** 2-3 identifier-first or broad-to-narrow seeds, governing source classes first, 1 fallback pivot.
3. **Compressed return row:** `claim | exact figure/quote | date/version/scope | canonical locator | status` (never raw page dumps).
4. **Exclusion boundary:** Explicitly name what sibling tracks own.

- **Status tags:** `verified` (governing passage read), `secondary` (reporting/abstract only), `conflict` (disagreeing figure + origin), `gap` (not found + routes tried), `partial` (budget hit).
- **Budget exhaustion is valid:** When a worker hits its step cap or a block, stop looping immediately and hand back verified partial notes (`partial`) + named remaining gaps.

## 3. Streaming merge, stragglers, and follow-up cap

- **Merge on arrival:** Update a compact working evidence ledger as each track returns (`claim -> exact figure/quote -> date/version/scope -> canonical locator -> status -> track`, <=40 words/row) and drop raw dumps. Collapse same-origin duplicates (syndicated copies, review+trial) into one source and place conflicts side by side.
- **Cancel stalled stragglers:** Once a majority of tracks return (e.g., 2/3 or 3/4) and a remaining track stalls without progress or hits budget, cancel it, keep partial text, log the gap in **Unresolved**, and proceed. (If it owns a headline-critical gap, allow one brief check-in or narrow the headline.)
- **Max 1 gap-directed follow-up round:** Spend it only on a named gap that could flip the bottom line or recommendation (cap: 1-2 queries or 1 browser read). Any surviving gap goes in **Unresolved**.

## 4. Two-layer verification stack

- **Layer 1 (always with shell):** Run `node <skill-dir>/scripts/verify-citations.mjs` (`--root <dir> --require-local-quote` on local packets, `--check-urls` online, `--apa` ONLY when APA was explicitly requested) until exit 0.
- **Layer 2 (decision-critical or quantitative `Deep` reports):** Trigger when driving a major decision, carrying 3+ headline numbers, or synthesizing 6+ sources (when subagents exist). Spawn **one fresh-context verifier** with **only the draft and cited passage excerpts + locators** (never the author's conversation or reasoning).
  - Audit 4 checks: (1) **Entailment** (passage supports scope, population, metric, direction, period, uncertainty), (2) **Freshness/prominence/supersession** (governing current record, not stale/provisional/vendor copy), (3) **Comparators & series** (direct head-to-head + like-for-like series), (4) **Four failure modes** from [source and evidence checks](source-and-evidence-checks.md).
  - Return `PASS` or numbered fixes (`claim | locator | defect | scope/wording fix`); author fixes and re-runs Layer 1.

## 5. Explore mode: grounded brainstorming

Use **Explore** for ideation, product/strategy discovery, market/literature mapping, and hypothesis stress-tests. Route settled single-fact asks to `Lookup`/`Focused`.

- **Strict ground vs. hypothesis split:** Every factual sentence has an inline clickable citation (never cite skill files). Uncited ideas must be explicitly labeled:
  - **Verified ground:** Cited facts, audited metrics, regulations, prior art.
  - **Hypothesis (unverified):** Speculative angle/bet anchored to a cited tension/gap + cheapest falsifying test.
  - **Synthesis / Recommendation:** Rankings, trade-offs, or "best bet" framing marked as inference, never fact.
- **Three orthogonal lenses** (run as 2-3 parallel 4-6 step tracks, or sequentially):
  1. **Prominent prior art & latest benchmarks:** Official launches, adoption metrics, version-pinned evals. *Trap:* mistaking pilots/announcements/vendor claims for adoption.
  2. **Failure modes, constraints & counterevidence:** Post-mortems, negative studies, cost/churn/regulatory limits. *Trap:* searching only for wins.
  3. **Adjacent analogies & white spaces:** Cross-domain precedents with numbers, recent tech/regulatory shifts, documented unmet demand. *Trap:* analogy without shared mechanism.
- **Decision blueprint:**
  1. **BLUF (2 sentences):** What evidence establishes + sharpest open tension/bet.
  2. **Verified ground:** 3-6 date-stamped cited bullets + stale/promotional sources explicitly set aside.
  3. **Option matrix (3-5 distinct options):** `Option | Grounded support (cite) | Load-bearing assumption | Main tradeoff / kill risk | Cheapest next test`.
  4. **Assumptions stress-test:** Counterevidence and concrete falsifiers for top load-bearing assumptions.
  5. **Unresolved:** Specific gaps/conflicts the evidence cannot settle (`Gap - why - impact - what settles it`).
  6. **Next branches (2-3):** Scoped follow-up questions tagged `Focused` or `Deep` and why each shifts the decision.

## 6. Delivery contract

- **BLUF + crisp prose:** Multi-part `Explore`/`Deep` outputs open with a 2-sentence bottom line—no search narration, no scratchpad markers (`TODO`, `[TBD]`, `[citation needed]`). Date-stamp volatile facts and version-pin technical claims.
- **Opt-in APA only:** Inline clickable links by default; use APA 7 strictly only when the user explicitly requests APA (never add unsolicited `References` headings or author-date citations).
- **Conditional artifacts:** Write a self-contained artifact file (title, `as-of`, citations, `Unresolved`) **only** when the runtime provides a writable artifact path **and** the output is a long standalone `Deep` report (~1,200+ words); run `verify-citations.mjs` on that file and keep chat to BLUF, key decisions, `Unresolved`, and link. Keep `Lookup`, `Focused`, `Explore`, headless, and eval runs inline; never invent an artifact path.
