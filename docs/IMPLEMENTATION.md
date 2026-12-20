# ICMLA 2027 implementation record

**Snapshot through Phase 2 prompt validation · SCPCP000004 · Pediatric neuroblastoma**

The project asks whether a small language model (SLM) can use reproducible expression summaries and retrieved reference evidence to annotate cell clusters, recognize uncertainty and defer difficult cases. The intended user is a researcher who can choose a dataset, supply domain knowledge and inspect the evidence behind a decision without rebuilding the analysis pipeline.

**Current stopping point.** The original three-arm feasibility pilot ran. The new evidence-guided study has 122 packets and three validated prompt variants. No Phase 2 SLM inference, tuning or calibration has occurred. The last reference extraction runtime was shut down. The next scientific decision is how to score fine-type predictions against broad computational targets.

This document supersedes the implementation status in the [original research brief](../README.md). It preserves the distinction between measured results, implemented rules and proposed experiments. It authorizes no compute, purchases, test access or submission.

## 1. What exists

| Component | Status | Evidence |
|---|---|---|
| Colab access, Drive inputs, pinned OpenScPCA environment | Used | Both archives accessible, first donor completed in smoke and full modes |
| Computational annotation and aggregation | Completed on training and development | 16 donors, 17 libraries, 122 clusters |
| Broad-lineage feasibility pilot | Completed once | 71 training examples, 11 scored development examples |
| Local DuckDB knowledge base | Built and checked | Full audit database and separate evidence-only database |
| NBAtlas signatures and retrieval | Built and checked | 359,793 cells, 42,413 genes, 24 fine types, 12 broad atlas types |
| Evidence packets and prompt contracts | Built and checked offline | 101 training and 21 development packets, 366 prompt renderings |
| Three-prompt inference and selective classification | Pending | Synthetic fixtures only |
| Independent evaluation and IEEE paper | Pending | Four reserved donors remain outside this study's completed runs |

### Architecture

```text
ScPCA processed and merged R objects     NBAtlas v3
                |                            |
                +---- OpenScPCA reference ---+---- atlas signatures and indexes
                              |                                |
                   cell calls and posteriors                   |
                              |                                |
Expression clusters ---- ID joins ---- audit DuckDB            |
         |                              |                      |
         +---- evidence-only DuckDB     +---- scoring key      |
                        |                   (kept separate)    |
                        +---------- retrieval -----------------+
                                        |
                                 evidence packets
                                        |
                         three prompts and JSON contracts
                                        |
                     planned SLM runs, calibration and scoring
```

The model receives a rendered view of one cluster. Only the evaluator should have access to the target key. Retrieval uses atlas annotations and can reproduce biases in the reference workflow. This is a reference-assisted experiment.

## 2. Data, infrastructure and boundaries

- The primary project is [ScPCA SCPCP000004](https://scpca.alexslemonade.org/projects/SCPCP000004). The existing study selected 20 eligible donors. The working partition is 12 training, four development and four reserved. Keep libraries, clusters and derived records with their donor. Counts of cells or clusters do not increase the number of independent patients.
- The current work reused expression-only, sample-specific Leiden clusters, membership, UMAP coordinates, doublet flags and differential-expression summaries from the earlier GTC workspace. Historical GTC outcomes informed research choices. Verify prior exposure before describing any reserved cohort as confirmatory. Prefer a genuinely unused cohort for confirmation.
- The R pathway preserves the original upstream implementation. The two source files in Drive under `ICMLA2027/source` are `SCPCP000004_processed_R.zip` and `SCPCP000004_merged_R.zip`. Samples in the merged object were not integrated. Reading that object for subsetting can load the whole object into memory. Only selected queries were used for annotation. The later local builders use split-specific inputs.
- Colab MCP was configured with OAuth. Drive access used a service account shared on the two archives, the Google Cloud CLI and short-lived impersonation via IAM Credentials. A CPU access check preceded the high-memory CPU jobs. Credentials, tokens, project-specific IAM details and runtime connection information stay outside the repository.
- Colab handled reference preparation, transfer and the GPU pilot. Local Python handled aggregation, storage, retrieval, validation and prompt design. Results were copied back and checked before runtime cleanup. The repository contains the [one-donor notebook](../notebooks/01_OpenScPCA_One_Donor.ipynb). Later local tools and private outputs are inventoried in section 9.

## 3. Phase 1 — computational reference

### 3.1 Reproduction choices

The [OpenScPCA module](https://github.com/AlexsLemonade/OpenScPCA-analysis/tree/66257cdcfb81a06cc13fdd98d58359119f0edf5a/analyses/cell-type-neuroblastoma-04) was pinned at revision `66257cdcfb81a06cc13fdd98d58359119f0edf5a`. The run manifest records workflow v0.9.3. The notebook pins the v0.2.4 Linux image by SHA-256 digest `747c51c0261e35c5c63a18ef36436f35221f1b580d47183a3ebaef3809b1bb5e`.

1. Check sample and library membership and require unique, reconcilable cell IDs. Extract the relevant processed object and subset the merged SingleCellExperiment.
2. Fetch the image with Skopeo, unpack with umoci and use native Linux chroot. This replaced a PRoot startup failure. Resolve versioned Mendeley NBAtlas v3 downloads and verify size and SHA-256 before use.
3. Classify processed libraries with SingleR. Retain raw and pruned labels and the score margin. Fit scVI/scANVI on the reference and perform scArches transfer independently per query donor.
4. Apply the upstream reconciliation chunks with the 0.75 scANVI posterior cutoff, SingleR calls, ScPCA consensus, family mappings and neuroendocrine exception. Keep Unknown when rules do not resolve the cell. Preserve ontology and tumor classification outputs where available.
5. Export predictions, final assignments, counts, scripts, settings, checksums and logs. Check every ID against the query. The study reproduces computational annotations and has no newly established specialist ground truth.

### 3.2 One-donor comparison

The same 330 IDs, source hashes, software and reconciliation rules were used for both runs. The testing flag changed the reference preparation.

| Cell-level measure | Smoke | Full NBAtlas |
|---|---:|---:|
| Assigned | 133 (40.3%) | 307 (93.0%) |
| Unknown | 197 (59.7%) | 23 (7.0%) |
| scANVI posterior ≥0.75 | 52 | 323 |
| SingleR retained | 321 | 316 |

Of 197 smoke Unknowns, 178 were below the posterior threshold. The full run resolved 176 previously unknown cells, left 21 unknown and moved two previously assigned cells to Unknown. Twenty of the final 23 Unknowns passed the posterior threshold. Reconciliation still mattered. This comparison justified using the full reference without lowering the threshold. It measures assignment coverage.

### 3.3 Scaling and caching

The first full run exported predictions without fitted weights. For the five-donor stage, one fresh fit served the four new donors and the first donor's original output was preserved. The cache included the SingleR RDS, ordered variable-gene list and scANVI model with reference AnnData. The next seven training donors and four development donors reused the verified cache. Each query started from the reference weights. No adapted query was used to initialize another donor.

Check file digests, gene-symbol order, variable genes and label vocabulary before reuse. Classify each library separately and combine libraries from the same sample for donor-level transfer when appropriate. The notebook itself does not automatically restore this later cache.

| Cumulative stage | Eligible observations | Clusters | Marker-supported |
|---|---:|---:|---:|
| One training donor | 318 | 6 | 6 |
| Five training donors | 16,542 | 47 | 40 |
| Twelve training donors | 41,406 | 101 | 71 |
| Four development donors, separate | 13,674 | 21 | 11 |

### 3.4 Cluster target and marker screen

Join library-prefixed cell IDs to frozen membership. Exclude previously flagged doublets. Map cell calls to endothelial, myeloid, T lymphoid, NK, B lymphoid, neuronal/neuroendocrine, Schwann/glial, stromal/mesenchymal or erythroid. Unknown and Immune cycling contribute only to the denominator. A lineage must account for at least 80% of all eligible observations in a cluster. This is separate from the cell-level 0.75 cutoff.

The exploratory marker screen was defined after the first donor. Require at least two target markers detected in ≥10% of observations each. In addition, one must exceed detection in the rest of that sample by ≥5 percentage points, or two must each reach ≥50% within the cluster. Flag a second lineage when two of its markers each reach ≥20% detection and ≥10 points enrichment. Flag clusters under 25 observations. Neither flag automatically changes a label. Missing or ambiguous genes are excluded. Shared expression inputs limit the independence of this screen.

| Partition | Processed | Doublets excluded | Eligible | Below 80% | Marker review | Supported |
|---|---:|---:|---:|---:|---:|---:|
| Training | 46,614 | 5,208 | 41,406 | 24 | 6 | 71 |
| Development | 15,482 | 1,808 | 13,674 | 9 | 1 | 11 |
| Total | 62,096 | 7,016 | 55,080 | 33 | 7 | 82 |

The 71 training examples came from 11 donors and contained 32,814 observations. Their lineage counts were 31 neuronal/neuroendocrine, 12 endothelial, nine myeloid, seven stromal/mesenchymal, seven Schwann/glial, three T and two B. The 11 development targets came from three donors and contained 10,644 observations. All 40 cases outside this supervised subset remain available for uncertainty analysis.

## 4. Phase 1 — three-arm pilot

The question was whether adaptation improves broad-lineage agreement on selected examples. Both input representations used 30 ranked genes with scores and detection fractions plus 43 measured panel genes with detection and mean log expression. The scoring key stayed local. Donors, case IDs and exact feature packets were disjoint across the two partitions.

| Arm | Matches | Macro-F1 | Equal-donor agreement | Fit time | Mean prediction |
|---|---:|---:|---:|---:|---:|
| L2 logistic regression | 11/11 | 1.000 | 100% | 0.33 s | 0.44 ms |
| Untuned Nemotron 4B | 5/11 | 0.167 | 30.6% | — | 71.74 ms |
| Nemotron 4B with LoRA | 11/11 | 1.000 | 100% | 141.83 s | 81.40 ms |

- Logistic regression used 3,443 training-fitted numeric features, inverse hyperbolic sine on Wilcoxon scores, LBFGS, C=1, one CPU thread and no class weighting or parameter search.
- Both SLM arms used [NVIDIA Nemotron 3 Nano 4B BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16) revision `dfaf35de3e30f1867dd8dbc38a7fc9fb52d3914f` on one A100 80 GB. Identical prompts scored seven fixed next-token letters, thinking disabled, 4,096-token limit and 90-second timeout. There were no failures. Choice-normalized scores were uncalibrated.
- The new LoRA adapter used rank 16, alpha 32, dropout 0.05, seed 20261101, frozen base, AdamW, two warmup updates and peak learning rate 0.0001. Three epochs with effective batch size eight yielded 27 updates. Full-vocabulary loss on the target letter fell from 1.363 to 0.730 to 0.238. Peak training allocation was 8.50 GiB. The environment used Python 3.13, PyTorch 2.10.0+cu130, Transformers 4.53.0 and PEFT 0.17.1.
- Macro-F1 averaged classes with development support. Three training lineages had no development targets. Six of the eleven examples came from one donor. GPU prediction used warmed sequential forward passes and CPU prediction used batched vectorization. Timings exclude setup and reference production.

**Interpretation.** LoRA gained six matches over the base and tied logistic regression. The pilot provides no evidence of superiority over the simpler comparator. One seed, three contributing donors and marker-based selection constrain generalization. The next study asks whether richer evidence helps researchers recognize ambiguity, including cases excluded here.

## 5. Phase 2 — structured knowledge base

The local builder uses allowlisted training and development inputs, checks source fingerprints and stages the databases before replacement. The full DuckDB file supports audit and scoring. The separate evidence file contains only six tables. Stable case IDs resolve repeated cluster numbers across samples.

| Data | Grain and contents | Visibility |
|---|---|---|
| Samples and libraries | 16 samples, 17 libraries, capture, QC, configuration and provenance | Reduced sample table only in evidence |
| Clusters and membership | 122 clusters, counts, median UMI and detected genes, small-cluster flags, sample-specific UMAP | Eligible membership only in evidence |
| Ranked markers | 6,100 rows, within-sample Wilcoxon ranks 1–50, fold change, detection, p-values, original top-30 rank | Both |
| Expression panel | 5,368 rows, 44 positions per cluster, detection and mean log expression | Both |
| Variable genes | 32,000 sample-level entries with dispersion statistics | Both |
| Reference predictions | 62,096 rows plus 1,490,304 scANVI class probabilities | Audit only |
| Annotation and marker evidence | 122 cluster decisions and 4,880 marker records | Audit only |
| Provenance and pilot | 16 reference runs, two protocols, 338 source records, three model summaries and 33 predictions | Audit only |

The builder checked ID coverage, membership, input hashes, label distributions and posterior normalization within 0.00001. All target votes and screening decisions reproduced. Among eligible observations 4,697 were Unknown, 1,174 had pruned SingleR calls and 911 fell below the scANVI threshold. These categories overlap.

### Data gaps

- RGS5 had duplicate symbols, leaving 122 explicit nulls. Of 5,246 measured panel entries, 2,096 were zeros. Preserve this distinction. Resolve duplicate symbols with a versioned stable-ID mapping.
- Of 6,100 ranked rows, 218 across 89 clusters lacked symbols, including 127 in the original top 30. Retain the 100 distinct underlying IDs. A further 5,542 variable-gene rows lacked symbols.
- Full query expression vectors, arbitrary negative-marker rankings, pathways and cluster stability were not exported. Sample variable-gene statistics cannot substitute for cluster expression. A wider query requires regeneration from split-restricted counts.
- Clinical stage, site, treatment, age, sex and molecular subgroup are absent from the current query snapshot. Check availability and permitted use before adding them. Full SingleR score vectors and per-cell intermediate consensus calls were also unavailable.
- File separation protects against accidental use of target columns. Future inference should run with access only to rendered inputs and required model files. Keep the evaluator, label keys and full database separate.

## 6. Phase 2 — NBAtlas reference and search

### Extraction and verification

Colab extracted the full NBAtlas v3 Seurat RNA counts and TumorZoom membership using the pinned R environment. The export contains 359,793 cells, 42,413 genes, 68 patient identifiers, seven studies and 1,521 strata defined by patient, sample, study, assay, fine type and broad type. TumorZoom matched 126,872 cells. The full atlas supplied the type labels.

For each cell, divide each raw count by the full RNA total, multiply by 10,000 and apply natural log1p. Sum these values and count positive detections by stratum. Divide pooled sums by cell counts to obtain cell-weighted type means. The export includes gene orders, group sizes, row maps, per-cell panel values and count fingerprints.

Stored RNA totals differed from raw totals for 16,194 cells. Recomputed totals were used. The first extraction stopped on explicit sparse zeros. Removing 361,027 stored zeros left 570,327,499 positive entries and retained every cell. The local reference-only 2,000-gene AnnData cache matched Colab cell order, labels, per-cell count sums and index-weighted sums. Grouped detections and expression sums agreed. SHA-256 checks covered the export.

### Retrieval contract

| Search | Implementation | Returned evidence |
|---|---|---|
| Type profiles | L2-normalized means and exact cosine over matched genes | Five fine and five broad candidates, scores and fine-type margin |
| Individual cells | Exact FAISS inner product on unit vectors, row maps and merged shard results | 20 neighbors, fine votes, patient and study provenance, diversity and boundary tie |
| Marker overlap | Weighted Jaccard on positive detection differences normalized to sum to one | Up to five positive matches, supporting symbols and measured zeros |

The centroid spaces cover the 43-gene panel, 2,000 variable genes and all 42,413 genes. The cell indexes cover the panel and 2,000 genes. Only the 43-gene panel currently matches complete cluster-level queries. The cell index excludes 31,401 zero-norm panel profiles, leaving 328,392. All cells are present in the 2,000-gene index.

For each fine type, select up to 50 genes with the largest positive detection differences versus the rest of the atlas and at least 10% detection in type. The resulting vocabulary spans 602 symbols. For queries use named atlas genes among the top 50 with positive fold change and positive detection difference, taking the maximum difference per symbol. The overlap score divides the sum of minimum weights by the sum of maximum weights. Absence from a ranked list does not imply zero expression.

### Internal benchmark

Hold out one atlas patient at a time. Construct patient × fine-type means for groups with at least 20 cells. Search centroids formed from the remaining patients. All 568 eligible groups were evaluable in each space.

| Space | Top 1 | Top 5 |
|---|---:|---:|
| 43 measured genes | 452/568 (79.6%) | 554/568 (97.5%) |
| 2,000 variable genes | 442/568 (77.8%) | 545/568 (96.0%) |
| Full gene set | 405/568 (71.3%) | 524/568 (92.3%) |

The panel led this internal comparison. Atlas labels defined the query groups and variable genes were selected on the full atlas. These numbers measure reference retrieval only. An atlas-to-project patient overlap audit remains open. Distinct naming systems alone cannot establish independence.

## 7. Phase 2 — enriched evidence packets

One JSONL record per cluster contains version, case ID, split and evidence. Evidence includes cluster context, 50 ranked genes, panel values with explicit missingness, type candidates, 20 neighbor rows, vote counts, patient diversity, marker matches and diagnostics. Fine candidates also list shared markers, measured zeros and depleted ranked markers. Cluster targets, reference pipeline votes for the query and pilot results are excluded.

| Check | Training | Development | Total |
|---|---:|---:|---:|
| Packets with five fine candidates and 20 neighbors | 101 | 21 | 122 |
| Any positive marker overlap | 97 | 21 | 118 |
| Five positive marker candidates | 55 | 10 | 65 |
| Centroid leader outside leading neighbor vote | 16 | 6 | 22 |
| Marker leader differs from centroid | 30 | 9 | 39 |
| Near tie at neighbor ranks 20 and 21 | 10 | 4 | 14 |

These diagnostics overlap. One training cluster had no qualifying markers and three had no positive overlap. The median top-20 neighborhood included seven reference patients. The tie tolerance was 0.000001. Re-read checks covered split membership, unique case IDs, eligible counts, ranks, gene availability, votes, patient diversity and marker scores. FAISS scores matched exhaustive dot products for all 122 panel queries and 12 variable-gene probes.

**Three different concepts matter.** The 82 marker-screened computational targets determine supervised eligibility. The 118 positive atlas marker matches measure retrieval coverage. The proposed confidence policy decides whether to accept an SLM output. None of these counts substitutes for the others.

## 8. Phase 2 — prompts, schema and decision policy

### Input ablation

| Variant | Model-visible evidence | Purpose |
|---|---|---|
| Gene-only | Top 50 ordered symbols or stable IDs | Measure performance from ranking alone |
| Evidence-enriched | Cluster QC and diagnosis, ranked statistics, panel, candidates, marker matches, summarized neighbor votes and diagnostics | Estimate the effect of adding structured evidence |
| Uncertainty-aware | Same evidence as enriched, plus instructions to compare sources, cite conflicts, consider mixtures and abstain | Evaluate uncertainty handling |

All three use the same output vocabulary. The renderer omits case, sample and cluster identifiers, split and individual neighbor identifiers. Only aggregate neighbor evidence enters the prompt. The two enriched variants share the same payload. Score raw predictions separately from the decision policy to distinguish prompt effects from selective acceptance.

### Structured outputs

| Field | Constraint |
|---|---|
| predicted_cell_type | One of 24 NBAtlas fine types or Unknown |
| alternative_cell_types | Up to three unique fine types excluding the selection |
| supporting_evidence, conflicting_evidence | Up to 12 unique prompt keys each, disjoint and present in the rendered evidence |
| uncertainty_reason | Distinct allowed reasons covering disagreement, missing markers, weak evidence, mixture, sparse expression, ties, limited diversity or ambiguity |
| variant, components, confidence, calibrated, flags, recommendation | Added by the local finalizer after model-response validation |

A named prediction requires support. Unknown requires a reason and yields abstention. Extra response keys are rejected. A valid key establishes that evidence exists. Whether it supports a claim requires separate checking. The SLM is instructed to omit its own confidence estimate.

### Provisional decision rule

For a named uncertainty-aware prediction, compute **0.30 P + 0.25 C + 0.20 N + 0.25 M**.

| Term | Definition |
|---|---|
| P | External probability for the chosen class under a fixed class-scoring procedure, still to be implemented for Phase 2 |
| C | 75% selected cosine clipped to [0,1] plus 25% positive margin over the best competing centroid, capped at one |
| N | Selected votes divided by 20, multiplied by the smaller of one and the number of distinct supporting patients divided by three |
| M | Selected type's weighted marker Jaccard in the returned top five |

Missing candidate components stay null and add zero credit without redistributing weight. Missing marker support blocks automatic acceptance. Disagreement, marker cautions, ties, limited diversity, missing candidates or reported uncertainty also block acceptance. A score below 0.45 triggers abstention. A score at least 0.75 with no flags permits acceptance. Remaining cases go to review. Without P, confidence remains null and named predictions go to review. Baselines retain P alone and default to review for named predictions. Preserve proposed labels for auditing abstentions.

These are uncalibrated heuristics. The four signals have different scales and share data sources. Check whether thresholds are attainable at useful coverage. The 0.75 policy threshold has a different meaning from the upstream scANVI cutoff.

### Offline validation and worked disagreement

All 366 prompts rendered. The checks exercised synthetic named predictions and Unknown, verified baseline isolation, blocked automatic acceptance on the four missing-support packets and rejected seven malformed inputs. No checkpoint was loaded for these checks.

One 70-cell training cluster had Neutrophil cosine 0.958 versus Classical monocyte 0.882. The strongest marker match was Neutrophil with 25 supporting genes and Jaccard 0.323. Neighbors split 17 Classical monocyte to three Neutrophil across 13 patients. A **synthetic** Neutrophil response with assumed P=0.80 yielded C=0.737, N=0.15, M=0.323 and a composite of 0.535. The policy returned **review**. This illustrates routing only. The actual cell identity remains outside this example's claim.

## 9. Reproduction and handoff

The published notebook covers a single donor. The paths below describe the working checkout at this snapshot. The local `knowledge-base/` source tree is not included in this documentation commit. A fresh clone alone cannot rebuild the complete study. Review and package the source separately before claiming reproducibility.

| Local location | Contents |
|---|---|
| `private-results/20261219T194043Z-smoke/`, `20261219T195736Z-full/` | One-donor manifests, logs, saved comparisons and Unknown analysis |
| `private-results/five-donors/` | Initial batch, reference-cache manifest, model files and reuse notes |
| `private-results/twelve-donors/`, `private-results/development/` | Aggregation scripts, protocols, cell assignments, cluster ledgers, marker evidence and split exports |
| `private-results/three-arm-pilot/` | Settings, adapter, software freeze, raw outputs, scoring code and aggregate metrics |
| `knowledge-base/build.py`, `schema.sql` | Local builder and SQL definitions |
| `private-results/knowledge-base/` | neuroblastoma.duckdb, evidence-only.duckdb, validation.json and historical audit |
| `knowledge-base/atlas/` | extract.R, build.py, retrieve.py, validate.py, packets.py and requirements |
| `private-results/nbatlas-index/` | Reference export, NPZ profiles, FAISS shards, row maps, marker weights and report |
| `private-results/evidence-packets/` | train.jsonl, development.jsonl, example.json and checksums |
| `knowledge-base/prompts/` | protocol.py, response.schema.json, prediction.schema.json and validate.py |
| `private-results/prompt-validation/` | Three rendered examples, synthetic result and validation counts |

The local environment used Python 3.13, DuckDB 2.0.1, NumPy 2.5.5, SciPy 1.18.1, FAISS CPU 1.16.1, h5py 3.16.0 and jsonschema 4.26.0. The database builder also expects the adjacent GTC workspace's split-specific sample cases. The atlas builder requires the verified Colab export and cached reference AnnData.

**Dependency order for an authorized local rebuild.** Preserve the existing snapshot and manifests first. Use the project environment with assertions enabled. These commands rebuild files and should run only when a refresh is intended.

```sh
PY=private-results/.venv-kb/bin/python
"$PY" knowledge-base/build.py
"$PY" knowledge-base/atlas/build.py
"$PY" knowledge-base/atlas/validate.py
"$PY" knowledge-base/atlas/packets.py
"$PY" knowledge-base/prompts/validate.py
```

Compare counts against this record and investigate hash changes before accepting a new snapshot. Keep private source data, case-level examples, checkpoints, OAuth files, keys, access tokens, cloud logs and identifiers out of public releases. Review redistribution terms for each dependency. A release should include sanitized fixtures, a dependency lock, pinned revisions and documented paths for authorized users.

## 10. Remaining work in recommended order

### A. Freeze the evaluation contract before inference

1. **Resolve label granularity.** The pilot had seven observed lineages. The broader mapping includes nine possible resolved lineages. The atlas has 12 broad and 24 fine types. Explicitly map every fine label to the existing lineage vocabulary, including NE to neuronal/neuroendocrine and Immune cycling to unresolved. Decide how NK, erythroid, Unknown, off-vocabulary and abstained predictions enter each metric. Version and review the mapping before scoring. Do not use broad targets as proof of fine-type accuracy.
2. **Lock denominators.** Use all 21 development clusters for operational coverage and failures, the 11 supported targets for paired identity agreement, and the ten review cases for deferral behavior. Keep the nine below agreement and one marker-review case identifiable in aggregate. A prediction on an unresolved case cannot establish correctness. Retain all four development donors in reporting, including the donor without a supported target.
3. **Audit independence.** Investigate atlas and query cohort overlap, previous GTC exposure and duplicated biological material. Keep donor-derived examples out of their own retrieval or training folds. Establish whether any independently sourced annotations or marker panels can be used.
4. **Implement model execution.** Pin model and tokenizer revisions, chat template, context budget, output constraints, precision, seed, timeout, retry rules and failure logging. Measure token lengths before execution. Define probability extraction for all allowed classes using consistent candidate scoring. Do not reuse the seven-letter adapter unchanged for a 24-type response.
5. **Freeze comparisons.** Include direct centroid, neighbor-vote and marker-only decisions using identical inputs. Compare the same raw SLM outputs with and without the selective policy. These controls determine whether the SLM adds information beyond retrieval.

### B. First proposed Phase 2 run

After approval, start with the untuned 4B model on the same 21 development clusters in each arm, giving 63 planned case-by-variant outputs before retries or separate class-scoring passes. Keep targets local, use identical decoding settings, save prompt and output hashes and account for invalid JSON, unsupported citations, timeouts, memory, latency and compute. Verify outputs before releasing the runtime. No run has been scheduled.

Report paired matches, macro-F1 with an explicit class denominator, per-lineage support, donor-level results, confusion matrices, changes on disagreements and missing evidence, coverage and review volume. Compare the 11 shared cases with Phase 1 descriptively because the input and label spaces changed. Development results guide design and cannot serve as final confirmation.

### C. Calibration, verification and adaptation

- Obtain donor-grouped out-of-fold predictions on training data for any fitted model or policy. Fit a low-complexity calibration rule using eligible training targets only. Keep the development set for evaluation and document any tuning on it. Report uncalibrated and calibrated risk, Brier score, reliability and coverage where sample size permits.
- Compare always-accept, probability alone, marker verification alone and combined policies at equal review budgets. The original brief proposed 20% fallback as one operating point. Plot risk against coverage, report accepted disagreements and unresolved acceptance separately, and quantify sensitivity to stricter thresholds.
- Check whether evidence citations actually support each conclusion. Preserve conflicting signals and compare against independent biological evidence if available. Where the computational reference already failed, a repeat run may remain unresolved. Record that outcome explicitly.
- Consider a fresh adaptation only after the untuned comparison. There are 71 supported **broad** training labels and 30 additional review cases. Define valid supervision for fine labels or adapt at broad resolution. Avoid training on fabricated fine labels or scoring with synthetic fixtures. Repeat selected recipes across at least three seeds before robustness claims.
- Report end-to-end cost with cold and cached reference preparation, retrieval, training, inference and fallback. Record hardware, wall time, peak memory, compute units and failures. Model-only latency cannot establish savings.

### D. Confirmation, expansion and publication

Keep reserved donors closed until the mapping, prompts, model, thresholds, metrics and prior-exposure audit are frozen and separate authorization is given. Use an independent cohort if previous use compromises confirmation. With few donors, show individual donor outcomes and treat uncertainty estimates cautiously.

The [research brief](../README.md) retains the optional expansion matrix. Use Qwen3 4B for a family comparison, Qwen3 32B for scale, and add Qwen3 14B or Gemma 3 12B IT only for a specific hypothesis. Evaluate SCPCP000027 for neuroblastoma transfer and SCPCP000023 or SCPCP000017 for osteosarcoma after checking patient overlap, tissue, species and reference suitability. Keep xenografts grouped with their source patient. Active learning should compare uncertainty-based selection against random selection with equal annotation budgets. Multimodal input and comparison with a specialized model such as scGPT remain future options requiring matched tasks and data.

For the ICMLA regular paper, prioritize a pipeline figure, cohort flow, paired results, retrieval ablations, risk–coverage plot, disagreement analysis and compute table. State the computational origin of labels, selection bias, shared atlas, small effective donor count and lack of independent fine-type truth. Review prior dissemination, anonymity, licenses and data governance. Recheck [conference dates](https://www.icmla-conference.org/icmla27/keydates.html), [submission instructions](https://www.icmla-conference.org/icmla27/howtosubmit.html) and the [IEEE template](https://conferences.ieeeauthorcenter.ieee.org/write-your-paper/authoring-tools-and-templates/) before submission. No manuscript or submission is complete.

**Decision to carry forward:** Can the SLM use conflicting evidence to reduce accepted errors at a fixed review budget beyond what the retrieval rules achieve alone? This question can be evaluated even if the simpler method remains competitive.
