# ICMLA 2027 Experimental Checklist

**Project:** Local, Evidence-Guided Small Language Models for Calibrated Single-Cell Annotation Across Pediatric Cancers  
**Target Venue:** ICMLA 2027 (IEEE Proceedings, Double-Blind)  
**Cohorts:** Neuroblastoma (`SCPCP000004`) and Osteosarcoma (`SCPCP000023`)

---

## Phase A: Lock the Neuroblastoma (`SCPCP000004`) Core

### 1. Donor-Grouped Calibration (11-Fold CV)
- [ ] Run the frozen uncertainty-aware prompt and untuned checkpoint once per case on the 71 supported training clusters (11 contributing donors).
- [ ] In each of the 11 folds, hold out all clusters from one donor and rebuild retrieval percentiles without that donor.
- [ ] Fit a regularized logistic curve relating the composite score to broad-lineage agreement, weighting donors equally.
- [ ] Compare out-of-fold Brier loss against the raw composite score and a constant training agreement baseline.
- [ ] Record the number of mismatches and flag any single-outcome folds.
- [ ] Refit on the training set and apply once to the 21 stored development responses with corrected branch probabilities (keeping thresholds and independent caution flags fixed).

### 2. Parity & Selective-Prediction Baselines
- [ ] Compare SLM Accept / Review / Abstain routing against direct centroid, neighbor, and marker rules under equal review budgets.
- [ ] Report paired changes, donor effects, failure modes, and risk-versus-coverage curves.
- [ ] Include the logistic regression parity check to document non-inferiority on broad-lineage accuracy while highlighting structured evidence and abstention gains.

### 3. Four-Model Matrix (Zero-Shot RAG)
- [ ] Evaluate all four models through the identical constrained JSON grammar and exact branch-probability scorer:
  - [ ] Gemma 4 E4B
  - [ ] Nemotron 3 Nano 4B
  - [ ] Gemma 4 31B
  - [ ] Nemotron 32B
- [ ] *(Optional)* Test `CellGemma E4B` or `Gemma 4 26B A4B (MoE)` as additional zero-shot efficiency data points.
- [ ] *(Optional)* If fine-tuning Gemma 4 E4B with LoRA, repeat across multiple seeds and evaluate whether it closes the gap to untuned 31B/32B models on Brier loss, ambiguous clusters, and citation faithfulness.
- [ ] Keep the 4 reserved Neuroblastoma donors strictly untouched until the primary comparison is frozen.

### 4. High-Value ML Diagnostics
- [ ] **Uncertainty ablation:** Compare (a) verbalized/self-reported uncertainty, (b) exact decoder branch probabilities, and (c) the retrieval-grounded composite score across all development clusters.
- [ ] **Automated citation faithfulness audit:** Programmatically verify whether every evidence key cited in each JSON output genuinely supports the predicted lineage (e.g., positive logFC, non-missing panel value, matching atlas neighbor) rather than merely passing schema validation.

---

## Phase B: Port to Osteosarcoma (`SCPCP000023`)

### 1. Decouple Engine from Disease Module
- [ ] Keep the core engine identical (DuckDB input/target separation, FAISS/cosine RAG retrieval, dynamic grammar-constrained JSON decoding, exact branch-probability extraction, donor-grouped calibration).
- [ ] Swap only the disease module: replicate the public OpenScPCA osteosarcoma / built-in consensus annotation pipeline on downloaded Portal data, along with the osteosarcoma marker panel and label ontology.

### 2. Donor-Level Splits & Unresolved Clusters
- [ ] Partition `SCPCP000023` strictly by donor into training, development, and held-out test splits.
- [ ] Apply doublet filtering, broad-lineage support cutoffs, and marker screens consistently.
- [ ] Retain unresolved clusters explicitly for deferral evaluation (mirroring the 40 unresolved Neuroblastoma clusters).
- [ ] Stratify error analysis by lineage, capture method (single-cell vs. single-nucleus), marker availability, and donor.

### 3. Controlled Perturbation Stress Tests
- [ ] Select a subset of supported clusters from both `SCPCP000004` and `SCPCP000023`.
- [ ] Introduce controlled evidence degradation:
  - [ ] Drop top lineage markers.
  - [ ] Inject conflicting neighbor signals.
  - [ ] Remove the true cell type from the candidate list (simulating an unseen tumor state).
- [ ] Measure how reliably the Accept / Review / Abstain policy catches degraded cases compared to direct retrieval rules.

---

## Phase C: Final Frozen Evaluation & Submission Prep

### 1. Independent Confirmation
- [ ] Freeze the primary comparison, prompts, thresholds, and calibration curves before unsealing held-out data.
- [ ] Evaluate once on the 4 reserved Neuroblastoma donors (`SCPCP000004`).
- [ ] Evaluate once on the held-out Osteosarcoma donors (`SCPCP000023`).
- [ ] Report coverage, broad-lineage Macro-F1, Brier loss, risk-coverage, and disposition of unresolved clusters separately.

### 2. Compute & Reproducibility Audit
- [ ] Measure end-to-end wall-clock time and memory across reference setup, retrieval, constrained decoding, and fallback routing.
- [ ] Package reviewed source code and synthetic example packets without exposing credentials, donor-level private records, or restricted artifacts.
- [ ] Verify data and model licenses (ScPCA, OpenScPCA, Gemma 4, Nemotron).
- [ ] Prepare anonymized IEEE manuscript and verify ICMLA 2027 formatting and submission deadlines.