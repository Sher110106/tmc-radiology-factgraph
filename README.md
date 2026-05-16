# TMC — Radiology Fact Graph Pipeline

An AI-powered pipeline that processes cancer patients' radiology reports (CT, MRI, PET, X-ray) across hospital visits, extracts ontology-grounded clinical entities into an append-only **Fact Graph**, and deterministically tracks RECIST 1.1 disease progression.

---

## The Problem

Single-report extraction is largely solved for narrow domains (e.g., chest X-ray via RadGraph at F1=0.87). But everything *above* the report level is unsolved:

- **Cross-report entity linking**: Is "RUL mass" in Report #1 the same lesion as "right upper lobe lesion" in Report #14?
- **Longitudinal tracking**: How does a pleural effusion evolve over 37 reports across 18 months?
- **Ontology grounding**: Mapping free-text findings to RadLex/SNOMED for structured querying
- **Deterministic RECIST**: LLMs get RECIST wrong (78.3% vs 86% human) — it needs rules, not prompts

No published system solves all of these. **TMC is setting the baseline.**

---

## The Core Innovation: Fact Graph

```
Entity: "pleural_effusion" (RID4211)
├── Event 1: Report #1, 2023-01-15, 12mm, CT, confirmed
├── Event 2: Report #5, 2023-03-20, 15mm, CT, increased
├── Event 3: Report #9, 2023-06-10, 8mm, X-ray, resolved
└── Event 4: Report #12, 2023-09-01, 18mm, CT, progressed
```

Key properties:
- **Append-only**: Never deletes information, only extends timelines
- **Auditable**: Every claim is traceable to a source report
- **Reproducible**: Same reports → same graph
- **Incremental**: Add report N without reprocessing reports 1..N-1

---

## Architecture

```
Report → HybridExtractor → EntityGrounder → FactStore → Normalizer → GCUpdater → RecistEngine
         (rules + LLM)      (3-tier: TF-IDF    (append-only   (dedup)      (living       (RECIST 1.1
          62 patterns +      → FAISS → LLM      event log)                 summary)      classification)
          GPT-5.1)           fallback)
```

### Stage 0: Report Cleaner
Parses raw reports into sections (INDICATION / TECHNIQUE / FINDINGS / IMPRESSION). Prevents "History of cancer" from becoming a false-positive finding.

### Stage 1: Hybrid Extractor
Two tiers that always run together, then merge:
- **Rule tier** (62 regex patterns): Zero LLM cost, high precision. Covers pulmonary, cardiovascular, hepatobiliary, GI, renal, MSK, neuro, breast, lymph categories. Uses NegEx-style negation.
- **LLM tier** (GPT-5.1 via OpenRouter): High recall, cached by SHA256. 450-line system prompt, Pydantic-validated output.
- **Merge**: Jaccard dedup ≥ 0.70. LLM wins on span overlap.

### Stage 2: Entity Grounder
3-tier cascade mapping surface forms to RadLex IDs:
1. TF-IDF exact/fuzzy match (≥0.85)
2. BiomedBERT + FAISS dense retrieval (≥0.80)
3. LLM fallback for unknowns

### Stage 3: Fact Store
The core — an append-only event log backed by JSON + SQLite. Each entity collects events chronologically. Same-RID entities are merged post-report with anatomy/laterality guards.

### Stage 4: Normalizer
Cross-report deduplication: token-majority pass (0.70 threshold), deterministic pass (0.85-0.88), LLM pair resolution for ambiguous near-duplicates.

### Stage 5: GC Updater
Renders the Fact Graph into a living clinical summary (markdown). Incremental mode (append per report) and full mode (complete re-render at end).

### Stage 6: RECIST Engine
Deterministic sum-of-longest-diameters tracking:
- PD: SLD ≥ nadir × 1.20 AND absolute increase ≥ 5mm, or new lesion
- PR: SLD ≤ baseline × 0.70
- CR: All target lesions disappeared
- SD: None of the above

LLM used only for qualitative non-target assessment (where determinism is impossible).

---

## Why Existing Solutions Don't Work

| System | F1 | Multi-Modal | Multi-Report | Ontology | RECIST | Why It Fails |
|--------|----|------------|--------------|----------|--------|-------------|
| **RadGraph** | 0.87 | ✗ CXR only | ✗ | ✗ Free-text | ✗ | No temporal layer; single-report span extractor |
| **CheXbert** | 0.90 | ✗ CXR only | ✗ | ✗ 14 labels | ✗ | Fixed vocabulary, not extraction |
| **GPT-4 Zero-shot** | ~0.85 | Any | ✗ | ✗ Free-text | ~0.78 | No cross-report memory; RECIST accuracy gap |
| **TMC Pipeline** | **0.62** | **All** | **✓** | **✓ RadLex** | **✓** | **Only longitudinal, ontology-grounded system** |

*TMC's 0.62 is against LLM-generated gold (more granular, harder to match). RadGraph's 0.87 is against human-annotated gold aligned to its own schema.*

**The gap is architectural, not incremental.** To use RadGraph for our problem, you'd need to build entity linking, deduplication, ontology mapping, and RECIST on top — essentially everything we built.

---

## Current Performance

| Patient | Cancer | Gold | Pred | Precision | Recall | F1 |
|---------|--------|------|------|-----------|--------|----|
| 10000935 | Lung | 44 | 47 | 0.723 | 0.841 | **0.778** |
| 10016197 | Colon | 27 | 16 | 0.750 | 0.630 | **0.685** |
| 19540374 | Lung | 67 | 42 | 0.619 | 0.522 | **0.567** |
| 11392257 | Breast | 56 | 26 | 0.615 | 0.500 | **0.552** |
| 10511269 | Brain | 54 | 24 | 0.708 | 0.407 | **0.517** |
| **Mean** | — | — | — | **0.683** | **0.580** | **0.620** |

Metrics use soft Jaccard F1 with synonym normalization and anatomical stop tokens.

---

## Project Structure

```
tmc/
├── extraction/           # Finding extraction & normalization
│   ├── hybrid_extractor.py    # Routes reports to rule + LLM tiers
│   ├── rule_extractor.py      # 62 regex patterns with NegEx
│   ├── finding_extractor.py   # LLM-based (GPT-5.1, SHA256 cached)
│   ├── report_cleaner.py      # Section header parser
│   ├── entity_normalizer.py   # Cross-report dedup
│   └── prompts.py             # All LLM prompt templates
├── entity_grounding/     # Ontology grounding (RadLex + SNOMED)
│   ├── entity_grounder.py     # 3-tier cascade
│   ├── radlex_loader.py       # ~50k RadLex concept loader
│   └── vector_grounder.py     # BiomedBERT + FAISS
├── fact_graph/           # Core append-only event store
│   ├── fact_store.py          # JSON-backed entity timeline store
│   ├── schema.py              # Pydantic models (EntityNode, Event)
│   └── db_store.py            # SQLite alternative backend
├── gc_system/            # Living clinical summary rendering
│   ├── gc_updater.py          # Incremental + full markdown render
│   └── progression_analyzer.py # Wraps RecistEngine + LLM supplement
├── recist/               # RECIST 1.1 engine
│   ├── recist_engine.py       # Deterministic SLD + thresholds
│   └── lesion_selector.py     # Target lesion selection
├── pipeline/             # Orchestrator
│   └── patient_processor.py   # End-to-end pipeline class
├── evaluation/           # Metrics and gold standards
│   ├── metrics.py             # Soft Jaccard F1
│   └── manual_annotations/    # Gold JSON files per patient
├── api/                  # FastAPI server
│   └── server.py
└── frontend/             # React + Vite UI
```

---

## Get Involved

This project operates on MIMIC-IV data (PhysioNet credentialed access required). The repository ships with full test coverage (155+ tests), a reproducibility Makefile, and pinned dependencies in `requirements-lock.txt`.

**Current mission:** Closing 5 validation gates (G1-G5) to establish a frozen canonical baseline, guard merge safety, fix ablation isolation, automate gold adjudication, and populate span provenance.

For the full codebase: [github.com/Sher110106/med-notes](https://github.com/Sher110106/med-notes)

---

*Setting the baseline for longitudinal, ontology-grounded radiology entity tracking.*
