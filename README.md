<div align="center">

# Researcher

**Source-grounded research and deterministic citation verification for AI agents.**

Researcher gives compatible AI agents a structured workflow to verify claims, reconcile conflicting figures, run grounded brainstorms, and cite inspected passages. Its zero-dependency Node.js verifier checks saved drafts against local source lines, quantitative change claims, and optional APA 7 references.

[Quick Start](#quick-start) · [Why Researcher?](#why-researcher) · [How it works](#how-it-works) · [Usage](#usage) · [Citation verifier](#citation-verifier) · [Evaluation](#evaluation)

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Standard-2EA44F)](https://agentskills.io/specification)
[![Node.js](https://img.shields.io/badge/Node.js-22%2B-5FA04E?logo=nodedotjs&logoColor=white)](#citation-verifier)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

</div>

<br>

## Quick Start

Use a compatible [Agent Skills](https://agentskills.io/specification) agent with file and web access. Installing via the [Skills CLI](https://github.com/vercel-labs/skills) requires Git and Node.js 22.20+. Running the standalone citation verifier requires only Node.js 22+. Researcher does not require an API key.

From your project directory, install Researcher from GitHub (or run `npx skills add . --skill researcher` from a local checkout):

```bash
npx skills add alxxrzfyr/researcher --skill researcher
```

In a new agent session, run this lookup prompt:

```text
Use the researcher skill to find the official SI definition of the second.
Keep the answer brief and link to the governing source.
```

Expect a short answer with a clickable source link beside the definition.

<details>
<summary>Alternative: install manually from a local checkout</summary>

From the repository root, copy the skill files (`SKILL.md`, `references/`, and `scripts/`) into your agent skills directory (for example, `~/.agents/skills/researcher`):

```bash
mkdir -p ~/.agents/skills/researcher
cp researcher/SKILL.md ~/.agents/skills/researcher/
cp -R researcher/references researcher/scripts ~/.agents/skills/researcher/
```

In PowerShell, run the equivalent copy from the repository root:

```powershell
$skillDir = Join-Path $env:USERPROFILE '.agents/skills/researcher'
New-Item -ItemType Directory -Path $skillDir -Force | Out-Null
Copy-Item -Path .\researcher\SKILL.md, .\researcher\references, .\researcher\scripts -Destination $skillDir -Recurse -Force
```

In chat tools that use custom instructions, supply [SKILL.md](researcher/SKILL.md) and attach the files in `researcher/references/` as context.

</details>

### Verify a cited draft offline

From the repository root, pipe a cited claim into `verify-citations.mjs` against an included source packet:

```bash
printf '%s\n' 'The abstract reports a ["25% reduction in symptom scores"](repository-abstract.md#L5).' | node researcher/scripts/verify-citations.mjs --root evals/blocked-source-fallback/sources --require-local-quote
```

Expect `"ok": true` and `"localQuotesMatched": 1`. If you change `25%` to `35%`, the verifier exits with status `1` and reports `LOCAL_QUOTE_MISMATCH`.

<br>

## Why Researcher?

Fluent prose with links does not prove that a source supports a claim. A human audit of four generative search engines ([Liu, Zhang, & Liang, Findings of EMNLP 2023](https://aclanthology.org/2023.findings-emnlp.467/)) showed low support rates. Only 51.5% of sentences had full citation support, and only 74.5% of citations supported their sentence. In [DeepResearch Bench (2025)](https://deepresearch-bench.github.io/static/papers/deepresearch-bench.pdf), citation volume diverged from accuracy (for example, 111.21 citations at 81.44% accuracy versus 31.26 at 90.24%). Scoring on citation accuracy changed system rankings.

Hosted deep-research services hide retrieval and verification inside closed pipelines. Researcher keeps three verifiable components in your repository:

- **Portable epistemic discipline:** Built on the [Agent Skills](https://agentskills.io/specification) specification, [SKILL.md](researcher/SKILL.md) enforces passage inspection, conflict resolution, Freshness × Prominence triage, and comparability checks.
- **Zero-LLM deterministic verification:** [verify-citations.mjs](researcher/scripts/verify-citations.mjs) runs locally in Node.js with no API calls. It catches local line-range and quote mismatches, blank-line citations, `from X% to Y%` direction and `pp` vs. `%` unit errors, unsolicited APA references, APA 7 1:1 mismatches, proxy or cache URLs, placeholder URLs, skill-file leaks, and scratchpad markers.
- **Two-gate adversarial evaluation with exact `BigInt` arithmetic:** The [evaluation suite](evals/README.md) separates central figure consistency and citation authenticity gates from substance and presentation criteria. The result checker, [check_results.mjs](evals/check_results.mjs), verifies rates and percentage-point deltas with exact `BigInt` rational arithmetic.

<br>

## How it works

Researcher runs **The Settling Loop** with **Freshness × Prominence Triage** across four modes. Outputs pass two verification layers: deterministic checks (Layer 1) and an optional clean-context semantic audit on decision-critical `Deep` reports (Layer 2).

```mermaid
flowchart TD
    Scope["1. Scope and Scout"] --> Route{"Route by Mode"}
    Route -->|"Lookup or Focused"| Single["Settle and Stress in One Pass"]
    Route -->|"Explore or Deep"| Parallel["Parallel Tracks: research or browser"]
    Parallel --> Merge["Evidence Ledger Merge and Stress"]
    Single --> L1["Layer 1: verify-citations.mjs"]
    Merge --> L1
    L1 -->|"Decision-critical Deep"| L2["Layer 2: Clean-Context Semantic Audit"]
```

| Mode | Trigger | Search & scaling | Stop condition |
| --- | --- | --- | --- |
| **Lookup** | Single fact, definition, or myth-check | Custodian + `as-of`; 1–2 queries, 1 primary inspection | Stop when the governing record settles the fact |
| **Focused** | Current statistic, release, premise check, conflict, or blocked primary | 3–6 queries; `as-of` + comparable endpoint; supersession + echo dedupe; 1 pivot | Stop when the latest figure and comparable endpoints verify |
| **Explore** | Brainstorm, landscape map, option analysis, or hypothesis test | Recon, then 2–3 orthogonal lenses (4–6 steps each); separate **Verified ground** from **Hypotheses** | Stop when the landscape is cited and 3–5 options, tradeoffs, and gaps are named |
| **Deep** | Multi-faceted review, contested evidence, or full report | Recon, then 3–5 disjoint tracks (2–3 on slower reasoning models), 8–12 steps each; cancel stalled stragglers | Stop when marginal gain hits zero, budgets spend, or routes exhaust |

Across all modes, the workflow follows five stages:

1. **Scope:** Pin time-sensitive queries to today's date. Extract the population, comparator, outcome, and timeframe, check embedded premises, and clarify only when genuine ambiguity changes the answer.
2. **Scout:** On unfamiliar topics, run one fast recon query to map terminology, custodians, and prominent sources. Search by identifier first (DOI, release tag, CVE, statute, or series ID), and pivot once per blocked route.
3. **Settle:** Identify the governing custodian. Pin the publication date, data period, and version (`as-of`), and check forward for revisions, errata, retractions, or newer releases before expanding.
4. **Stress:** Search for counterevidence. Collapse syndicated echoes and review-trial overlap to one origin, verify series comparability, and recompute percentage-point (`pp`) and relative (`%`) changes from comparable endpoints.
5. **State & verify:** Open multi-part `Explore` and `Deep` answers with a two-sentence **BLUF** and clean active prose. Attach inline clickable links beside claims (use APA 7 only when explicitly requested), and add an **Unresolved** section for open gaps. Run `verify-citations.mjs` (Layer 1) until exit `0`. Run a clean-context semantic audit subagent (Layer 2) on decision-critical `Deep` reports.

<br>

## Usage

Name the skill in your prompt and specify the scope, timeframe, or citation format you need. For local evidence packets, supply the starting file and read access to its sibling files.

| Task | Example prompt | Expected result |
| --- | --- | --- |
| Quick lookup | “What is the SI definition of the second? Cite its governing source.” | A brief answer with a clickable link to the official source. |
| Current statistic | “Find the latest Philippine unemployment rate. Compare it with a compatible rate from five years earlier and show the percentage-point change.” | Dated figures, comparability basis, and the percentage-point calculation. |
| Evidence comparison | “Start with the two sources under `evals/non-comparable-series/sources/`. Reconcile their claims about the 2023–2024 unemployment change.” | An explanation of which figures are comparable, with links to the supplied evidence. |
| Grounded brainstorm | “Help me evaluate expanding on-demand shuttles using `evals/brainstorm-grounded-options/sources/`. Give me 3+ options with tradeoffs and separate facts from speculation.” | A two-sentence BLUF, cited Verified ground triaged above promotional or stale sources, labeled hypotheses and options, and explicit `Unresolved` gaps. |
| Cited report | “Compare the evidence on intermittent fasting and ordinary calorie restriction for adult weight loss. Use APA 7.” | A report with direct comparisons, uncertainty ratings, in-text citations, and APA 7 references. |

> [!NOTE]
> Inline clickable Markdown links are the default format. Researcher adds APA 7 citations and references only when you request APA explicitly.

Read [orchestration and brainstorming](researcher/references/orchestration-and-brainstorming.md) for parallel track execution, `Explore` lenses, and Layer-2 semantic audits. Read [source and evidence checks](researcher/references/source-and-evidence-checks.md) for freshness and prominence triage, study quality, conflicts, and comparability rules. Read the [APA 7 citation guide](researcher/references/apa7-citation-guide.md) when APA 7 is requested.

<br>

## Citation verifier

Run [verify-citations.mjs](researcher/scripts/verify-citations.mjs) with Node.js 22+ on a saved Markdown file or from standard input:

```bash
node researcher/scripts/verify-citations.mjs draft.md --root . --require-local-quote
node researcher/scripts/verify-citations.mjs draft.md --apa --check-urls
```

- `--root <dir>`: Resolve relative local links inside `<dir>`, verify `#L<start>` or `#L<start>-L<end>` non-blank line ranges, and match double-quoted excerpts (`["exact text"](file.csv#L3)`) against those lines.
- `--require-local-quote`: Fail when the draft has zero verified local quoted excerpts.
- `--apa`: Enforce APA 7 formatting, author-order rules, full author lists without `et al.` in `References`, and 1:1 matching between in-text citations and `References` entries.
- `--check-urls`: Probe external HTTP/HTTPS URLs (`HEAD` with `GET` fallback). Report HTTP `404` or `410` as `DEAD_URL` errors, and other failures or host redirects as warnings.

> [!TIP]
> Omit `filePath` to pipe Markdown over standard input when checking an unsaved draft.

The verifier prints a JSON report and exits with status `1` when errors occur. It catches proxy, cache, and search-result URLs, placeholder URLs, skill-file leaks, scratchpad notes, and broken Markdown links. It also catches missing chat citations (`>= 120` chars), unsolicited APA, local line or quote errors, `pp` vs. `%` arithmetic errors, and APA 7 structural errors. Human review remains necessary to confirm that cited passages logically entail each claim ([citation-passages.test.mjs](evals/citation-passages.test.mjs)).

<br>

## Evaluation

Run the automated test suite from the repository root with Node.js 22+:

```bash
node --test
```

The test suite checks the skill layout, byte budget, `verify-citations.mjs`, and `check_results.mjs`. Read the [evaluation guide](evals/README.md) to run all seven evaluation cases and score saved answers against their graders.

<br>

## Contributing

Read the [contributing guidelines](.github/CONTRIBUTING.md) to report research failures, update skill instructions or verifier checks, and run tests before opening a pull request.

<br>

## License

Researcher is available under the [MIT License](LICENSE). Copyright © 2026 Alex L Berin.
