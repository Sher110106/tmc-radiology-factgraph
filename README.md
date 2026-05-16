# TMC — Radiology Fact Graph Pipeline

An AI-powered pipeline that processes cancer patients' radiology reports (CT, MRI, PET, X-ray) across hospital visits, extracts ontology-grounded clinical entities into an append-only **Fact Graph**, and deterministically tracks RECIST 1.1 disease progression.

No published system solves longitudinal multi-report entity tracking in radiology. **This project sets the baseline.**

---

## The Problem

Single-report extraction is largely solved for narrow domains — RadGraph achieves F1=0.87 on chest X-rays. But everything *above* the report level is unsolved:

- **Cross-report entity linking**: Is "RUL mass" in Report #1 the same lesion as "right upper lobe lesion" in Report #14?
- **Longitudinal tracking**: How does a pleural effusion evolve over 37 reports across 18 months?
- **Ontology grounding**: Mapping free-text findings to RadLex/SNOMED for structured querying and cross-patient aggregation
- **Deterministic RECIST**: LLMs get RECIST wrong (78.3% vs 86% human) — measurements need rules, not prompts
- **Auditability**: Every clinical claim must be traceable to a source report for clinical decision support

---

## The Core Innovation: Fact Graph

```
Entity: "pleural_effusion" (RID4211)
├── Event 1: Report #1, 2023-01-15, 12mm, CT, confirmed
├── Event 2: Report #5, 2023-03-20, 15mm, CT, increased
├── Event 3: Report #9, 2023-06-10, 8mm, X-ray, resolved
└── Event 4: Report #12, 2023-09-01, 18mm, CT, progressed

Entity: "hepatic_metastasis" (RID28679)
├── Event 1: Report #2, 2023-02-01, 24mm, MRI, confirmed
└── Event 2: Report #8, 2023-05-15, 31mm, MRI, progressed
```

**Properties:**
- **Append-only**: Never deletes information, only extends timelines
- **Auditable**: Every claim is traceable to a source report + character span
- **Reproducible**: Same reports → same graph (deterministic caching)
- **Incremental**: Add Report N without reprocessing Reports 1..N-1

---

## Architecture Overview

```
INPUT: Raw Radiology Reports (CT, MRI, PET, X-ray across months/years)
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────┐
│  STAGE 0: Report Cleaner                                   │
│  Split into: INDICATION | TECHNIQUE | FINDINGS | IMPRESSION │
│  Strips 70+ section headers including MRI sequences        │
└───────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────┐
│  STAGE 1: Hybrid Extractor                                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐     │
│  │ 62 Patterns  │→ │ GPT-5.1 LLM  │→ │   Merge      │     │
│  │ Rule Tier    │  │ LLM Tier     │  │ & Deduplicate│     │
│  └──────────────┘  └──────────────┘  └──────────────┘     │
│  Zero LLM cost     Format A/B/C       Jaccard ≥ 0.70      │
└───────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────┐
│  STAGE 2: Entity Grounder                                  │
│  TF-IDF (≥0.85) → BiomedBERT+FAISS (≥0.80) → LLM Fallback  │
│  Output: RadLex ID (RID) for each finding                  │
└───────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌───────────────────────────────────────────────────────────┐
│  ★ FACT GRAPH (Append-Only Event Store) ★                  │
│  JSON + SQLite backed. Entities accumulate events.         │
│  Same-RID merge with laterality/anatomy guards.            │
└───────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
        ┌──────────────────┐ ┌──────────┐ ┌──────────────────┐
        │  STAGE 4:        │ │ STAGE 5: │ │  STAGE 6:        │
        │  Normalizer      │ │Dimensions│ │  RECIST Engine   │
        │                  │ │          │ │                  │
        │ Token-majority   │ │Certainty │ │ Select target    │
        │ dedup (0.70)     │ │trajectory│ │ lesions (≤10)    │
        │ Deterministic    │ │Modality  │ │ Compute SLD      │
        │ dedup (0.85-0.88)│ │coverage  │ │ Track nadir      │
        │ LLM pair resolve │ │Cross-mod │ │ Apply thresholds │
        └──────────────────┘ └──────────┘ └──────────────────┘
                    │               │               │
                    └───────────────┼───────────────┘
                                    ▼
┌───────────────────────────────────────────────────────────┐
│  STAGE 7: GC Updater                                       │
│  Render Fact Graph → Living Clinical Summary (Markdown)   │
│  • Incremental: After each report                          │
│  • Full: End-of-patient complete render                    │
└───────────────────────────────────────────────────────────┘
```

---

## Stage Details

### Stage 0: Report Cleaner

Radiology reports arrive in raw text with inconsistent formatting. The cleaner parses them into structured sections:

| Section | Contents | Used For |
|---------|----------|----------|
| INDICATION | Reason for study, clinical history | Exclusion (never extract from here) |
| TECHNIQUE | Scan protocol, contrast, sequences | Metadata extraction |
| FINDINGS | The clinical observations | Primary extraction target |
| IMPRESSION | Summary/conclusion | Cross-check with findings |

Handles 70+ known section headers across CT, MRI, mammography, ultrasound, PET, and vascular reports. Strips MRI sequence names (DWI, FLAIR, T1, T2), preventing false-positive findings.

### Stage 1: Hybrid Extractor

Two independent extraction tiers that always run together, then merge:

**Rule Tier (62 patterns, zero LLM cost):**
```
Pulmonary (8)     │ pneumothorax, pleural_effusion, pulmonary_embolism, ...
Cardiovascular (5)│ cardiomegaly, pericardial_effusion, aortic_aneurysm, ...
Hepatobiliary (4) │ hepatic_metastasis, ascites, hepatic_cyst, ...
GI (6)            │ bowel_obstruction, colitis, appendicitis, ...
Renal (3)         │ hydronephrosis, renal_cyst, renal_mass, ...
Osseous/MSK (8)   │ fracture, degenerative_changes, osteopenia, ...
Neuro (8)         │ glioblastoma, white_matter_changes, midline_shift, ...
Breast (6)        │ birads_assessment, architectural_distortion, ...
Lymph (1)         │ lymph_node (requires modifier), ...
Other (16)        │ nodule, mass, metastasis, ...
```

Uses NegEx-style negation: 80 characters pre-negation window, 50 characters post-negation. Designed with specific compound forms only (e.g., `pulmonary_embolism` not `embolism`). Generic nouns like `carcinoma` were removed as too broad.

**LLM Tier (GPT-5.1 via OpenRouter):**
- 450-line system prompt with 14 extraction rules
- Detects report format (A/B/C — see below) and adjusts strategy
- Pydantic schema validates all output
- SHA256(report) + `CACHE_VERSION="ext_v6"` → zero cost for re-runs
- Temperature=0 fallback on malformed JSON
- Model: `openai/gpt-5.1` for extraction, `openai/gpt-5-mini` for judge/routine tasks

**Merge tier:**
- Pass 1: Span overlap ≥ 0.5 → LLM wins
- Pass 2: Jaccard dedup ≥ 0.70 → discard duplicates
- Result: Union of rule precision + LLM recall

**The Three Extraction Formats:**

| Format | Structure | Example | Strategy |
|--------|-----------|---------|----------|
| **A** | Structured CT/MRI | CLINICAL HISTORY / TECHNIQUE / FINDINGS / IMPRESSION | Extract from FINDINGS, verify with IMPRESSION |
| **B** | Impression-only X-ray | HISTORY / IMPRESSION | IMPRESSION is primary — extract all findings from prose |
| **C** | Multi-region studies | LEFT KNEE: ... / RIGHT KNEE: ... / IMPRESSION | Extract each per-region finding individually |

**Critical failure mode:** Format C collapse — the LLM summarizes 12 per-region paragraphs into 5 impression-level findings instead of extracting ~40 individual entities. Breast studies (mammography + ultrasound + MRI) are most affected.

### Stage 2: Entity Grounder

3-tier cascade mapping extracted entity surface forms to RadLex ontology IDs:

1. **Tier 1 — TF-IDF**: Exact and fuzzy match (≥0.85) against ~50k RadLex surface forms. Fast, no model load.
2. **Tier 2 — BiomedBERT + FAISS**: Dense retrieval using cosine similarity (≥0.80). Catches semantic matches that TF-IDF misses (e.g., "fluid in lungs" → "pleural effusion").
3. **Tier 3 — LLM fallback**: For truly unknown entities, asks the LLM to find the best RadLex match.

Output: `GroundedEntity` with `radlex_id` (e.g., "RID4211"), `canonical_name`, and `grounding_method`. Disk-backed JSON cache prevents re-grounding.

RadLex primary (imaging-specific), SNOMED CT secondary (for coverage gaps).

### Stage 3: Fact Store (The Core)

**Schema:**
```
EntityNode:
├── entity_id: str (canonical snake_case)
├── canonical_name: str
├── radlex_id: Optional[str] (e.g., "RID4211")
├── body_region: Optional[str]
├── status: str (active | resolved | stable)
├── certainty_trajectory: List[str]
└── events: List[Event]

Event:
├── event_id: str
├── entity_id: str
├── date: str (YYYY-MM-DD)
├── report_id: str
├── measurement_mm: Optional[float]
├── certainty: str
├── is_negated: bool
└── modality: str
```

**Key operations:**
- `append_grounded_finding()`: Core append — looks for same `radlex_id` or name Jaccard ≥ 0.93, appends event or creates new entity
- `merge_entities_by_radlex()`: Post-report merge using RadLex hierarchy + body region. Includes laterality/anatomy guards to prevent collapsing "left pleural effusion" with "right pleural effusion"

Backed by JSON (for single-patient inspection) and SQLite (for multi-patient scale).

### Stage 4: Normalizer

Cross-report deduplication across all reports for one patient:
- **Pass 1 — Token-majority**: Threshold 0.70. Merges entities with highly similar token sets.
- **Pass 2 — Deterministic**: Threshold 0.85-0.88. Word-order-invariant Jaccard matching catches "right_pleural_effusion" vs "pleural_effusion_right".
- **Pass 3 — LLM pair resolution**: For ambiguous near-duplicates, asks the LLM whether they're the same entity.

### Stage 5: Clinical Dimensions Analysis

Annotates each entity with cross-report metadata:
- **Certainty trajectory**: e.g., `suspected → confirmed → resolved`
- **Modality coverage**: Which modalities observed the entity (CT, MRI, PET, X-ray)
- **Cross-modality confirmation**: Whether finding is confirmed across different scan types

### Stage 6: RECIST 1.1 Engine

Deterministic sum-of-longest-diameters tracking:

```
Step 1: Select Target Lesions (measurable ≥10mm, lymph nodes ≥15mm, ≤5 per organ, ≤10 total)
Step 2: SLD_t = Σ(measurement_mm) at time t
Step 3: nadir = minimum(SLD across all timepoints)
Step 4: Apply thresholds:
  PD: SLD ≥ nadir × 1.20 AND increase ≥ 5mm, OR any new lesion
  PR: SLD ≤ baseline × 0.70
  CR: All target lesions disappeared
  SD: None of the above
Step 5: Non-target assessment — LLM-assisted qualitative "unequivocal progression"
```

**Critical design choice:** Deterministic rules for measurements (where LLMs fail: 78.3% vs 86% human accuracy). LLM only for qualitative non-target assessment (where determinism is impossible).

### Stage 7: GC Updater

Renders the Fact Graph into a living clinical summary (markdown):
- **Incremental mode**: Appends new events to existing GC after each report. Parallels how a radiologist updates a clinical summary.
- **Full mode**: Complete re-render from the whole graph at end-of-patient. Ensures consistency.

---

## Why Existing Solutions Don't Work

| System | F1 | Multi-Modal | Multi-Report | Ontology | RECIST | Negation | Why It Fails |
|--------|----|------------|--------------|----------|--------|----------|-------------|
| **RadGraph** | 0.87 | ✗ CXR only | ✗ | ✗ Free-text | ✗ | ✗ All same | No temporal layer; single-report span extractor |
| **CheXbert** | 0.90 | ✗ CXR only | ✗ | ✗ 14 labels | ✗ | ✗ | Classification, not extraction; fixed vocabulary |
| **GPT-4 Zero-shot** | 0.85 | Any | ✗ | ✗ Free-text | 0.78 | Partial | No cross-report memory; RECIST accuracy gap vs human (86%) |
| **Hybrid Cardiac** | 1.00 | 6 metrics | ✗ | ✗ | ✗ | ✗ | Narrow domain (cardiac only) |
| **TMC Pipeline** | **0.62** | **All** | **✓** | **✓ RadLex** | **✓** | **✓ Policy** | **Only longitudinal, ontology-grounded system** |

*TMC's 0.62 is against LLM-generated gold (more granular, harder to match). RadGraph's 0.87 is against human-annotated gold aligned to its own schema.*

### Why RadGraph Can't Solve This

RadGraph is the closest academic benchmark — F1=0.87 on chest X-rays, clean ANATOMY/OBSERVATION ontology, open-source DyGIE++ backbone. But:

| Capability | RadGraph | What We'd Need |
|------------|----------|----------------|
| Multi-modality | CXR only | CT/MRI/PET/MSK support |
| Multi-report linking | No mechanism | Entity identity layer |
| Ontology grounding | Free-text spans | RadLex/SNOMED mapping |
| Temporal tracking | Single snapshot | Measurement timeline |
| RECIST 1.1 | Not implemented | Deterministic SLD engine |
| Negation policy | All same | Clinical relevance filter |

Verdict: To use RadGraph for this problem, you'd need to build entity linking, deduplication, ontology mapping, and RECIST on top — essentially everything we built.

### The GPT Memory Problem

```
Report #1: "RUL mass, 3.2 cm"                    Report #14: "Right upper lobe lesion, 3.8 cm"
       │                                                   │
       │←── No memory across calls ──→│
       ▼                                                   ▼
  GPT-4 extracts                                    GPT-4 extracts
  "RUL_mass"                                        "right_upper_lobe_lesion"
       │                                                   │
       └────────── Are these the same entity? ───────────┘

                  YOU must solve this externally.
             (This is the core problem TMC solves)
```

Additional failures of pure-LLM approaches:
- **No deterministic RECIST**: Can't reliably compute SLD, track nadir, or apply ≥20% threshold
- **Hallucination risk**: No caching or schema validation between runs
- **Cost at scale**: ~$370 per 1000 patients at $0.01/report × 37 reports, with no caching
- **No ontology grounding**: Entity names remain free-text

What TMC does differently:
- GPT-5.1 is one tier of a hybrid extractor, not the whole system
- SHA256-keyed caching = zero cost for re-runs
- Pydantic schema validation on every LLM call
- NegEx post-processing for negation
- The LLM is an **input** to the system, not the system itself

---

## Build vs Buy

| Component | Best Available | Our Solution | Why We Built It |
|-----------|---------------|--------------|-----------------|
| Single-report extraction | RadGraph (F1=0.87) | HybridExtractor | RadGraph = CXR only; no caching/validation |
| Entity normalization | scispaCy + UMLS | EntityNormalizer + RadLex | UMLS = surface forms; we need hierarchical ontology for cross-report merge |
| Ontology | SNOMED CT | RadLex (primary) + SNOMED (secondary) | RadLex is imaging-specific; SNOMED too broad |
| **Temporal tracking** | **None** | **FactStore** | **No existing system — our core novel contribution** |
| **RECIST** | **None (automated)** | **RecistEngine** | **Closest work = classification only; measurement-based is novel** |
| **Cross-report linking** | **None** | **FactStore + EntityNormalizer** | **No published system for radiology** |

---

## Current Performance

| Patient | Cancer | Gold | Pred | Precision | Recall | F1 | Grounding |
|---------|--------|------|------|-----------|--------|----|-----------|
| 10000935 | Lung | 44 | 47 | 0.723 | 0.841 | **0.778** | 0.558 |
| 10016197 | Colon | 27 | 16 | 0.750 | 0.630 | **0.685** | 0.000 |
| 19540374 | Lung | 67 | 42 | 0.619 | 0.522 | **0.567** | 0.000 |
| 11392257 | Breast | 56 | 26 | 0.615 | 0.500 | **0.552** | 0.000 |
| 10511269 | Brain | 54 | 24 | 0.708 | 0.407 | **0.517** | 0.000 |
| **Mean** | — | — | — | **0.683** | **0.580** | **0.620** | 0.112 |

Metrics use soft Jaccard F1 with synonym normalization, anatomical stop tokens, and qualifier stripping.

**Benchmark comparison:**
| System | F1 | Domain | Longitudinal |
|--------|----|--------|--------------|
| RadGraph | 0.87 | CXR only | ✗ |
| GPT-4 | 0.85 | CXR | ✗ |
| TMC (human-reviewed gold) | **0.778** | Multi-modal | ✓ |
| TMC (mean across 5) | **0.620** | Multi-modal | ✓ |

---

## Key Design Decisions

1. **Fact-graph-centric**: Everything feeds into append-only event log. Downstream components read from graph; raw text is read only once.

2. **Hybrid extraction**: Rules for precision (zero cost), LLM for recall (cached). Both always run; merge with Jaccard dedup.

3. **Deterministic RECIST**: Rules for measurements (where LLMs fail at 78.3%), LLM only for qualitative non-target assessment.

4. **Ontology grounding**: RadLex primary (imaging-specific with ~50k concepts). SNOMED secondary (comprehensive coverage).

5. **Caching economy**: SHA256(report) + version key. Re-running costs zero LLM calls. Bumping version forces re-extraction. `ext_v6` is the current cache version.

6. **Negation policy**: Keep oncologic/vascular/traumatic negatives. Drop routine normals ("no appendicitis" in a knee X-ray).

7. **LLM is an input, not the system**: The pipeline works without an LLM (rules-only mode). The LLM increases recall but the architecture doesn't depend on it.

---

## Evaluation Methodology

Uses **soft Jaccard F1** for entity matching:

1. Normalize entity names (snake_case, strip qualifiers like "suspicious", "highly")
2. Compute token-set Jaccard similarity between predicted and gold entity names
3. Match if Jaccard ≥ 0.5 (tolerant of minor wording differences)
4. Apply anatomical stop tokens to prevent false matches
5. Count true positives, false positives, false negatives
6. Compute precision = TP / (TP + FP), recall = TP / (TP + FN), F1 = 2·P·R / (P + R)

Separately tracks **ontology grounding accuracy** (whether the predicted RadLex ID matches gold).

---

## Project Structure

```
tmc/
├── extraction/                # Finding extraction & normalization
│   ├── hybrid_extractor.py    # Routes reports to rule + LLM tiers, merges results
│   ├── rule_extractor.py      # 62 regex patterns with NegEx-style negation
│   ├── finding_extractor.py   # LLM-based extractor (GPT-5.1, SHA256 cached, ext_v6)
│   ├── paired_extractor.py    # Two-report joint extraction for cross-report context
│   ├── report_cleaner.py      # Section header parser (70+ headers)
│   ├── entity_normalizer.py   # Cross-report dedup (3 passes)
│   └── prompts.py             # All LLM prompt templates (extraction, normalization, GC, judge)
│
├── entity_grounding/          # Ontology grounding (RadLex + SNOMED)
│   ├── entity_grounder.py     # 3-tier cascade: TF-IDF → FAISS → LLM
│   ├── radlex_loader.py       # ~50k RadLex concept loader from Radlex.xls
│   ├── vector_grounder.py     # BiomedBERT + FAISS dense retrieval
│   └── grounding_cache.py     # Disk-backed JSON cache
│
├── fact_graph/                # Core append-only event store
│   ├── fact_store.py          # JSON-backed entity timeline store, merge logic
│   ├── schema.py              # Pydantic models (EntityNode, Event, FactGraph)
│   └── db_store.py            # SQLite alternative backend for scale
│
├── gc_system/                 # Living clinical summary rendering
│   ├── gc_updater.py          # Incremental + full markdown render
│   ├── progression_analyzer.py # Wraps RecistEngine + LLM non-target supplement
│   └── gc_template.md         # Deterministic renderer template
│
├── recist/                    # RECIST 1.1 engine
│   ├── recist_engine.py       # Deterministic SLD + PD/PR/SD/CR classification
│   └── lesion_selector.py     # Target lesion selection utilities
│
├── clinical_dimensions/       # Cross-report analysis
│   └── analyzer.py            # Certainty trajectories, modality coverage
│
├── pipeline/                  # Orchestrator
│   ├── patient_processor.py   # End-to-end pipeline class (~1300 lines)
│   └── run_pipeline.py        # CLI entry point
│
├── evaluation/                # Metrics and gold standards
│   ├── metrics.py             # Soft Jaccard F1, grounding accuracy, RECIST kappa
│   ├── baselines.py           # Baseline comparison runners (v1, rule-only, v2)
│   ├── annotator.py           # Annotation tooling helpers
│   ├── llm_judge.py           # LLM-as-judge evaluation
│   └── manual_annotations/    # Gold JSON files (5 patients)
│
├── api/                       # FastAPI server
│   └── server.py              # REST endpoints (~1270 lines)
│
├── frontend/                  # React + Vite UI
│   ├── src/                   # Components (patient selector, GC viewer, graph explorer)
│   └── public/demo/           # Static demo data
│
├── scripts/                   # Standalone scripts
│   ├── run_multi_eval.py      # Multi-patient eval with mean ± std
│   ├── run_ablation.py        # Ablation study (component isolation)
│   ├── create_gold.py         # LLM-assisted gold generation
│   └── generate_figures.py    # Publication figure generation
│
├── config/
│   ├── config.yaml            # Central pipeline configuration
│   └── .env                   # API keys (OPENROUTER_API_KEY, etc.)
│
├── tests/                     # pytest suite (155+ tests)
│
├── docs/
│   └── DEEP_AUDIT/            # Active mission analysis (May 2026)
│       ├── 01_FUNDAMENTAL_ARCHITECTURAL_CRITIQUE.md
│       ├── 02_GOLD_STANDARD_CRISIS_DIAGNOSIS.md
│       ├── 04_IMMEDIATE_ACTION_PLAN.md
│       ├── 08_MISSION_EXECUTION_BRIEF.md
│       └── validation-contract.md
│
└── research/                  # Paper directions, related work
```

---

## Current Status & Roadmap

The project is actively executing a **5-gate validation mission** in hard order:

| Gate | Goal | Status |
|------|------|--------|
| G1 | Freeze canonical baseline snapshot | Pending — ~25 min evaluation run |
| G4 | Guard same-RID merge (laterality check) | Pending — add safety to merge logic |
| G2 | Fix ablation runner isolation | Pending — rewrite component toggling |
| G3 | Automate gold adjudication (brain + breast) | Pending — multi-LLM consensus |
| G5 | Populate span provenance | Pending — character-level source mapping |

**Infrastructure:**
- LLM provider: OpenRouter (`openai/gpt-5.1` extraction, `openai/gpt-5-mini` routine)
- Data: MIMIC-IV (PhysioNet credentialed access)
- Environment: Python venv, pytest, pinned dependencies
- Budget cap: $15 total mission spend

---

## Getting Started

```bash
# Requires MIMIC-IV data access (PhysioNet credentialed)
git clone <repo-url>
cd tmc
python -m venv venv && source venv/bin/activate
pip install -r requirements-lock.txt
# Edit config/.env with OPENROUTER_API_KEY
python run_pipeline.py --subject-id 10000935
```

---

## License

[To be determined]

---

## References

- RadGraph: Jain et al., "RadGraph: Extracting Clinical Entities and Relations from Radiology Reports" (NeurIPS 2021)
- RECIST 1.1: Eisenhauer et al., "New response evaluation criteria in solid tumours" (European Journal of Cancer 2009)
- RadLex: Radiological Society of North America, "RadLex: A Lexicon for Radiologists"
- MIMIC-IV: Johnson et al., "MIMIC-IV, a freely accessible electronic health record dataset" (Scientific Data 2023)

---

*Setting the baseline for longitudinal, ontology-grounded radiology entity tracking. No existing system maintains an append-only, ontology-grounded, auditable event log linking the same lesion across a patient's entire radiology history.*
