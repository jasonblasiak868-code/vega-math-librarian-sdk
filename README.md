# vega-math-librarian-sdk

**Mathematical cherry-pick and compute-without-install for governed AI systems.**

The Librarian solves a problem that every governed AI pipeline eventually hits: you need a capability from a library, but you cannot expose the library's source, cannot install it into the host environment, and cannot let the AI model decide what to execute.

The Librarian handles all three constraints at once.

---

## The Problem

Standard software practice says: install the package, import the module, call the function. That model breaks in a governed AI system for three reasons:

1. **Installation is a trust decision.** Once a package is installed, it runs with the host's permissions. In a governed system, that decision requires explicit human authority — it cannot be delegated to the model or made automatically.

2. **Source visibility is a containment problem.** Showing the model the full library source expands the attack surface. The model can reason about code it can see; it cannot reason about code it cannot see.

3. **Selection is an authority problem.** When the model chooses what code to run, the model is making a consequential decision without a human commitment. That violates the core governance rule.

---

## The Solution

The Librarian is a **mathematical selection layer** that sits between the AI model and the governed code library. It:

1. **Scores every library item** against the task description using a mathematical distance metric. The model provides a task description; the Librarian maps it to a scored candidate list. The model never sees the library.

2. **Selects by threshold** — not by model preference. The selection rule is a mathematical condition, not a model output. The model cannot manipulate what gets selected by changing its phrasing.

3. **Executes in a sealed sandbox.** The selected item runs inside a containment layer. The source is never mounted in the host environment. Outputs cross the sandbox boundary; source does not.

4. **Logs every selection, execution and output** in the custody chain. The selection score, the item hash, the input parameters and the output hash are all recorded before the output is released.

5. **Requires a human commitment for items above a risk threshold.** Low-risk library calls run on standing authority. High-risk calls pause and present a commitment request to the human.

---

## Capabilities

| Capability | Detail |
|-----------|--------|
| **Mathematical item selection** | Embedding distance + NLI direction score; threshold is set by the governance kernel, not the model |
| **Source containment** | Library source never exits the sandbox; caller receives outputs, not code |
| **Compute-without-install** | Library capability is exercised without installation in the host environment |
| **Tiered authority** | Low-risk items run on standing commitment; high-risk items require a fresh human signature |
| **Hash-anchored audit** | Item hash, selection score, input hash and output hash are recorded in the custody chain before output is released |
| **Orphan detection** | Items that have no matching task description are flagged; the Librarian refuses to select an orphan |
| **Drift detection** | If the library changes between sessions, the Librarian detects the hash mismatch and halts selection until re-verified |
| **Gap reporting** | Items present in the library but never selected are surfaced for human review |
| **Revocation** | A library item can be revoked; existing outputs from that item are flagged in the audit trail |

---

## Interface

The Librarian exposes a typed interface. No implementation is published here; it lives behind the source-containment boundary.

```python
from vega_math_librarian import Librarian, SelectionResult, LibrarianRefused

librarian = Librarian(
    library_root="/path/to/governed/library",
    custody_ledger=ledger,          # from vega-custody-sdk
    commit=human_commit,            # from vega-governance-jacket-sdk
    risk_threshold=0.7,             # above this score, a fresh commit is required
)

result: SelectionResult = librarian.select(
    task="extract named entities from a document",
    params={"document": "...", "entity_types": ["person", "org"]},
)

# result.item_id      — which library item was selected
# result.score        — selection score (0.0–1.0; 1.0 = exact match)
# result.output       — the output from sandboxed execution
# result.custody_hash — the custody chain anchor for this execution

# If no item scores above the selection floor, LibrarianRefused is raised.
# If the selected item is above risk_threshold and no fresh commit is provided,
# LibrarianRefused is raised with reason="commitment_required".
```

---

## Mathematical Foundations

Selection uses two independent signals, both required:

**Signal 1 — Embedding distance.** The task description and each library item's intent signature are embedded into a shared vector space. Items within a configurable distance radius are admitted to the candidate list.

**Signal 2 — NLI direction.** A natural language inference model scores whether the task description *entails* the item's declared capability. Entailment must be positive; contradiction eliminates the candidate regardless of distance.

Both signals must pass. A high-distance item that NLI says is an entailment fails. A low-distance item that NLI calls a contradiction fails. Only items that pass both gates reach the execution stage.

The threshold values are set by the governance kernel at boot. The model cannot modify them.

---

## Relationship to EF31

The Librarian is Registry Module REG-057 of [Engineering Foundations 31](https://github.com/jasonblasiak868-code/vega-engineering-hive-sdk). It consumes:

- REG-001 (Ingest gate) — governs what enters the library
- REG-013 (Sandbox engineer) — the execution containment layer
- REG-014 (Artifact hash) — anchors outputs before release
- REG-007 (Orphan report) — surfaces unmatched items
- REG-053 (Dimension decomposer + gap detector) — detects missing coverage in the library

It publishes into:
- vega-custody-sdk — every selection is a custody event
- vega-governance-jacket-sdk — high-risk selections consume a human commitment

---

## Install

Source-available. No implementation is published in this repository; the reference implementation is behind the governed source boundary. To obtain access to the implementation under a commercial licence, write to jasonblasiak.ai.mail@gmail.com.

The interface stubs are published here and may be used freely under the terms of the licence in LICENSE.

---

## Status

Reference implementation, production-track, work in progress. Part of the VEGA 3B organism. Patent pending (U.S. provisional applications filed 2026). Not independently security-reviewed.

> The Librarian is not a search engine. It does not return results. It selects one item, executes it in a sealed environment, and returns the output. The source stays behind the wall.
