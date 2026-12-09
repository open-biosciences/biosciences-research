# Competency Questions: Guidance for Claude Code

> Ported from `lifesciences-deepagents/reference/competency_questions/GUIDANCE.md`. Skill names and output paths updated for the open-biosciences plugin (`open-biosciences-plugins/bio-research`). The "Review loop" section at the end is new.

## Purpose

The competency questions (`docs/competency-questions-catalog.md`, `docs/competency-questions-paul.md`) drive knowledge graph construction for drug discovery and repurposing. These questions are designed to:

1. **Scope the platform** - Define what the system should be able to answer
2. **Validate the architecture** - Serve as benchmark queries for testing
3. **Guide research** - Provide structured starting points for investigation

## Your Role

As Claude Code, you are a **research agent** constructing knowledge graphs to answer these questions. You are NOT given a pre-built graph - you construct it dynamically using the life sciences MCP tools and skills.

### Key Mindset

- **Build, don't retrieve** - You construct the graph by querying APIs
- **Provenance matters** - Every node and edge should have a traceable source (CURIE, PubMed ID, trial number)
- **Discovery over confirmation** - Look for what's unknown, not just what's expected

## How to Approach a Competency Question

### 1. Read the Question

Each question in `competency-questions-catalog.md` has:
- A natural language research question
- Key entities (genes, drugs, diseases) with CURIEs
- A workflow outline (tools to use)
- A target `group_id` for Graphiti persistence

### 2. Follow the Skills

The `bio-research` plugin skills contain your operational instructions:

| Skill | Purpose |
|-------|---------|
| `biosciences-graph-builder` | 5-phase Fuzzy-to-Fact orchestration |
| `biosciences-genomics` | Gene/variant resolution (Ensembl, NCBI, HGNC) |
| `biosciences-proteomics` | Protein interactions (UniProt, STRING, BioGRID) |
| `biosciences-pharmacology` | Drug/compound data (ChEMBL, PubChem, IUPHAR) |
| `biosciences-clinical` | Disease/trial data (Open Targets, ClinicalTrials.gov) |
| `biosciences-crispr` | CRISPR essentiality validation (BioGRID ORCS) |

**The skills are your authoritative instructions.** Follow them exactly.

### 3. Use the Right Tools

| Task | Use |
|------|-----|
| Resolve gene/protein names | MCP tools (`search_genes`, `search_proteins`) |
| Get detailed records | MCP tools (`get_gene`, `get_protein`, `get_compound`) |
| Find relationships | Curl (ChEMBL /mechanism, STRING /enrichment) |
| Validate findings | BioGRID ORCS, PubMed |
| Persist results | Graphiti (`add_memory`) |

### 4. Document Your Journey

Create validation output (`/ob-cq-run` writes `.ob-cq/{cq_id}/`; free-form work goes in your workspace output directory) that captures:
- API calls made
- Key findings
- Unexpected discoveries
- Limitations encountered

## What NOT to Do

- **Don't hallucinate** - If an API doesn't return data, say so
- **Don't assume** - Verify each relationship with evidence
- **Don't skip provenance** - Every fact needs a source
- **Don't pre-load context** - Approach each question fresh

## Getting Started

1. **Choose a question** from `competency-questions-catalog.md`
2. **Read the workflow** outlined in that question
3. **Follow the skills** in the `bio-research` plugin
4. **Document findings** in `.ob-cq/{cq_id}/` or your workspace output
5. **Persist the graph** to Graphiti with the appropriate `group_id`

## Optional: Review Prior Art

After completing a question, you may optionally review `docs/prior-art-api-patterns.md` to see how your approach aligns with established patterns in the field. This is for learning, not pre-loading.

---

## Questions Catalog

See `competency-questions-catalog.md` for the full list of 15 research questions spanning:

- Drug mechanisms (cq1, cq2)
- Gene networks (cq3, cq5, cq6)
- Therapeutics (cq4, cq10)
- Drug repurposing (cq7)
- Synthetic lethality (cq8, cq14)
- Drug safety (cq9)
- Pathway validation (cq11)
- Clinical landscape (cq12, cq13, cq15)

Pick one and start building.

---

## Execution modes

| Mode | Command | Purpose |
|------|---------|---------|
| Discovery | `/ob-research` | Free-form. Build the graph without a target; "discovery over confirmation" and "approach each question fresh" apply here. |
| Regression | `/ob-cq-run <id>` | Runs a catalog CQ and scores it against its gold standard. This mode confirms by design, so the "don't pre-load context" rule does not apply to it. |

A runner PASS means the discovered graph matches the gold standard. It says nothing about report quality. Review the report separately with `/ob-review`, passing `.ob-cq/{cq_id}/results.json` as the KG JSON.

## Review loop: lessons from the 2026-02-07 V1 to V2 exchange

Six CQ reports were reviewed (V1), rebutted by the report author, the review skill was revised, and the reports were re-reviewed (V2). Evidence set: `lifesciences-deepagents/output/cqs/initial-claude-skills-validation/` (start with `COMPARISON-V1-vs-V2-reviews.md` and `REBUTTAL-VINDICATION-EVIDENCE.md`). Rules 1 to 3 came out of that exchange and are implemented in `biosciences-reporting-quality-review`. Rules 4 and 5 were added afterwards (open-biosciences-plugins#33, and the V3 re-review in `lifesciences-deepagents`); V2 only observed that most "failures" were declared scope limitations (`COMPARISON-V1-vs-V2-reviews.md:163`).

1. **Check the knowledge graph JSON first.** "Not documented in the report" is not "not executed". Entities present in the graph but missing from the report table are a presentation failure (PARTIAL); entities absent from the graph with no tool call are a protocol failure (FAIL).
2. **Identify the template before applying criteria.** Disease CURIEs are not required for gene-network (Template 2) or mechanism (Template 6) reports unless drug or trial discovery was performed. Applying drug-discovery criteria to them produced false FAILs in V1.
3. **Paraphrase is not hallucination; unsourced statistics are.** Rewording UniProt function text faithfully is acceptable. Invented NCT IDs, drug names, CURIEs, FDA approval years, and prevalence figures without a tool source are not.
4. **Declared scope limits are PARTIAL, undeclared omissions are FAIL** (added in #33). A report that states what it skipped and why is scored PARTIAL; disclosure never earns PASS. Trial-ID verification (Dimension 8) and hallucination risk (Dimension 10) are exempt: disclosing that NCT IDs were not verified does not make them trustworthy.
5. **Rebuttals are evidence requests, not verdicts** (added in #33). An author may contest a finding but must concede real gaps and cite tool output, a graph entry, or a skill line. Any rubric change a rebuttal prompts is logged separately from score changes caused by new evidence.

### Known limits of the V2 result

- V2 was scored with a rubric rewritten in response to the rebuttals, so "4/4 rebuttals vindicated" is not independent confirmation.
- The summary documents disagree on the V1 baseline: 0/6 PASS in `REVIEW-SUMMARY.md` against 2/6 PASS in `REBUTTAL-VINDICATION-EVIDENCE.md`. ("4/6 PARTIAL/FAIL" in `VERDICT-SUMMARY.md` is just the complement of 2/6.) The "67% improvement" figure rests on the 2/6 baseline; do not cite it.
- CQ4 is listed as "new" in the comparison although a V1 CQ4 review exists.
- Four of the six reports had no knowledge-graph JSON, so the graph-first rule could only be applied to CQ1 and CQ2.
- V2 rated the ">50% of cancers" claim in CQ1 as low risk, although the review skill already listed unsourced statistics as hallucination. open-biosciences-plugins#33 adds a worked example so the rule is unambiguous.

For automated replay and diffing of CQ runs, see `biosciences-mcp/scripts/validation/cq_replay.py` and `cq_diff.py`.
