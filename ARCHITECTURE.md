# TMC Architecture — Technical Deep Dive

Implementation details for the Fact Graph pipeline's core components: extraction strategy, grounding cascade, merge safety, RECIST computation, and evaluation methodology.

---

## 1. Extraction Strategy

### 1.1 Report Format Detection

The system detects one of three report formats and adjusts extraction strategy accordingly:

```python
# finding_extractor.py — format detection logic
if "FINDINGS" in headers and "IMPRESSION" in headers:
    format_type = "A"  # Structured CT/MRI
elif "IMPRESSION" in headers and "FINDINGS" not in headers:
    format_type = "B"  # Impression-only X-ray
elif multiple region headers detected (LEFT/RIGHT):
    format_type = "C"  # Multi-region study
```

- **Format A**: Extract from FINDINGS section, cross-validate with IMPRESSION. Prevents duplication.
- **Format B**: IMPRESSION is the primary extraction target — it contains all clinically relevant findings in prose.
- **Format C**: Extract from each per-region paragraph individually. The critical failure mode is the LLM collapsing 12 paragraphs into 5 summary findings instead of extracting ~40 individual entities.

### 1.2 Rule Extractor Design

62 regex patterns organized by anatomical category:

| Category | Patterns | Design Principle |
|----------|----------|-----------------|
| Pulmonary (8) | pneumothorax, pleural_effusion, pulmonary_embolism, consolidation, atelectasis, pulmonary_nodule, ground_glass_opacity, interstitial_opacity | High-specificity compound forms only |
| Cardiovascular (5) | cardiomegaly, pericardial_effusion, aortic_aneurysm, aortic_dissection, atherosclerosis | Anatomically specific |
| Hepatobiliary (4) | hepatic_metastasis, ascites, hepatic_cyst, hepatic_steatosis | Liver-focused |
| GI (6) | bowel_obstruction, colitis, appendicitis, diverticulitis, hernia, bowel_perforation | Acute abdominal |
| Renal (3) | hydronephrosis, renal_cyst, renal_mass | Kidney-focused |
| Osseous/MSK (8) | fracture, degenerative_changes, osteopenia, osteoporosis, compression_fracture, spondylolisthesis, scoliosis, disc_bulge | Skeletal |
| Neuro (8) | glioblastoma, white_matter_changes, midline_shift, hydrocephalus, leptomeningeal_enhancement, dural_enhancement, ring_enhancing_lesion, periventricular_lesion | Brain-specific |
| Breast (6) | birads_assessment, architectural_distortion, skin_thickening, nipple_retraction, chest_wall_invasion, non_mass_enhancement | Mammography-specific |
| Lymph (1) | lymph_node (requires size modifier) | Always requires context |
| Other (16) | nodule, mass, metastasis, edema, cyst, calcification, atrophy, fibrosis, hemorrhage, effusion, abscess, necrosis, thrombus, stenosis, aneurysm, scar | General radiology |

**NegEx implementation:**
- Pre-negation window: 80 characters before the match
- Post-negation window: 50 characters after the match
- Negation triggers: "no", "without", "absence of", "no evidence of", "negative for", "rule out", "resolved", "status post"
- Exclusion: Routine normals ("no appendicitis" in knee X-ray) are dropped. Oncologic/vascular/traumatic negatives are kept.

### 1.3 LLM Extractor Design

The LLM extractor receives:
1. The cleaned report (FINDINGS + IMPRESSION sections)
2. A 450-line system prompt with 14 extraction rules
3. Format detection result (A/B/C)
4. Brief instructions to output structured JSON matching `ExtractionOutput` schema

**Caching:**
```
cache_key = hashlib.sha256(report_text.encode()).hexdigest()
cache_version = "ext_v6"
full_key = f"{cache_version}:{cache_key}"
```
- Same report + same version → cache hit (zero LLM cost)
- Bumping `CACHE_VERSION` forces full re-extraction (needed when prompts or models change)

**Validation:**
```python
class ExtractionOutput(BaseModel):
    findings: List[FindingOutput]
    
class FindingOutput(BaseModel):
    entity_name: str
    is_negated: bool = False
    measurement_mm: Optional[float] = None
    certainty: str = "present"  # present, suspected, equivocal, absent
    body_region: Optional[str] = None
    laterality: Optional[str] = None  # left, right, bilateral, midline
    span_start: int = -1
    span_end: int = -1
```

### 1.4 Merge Strategy

After both tiers run independently:

```
Pass 1 — Span overlap:
  For each pair of (rule_entity, llm_entity):
    if character_span_overlap(a, b) ≥ 0.5:
      keep LLM entity (higher recall), discard rule entity

Pass 2 — Jaccard dedup:
  For each pair within merged set:
    if token_jaccard(a, b) ≥ 0.70:
      keep the more specific entity, discard the other
```

---

## 2. Entity Grounding Cascade

```
Input: entity_name = "right pleural effusion"

Tier 1 — TF-IDF (≥0.85 threshold):
  Query: "right pleural effusion"
  Match: "pleural effusion" (RID4211) — score 0.91 ✓
  → Return RID4211, method="tfidf"

Tier 2 — FAISS/BiomedBERT (≥0.80 threshold):
  Only reached if Tier 1 fails
  Query embedding: [0.234, -0.567, ..., 0.891]
  Top match: "pleural effusion" (RID4211) — cosine 0.87 ✓
  → Return RID4211, method="vector"

Tier 3 — LLM fallback:
  Only reached if both Tier 1 and Tier 2 fail
  Prompt: "Find the best RadLex ID for 'right pleural effusion'"
  → Return best RID guess, method="llm"
```

**Alias expansion:** LLM-generated surface-form variants loaded at startup for high-priority concepts (e.g., "fluid in pleural space" → "pleural effusion"). Stored in `expanded_aliases.json`.

---

## 3. Fact Store Operations

### 3.1 Append

```python
def append_grounded_finding(self, finding, report_meta):
    # 1. Check if entity already exists (same RID or name Jaccard ≥ 0.93)
    existing = self._find_matching_entity(finding.radlex_id, finding.entity_name)
    
    # 2. Create new entity or reuse existing
    if existing:
        entity = existing
    else:
        entity = EntityNode(entity_id=generate_id(), ...)
        self.entities[entity.entity_id] = entity
    
    # 3. Append event (never modify existing events)
    event = Event(
        event_id=generate_id(),
        entity_id=entity.entity_id,
        date=report_meta.date,
        report_id=report_meta.report_id,
        measurement_mm=finding.measurement_mm,
        certainty=finding.certainty,
        is_negated=finding.is_negated,
        modality=report_meta.modality,
        span_start=finding.span_start,
        span_end=finding.span_end,
    )
    entity.events.append(event)
```

### 3.2 Merge Safety (G4 Gate)

`merge_entities_by_radlex()` collapses entities sharing the same RadLex ID. The laterality guard prevents unsafe merges:

```python
def _has_conflicting_laterality(self, entity_a, entity_b):
    """Check if two entities have incompatible laterality."""
    laterality_a = extract_laterality(entity_a.canonical_name)  # left/right/bilateral/none
    laterality_b = extract_laterality(entity_b.canonical_name)
    
    if laterality_a == "left" and laterality_b == "right":
        return True  # Block merge
    if laterality_a == "right" and laterality_b == "left":
        return True  # Block merge
    if laterality_a == "bilateral" and laterality_b in ("left", "right"):
        return True  # Block merge
    if laterality_b == "bilateral" and laterality_a in ("left", "right"):
        return True  # Block merge
    # Both bilateral → allow
    # One none + other any → allow (likely same entity, just different mention precision)
    return False
```

Also checks body region and anatomical subsite ("left lower lobe" vs "left upper lobe") before merging.

### 3.3 Normalizer Passes

```
Before normalization (~37 reports):                  After normalization:
  right_pleural_effusion  (R1)                        pleural_effusion
  pleural_effusion        (R5)                        ├── R1: 12mm, CT
  pleural_effusion_right  (R12)                       ├── R5: 15mm, CT
  right_pleural_effusion  (R18)                       ├── R12: 8mm, resolved
  pleural_effusion_r      (R24)                       ├── R18: 18mm, progressed
  right_pleural_effusion  (R30)                       └── R30: 22mm, CT
```

Pass 1 (token-majority, threshold 0.70): Groups "right_pleural_effusion" and "pleural_effusion_right" (Jaccard ≈ 0.80 after word-order invariant matching).

Pass 2 (deterministic, threshold 0.85-0.88): Groups "pleural_effusion" and "pleural_effusion_right" (SequenceMatcher ≈ 0.83 but token Jaccard ≥ 0.85 → boosted).

Pass 3 (LLM pair resolution): For ambiguous pairs like "pulmonary_nodule" vs "lung_nodule", asks the LLM whether they refer to the same clinical concept.

---

## 4. RECIST 1.1 Engine

### 4.1 Target Lesion Selection

```
Rules (deterministic):
1. Entity must have a measurement_mm value
2. Must be ≥ 10mm (or ≥ 15mm for lymph nodes)
3. Must be marked as a target lesion (oncologic context required)
4. Max 5 lesions per organ
5. Max 10 lesions total

Selection priority:
  Lesions with consistent measurements across reports
  → Larger lesions (dominant)
  → Lesions with modality confirmation (CT > MRI > X-ray)
```

### 4.2 SLD Tracking

```python
def compute_sld(self, fact_graph):
    targets = self.select_target_lesions(fact_graph)
    timepoints = {}  # report_date → total_sld
    
    for entity in targets:
        for event in entity.events:
            if event.measurement_mm is not None:
                date = event.date
                timepoints[date] = timepoints.get(date, 0) + event.measurement_mm
    
    # Track nadir
    nadir = min(timepoints.values())
    
    return timepoints, nadir
```

### 4.3 Classification Thresholds

```
For each timepoint after baseline:

PD (Progressive Disease):
  SLD_current ≥ nadir × 1.20  AND  absolute_increase ≥ 5mm
  OR any new lesion detected anywhere

PR (Partial Response):
  SLD_current ≤ baseline × 0.30

CR (Complete Response):
  All target lesions disappeared (measurement = 0 or absent)
  AND no new lesions

SD (Stable Disease):
  None of the above conditions met
```

### 4.4 Non-Target Assessment

For non-target lesions (qualitative only):
- LLM reads the progression narrative for "unequivocal progression" language
- Output: progression_detected (bool), evidence (str), confidence (float)
- Only used for non-measurable disease (e.g., peritoneal carcinomatosis, bone metastases)

---

## 5. Negation Policy

Three-tier filtering after extraction:

| Tier | Category | Action | Examples |
|------|----------|--------|----------|
| **Keep** | Oncologic | Retain | "no evidence of malignancy", "no metastatic disease" |
| **Keep** | Vascular | Retain | "no pulmonary embolism", "no dissection" |
| **Keep** | Traumatic | Retain | "no fracture", "no acute hemorrhage" |
| **Drop** | Routine normal | Discard | "no appendicitis", "no hydronephrosis" in a non-renal study |
| **Drop** | Generic normal | Discard | "normal bowel gas pattern", "unremarkable" |

Rationale: For cancer patients, "no evidence of metastasis" is clinically significant. "No appendicitis" on a chest X-ray is noise.

---

## 6. Clinical Dimensions Analysis

For each entity, computes across all events:

**Certainty trajectory:**
- Detects patterns like `suspected → confirmed → treated → resolved`
- Labels: suspected, confirmed, equivocal, resolved, progressed, stable
- Useful for identifying lesions that were initially uncertain but later confirmed

**Modality coverage:**
- Tracks which modalities observed each entity (CT, MRI, PET, X-ray, Ultrasound, Mammography)
- Cross-modality confirmation: finding observed on 2+ modalities → higher confidence

---

## 7. Evaluation Methodology

### 7.1 Soft Jaccard F1

```python
def compute_entity_f1(predicted_entities, gold_entities, threshold=0.5):
    # 1. Normalize: snake_case, strip qualifiers, lowercase
    # 2. For each (pred, gold) pair, compute token Jaccard
    # 3. Match if Jaccard >= threshold
    # 4. Hungarian-style optimal matching (each entity matches at most one)
    
    matches = []
    for pred in predicted:
        for gold in gold_entities:
            jaccard = token_jaccard(normalize(pred), normalize(gold))
            if jaccard >= threshold:
                matches.append((pred, gold, jaccard))
    
    # Greedy assignment: sort by score, assign highest first
    assigned_preds, assigned_golds = set(), set()
    tp = 0
    for pred, gold, _ in sorted(matches, key=lambda x: -x[2]):
        if pred not in assigned_preds and gold not in assigned_golds:
            tp += 1
            assigned_preds.add(pred)
            assigned_golds.add(gold)
    
    fp = len(predicted) - tp
    fn = len(gold_entities) - tp
    precision = tp / (tp + fp) if (tp + fp) > 0 else 0
    recall = tp / (tp + fn) if (tp + fn) > 0 else 0
    f1 = 2 * precision * recall / (precision + recall) if (precision + recall) > 0 else 0
    
    return {"precision": precision, "recall": recall, "f1": f1}
```

### 7.2 Normalization Pipeline

Before matching, entity names go through:
1. **Snake_case conversion**: "Right Upper Lobe Mass" → "right_upper_lobe_mass"
2. **Qualifier stripping**: Remove "suspicious", "highly", "diffuse", "scattered", "mild", "moderate", "severe", "new", "increased", "stable", "chronic", "acute", "developing"
3. **Synonym normalization**: "mass" ↔ "lesion", "node" ↔ "lymph_node", "effusion" ↔ "fluid"
4. **Anatomical stop tokens**: Prevent false matches from stop words ("the", "and", "or", "with", "without", "left" when it means remaining not anatomical)

### 7.3 Gold Standard Quality

| Patient | Cancer | Gold Entities | Human Reviewed | RID Coverage |
|---------|--------|---------------|----------------|--------------|
| 10000935 | Lung | 44 | Yes | 100% |
| 10016197 | Colon | 27 | No (LLM) | 96% |
| 19540374 | Lung | 66 | No (LLM) | 99% |
| 11392257 | Breast | 48 | No (LLM) | 95% |
| 10511269 | Brain | 51 | No (LLM) | 87% |

---

## 8. Infrastructure

### 8.1 LLM Routing

```
Routine/cheap model: openai/gpt-5-mini
  Used for: judge evaluation, gold generation, non-target assessment, GC rendering

High-quality model: openai/gpt-5.1
  Used for: extraction (primary tier)

Fallback on malformed JSON: Temperature=0 retry
```

All calls go through OpenRouter. No direct API calls to OpenAI/Anthropic.

### 8.2 Cache Architecture

```
outputs/cache/
├── ext_v6:{sha256} → ExtractionOutput (JSON)   LLM extraction cache
└── grounding_cache.json                          Grounding decision cache
```

Cache rules:
- Extraction cache: Keyed by SHA256 of report text + cache version. Cleared when `CACHE_VERSION` is bumped.
- Grounding cache: Keyed by (surface_form, context_hash). Persists indefinitely but can be rebuilt.
- No cache for normalizer or RECIST (deterministic, fast enough to recompute).

### 8.3 Test Suite

155+ tests across 21 test files:

| Area | Tests | What's Covered |
|------|-------|----------------|
| Rule extraction | 56 | All 62 patterns, negation, boundary conditions |
| RECIST engine | 22 | PD/PR/SD/CR, edge cases, eligibility |
| Integration (E2E) | 9 | Full extraction → fact store → RECIST |
| Fact store | 7 | Append, merge, serialize, hierarchy |
| Entity grounding | 10 | TF-IDF, fuzzy, cache hits |
| Vector grounding | 8 | FAISS retrieval (skipped if model not installed) |
| Other | ~43 | LLM clients, prompts, GC renderer, API, etc. |

Run with: `python -m pytest tests/ -v`

---

## 9. Current Mission Gates

| Gate | File Scope | Key Risk |
|------|-----------|----------|
| G1: Baseline snapshot | `.eval_snapshot/` only | LLM non-determinism (±0.02 drift possible) |
| G4: Laterality guard | `fact_graph/fact_store.py` | Over-blocking legitimate merges |
| G2: Ablation isolation | `scripts/run_ablation.py` | Configuration bleed between conditions |
| G3: Consensus gold | `evaluation/manual_annotations/gold_*.json` | 3-model disagreement > 15% of entities |
| G5: Span provenance | `fact_graph/fact_store.py` | Recovery algorithm misses correct spans |

Enforced order: G1 → G4 → G2 → G3 → G5. No gate may be skipped.

---

## References

- **RadGraph**: Jain et al., NeurIPS 2021 — Entity extraction from chest X-rays
- **RECIST 1.1**: Eisenhauer et al., Eur J Cancer 2009 — Standardized tumor response criteria
- **RadLex**: RSNA — Radiology lexicon with ~50k concepts
- **MIMIC-IV**: Johnson et al., Scientific Data 2023 — EHR dataset used for reports
- **NegEx**: Chapman et al., JAMIA 2001 — Negation detection algorithm
- **BiomedBERT**: Lee et al., ACL 2020 — Biomedical language model
