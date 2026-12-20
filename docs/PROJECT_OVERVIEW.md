# Project overview

**ICMLA 2027 · Evidence-guided annotation of pediatric cancer single-cell data**

## Research goal

Can a small, open-weight language model help researchers annotate single-cell clusters, inspect the supporting evidence and recognize when the evidence is too weak to rely on? The longer-term goal is a workflow where a researcher selects a dataset, supplies domain knowledge and reviews candidate labels without writing the analysis pipeline. The current system is a research prototype.

The primary endpoint is agreement with a reproducible computational reference at broad lineage level. With no comprehensive expert annotations available, the study keeps the computational origin of the labels explicit. A plausible prediction on an unresolved cluster is a hypothesis. Biological correctness, clinical utility and researcher time savings require separate evidence.

The [original research brief](../README.md) records the starting hypotheses. The [implementation record](IMPLEMENTATION.md) covers the workflow through offline prompt validation. This overview includes subsequent inference and scoring experiments.

## Scope and study design

We started with [ScPCA neuroblastoma project SCPCP000004](https://scpca.alexslemonade.org/projects/SCPCP000004) because the earlier project had already produced sample-specific expression clusters and a donor split. The unit of prediction is a cluster. The independent sampling unit is a donor. All derived material from one donor belongs together. We deferred additional cancers and larger model comparisons until the central question can be evaluated on one cohort.

| Partition | Donors | Eligible cells or nuclei | Clusters | Supported broad targets | Other clusters |
|---|---:|---:|---:|---:|---:|
| Training | 12 | 41,406 | 101 | 71 from 11 donors | 30 |
| Development | 4 | 13,674 | 21 | 11 from 3 donors | 10 |
| Internal holdout | 4 | 42,927 | 67 | 54 from 4 donors | 13 |

All 21 development clusters count toward coverage and workflow failures. Only the 11 supported targets count toward reference agreement. Six of those 11 came from one donor. Development results have informed design decisions, so they are exploratory. Historical work also informed this project. Audit previous exposure before using any cohort as independent confirmation.

## How the system works

1. **Prepare the reference.** Use the original R and Python components of [OpenScPCA](https://github.com/AlexsLemonade/OpenScPCA-analysis/tree/66257cdcfb81a06cc13fdd98d58359119f0edf5a/analyses/cell-type-neuroblastoma-04) with processed and merged R objects, pinned software and verified NBAtlas v3 files. The [one-donor notebook](../notebooks/01_OpenScPCA_One_Donor.ipynb) demonstrates the starting point. SingleR, scANVI transfer and ScPCA consensus feed the upstream reconciliation rules. Preserve the 0.75 scANVI cutoff. Cache the fitted reference and adapt each donor independently.
2. **Construct cluster targets.** Join unique cell identifiers to expression-derived Leiden clusters. Exclude 7,016 preflagged doublets from 62,096 processed observations. Require 80% broad-lineage support among all eligible observations, including unresolved cells in the denominator. Screen expression of at least two lineage markers and compare with the rest of the sample. The exploratory screen was defined after the first donor. Of 122 clusters, 33 missed the agreement cutoff and seven more required marker review. Retain all 40 for deferral research.
3. **Separate inputs and scoring.** Local DuckDB databases keep the complete audit trail separate from expression-only inputs. Cluster evidence includes QC, 50 ordered genes, detection fractions, differential-expression statistics and 43 measured panel genes. RGS5 was unavailable because of ambiguous mapping. Preserve missing values separately from observed zeros. Clinical metadata and full cluster expression vectors remain incomplete.
4. **Retrieve evidence.** Extract cell-weighted profiles from 359,793 atlas cells, 42,413 genes, 68 patient identifiers and seven studies. Normalize counts to 10,000 per cell before log1p. Search the 43 shared genes by cosine, return five fine and five broad candidates, and use FAISS to retrieve 20 individual neighbors. Add patient diversity and weighted Jaccard overlap with type-specific marker sets. The 2,000-gene cell index and full-gene profiles are available for richer queries.
5. **Render and decode.** Each packet contains evidence and disagreement diagnostics. The model sees a restricted view without sample IDs, scoring targets or pilot predictions. The three prompt variants isolate ranked genes, additional evidence and uncertainty instructions. Constrained decoding limits choices to 24 fine atlas labels or Unknown, alternatives, valid evidence keys and uncertainty reasons. Map fine predictions to broad lineages locally. Schema compliance alone cannot establish citation relevance.
6. **Estimate reliability.** Calculate conditional probabilities over legal next tokens at label branches. Sum corresponding leaves by lineage. Combine the model term (30%), centroid and margin (25%), neighbor support and diversity (20%) and marker overlap (25%). Version 2 converts retrieval components to percentiles of training candidates. It deducts 0.02 once for self-reported uncertainty. Missing evidence, disagreement, ties and other objective caution flags block automatic acceptance. Below 0.45 abstain. At 0.75 or above with no blocking flags accept. Otherwise review. These thresholds are provisional.

## Findings and decisions

### Reference quality and retrieval

In the first 330-cell comparison, moving from the smoke reference to full NBAtlas reduced Unknown calls from 197 to 23 with unchanged rules. The full workflow yielded six supported clusters on the first donor, 40 on the first five and 71 across 12 training donors. This motivated reference reuse.

In an internal leave-one-atlas-patient-out benchmark of 568 patient-by-type groups, the 43-gene panel achieved 79.6% top-one and 97.5% top-five retrieval. Top-one results were 77.8% for 2,000 genes and 71.3% for the full atlas gene set. These groups were defined by atlas labels. In project clusters, 118 of 122 had some marker overlap and 22 had disagreement between centroid and neighbor leaders. NBAtlas also informed the computational targets, so retrieval and evaluation share a source.

### Phase 1 feasibility

The three arms used 71 supported training examples and the same 11 supported development targets. The inputs combined 30 ranked genes and panel summaries. Nemotron used seven fixed broad choices.

| Method | Matches | Macro-F1 |
|---|---:|---:|
| Logistic regression | 11/11 | 1.000 |
| Untuned Nemotron 3 Nano 4B | 5/11 | 0.167 |
| Nemotron 4B with LoRA | 11/11 | 1.000 |

The adapter trained for three epochs on one A100 with rank 16 and a single seed. It tied the linear comparator. This finding shifted the emphasis to what an evidence-guided SLM adds on ambiguous cases and whether it can flag unreliable answers.

### Phase 2 development inference

We ran the untuned BF16 model on an L4. We compared 63 responses before and 63 after applying the JSON grammar. In the first run 27 of 30 failures involved citation syntax. Grouping delimiters with natural whitespace avoided list saturation observed in an initial constrained attempt. The three final arms used identical prompts across decoding conditions.

| Prompt | Valid before → after, of 21 | Strict matches before → after, of 11 | After, macro-F1 |
|---|---:|---:|---:|
| Gene-only | 6 → 21 | 1 → 5 | 0.156 |
| Evidence-enriched | 20 → 21 | 10 → 10 | 0.927 |
| Uncertainty-aware | 7 → 21 | 2 → 10 | 0.927 |

Strict scoring counts invalid responses as misses. Ignoring invalid evidence fields, the original label-only matches were 5, 10 and 9. Much of the gain came from producing usable responses. Both constrained evidence arms made the same broad error, calling a myeloid target neuroendocrine. Phase 1 and Phase 2 have different inputs and vocabularies.

### Confidence revisions before fitting

The first policy accepted nothing. All 21 responses expressed uncertainty, and the highest score was 0.725. The initial probability routine used a different JSON prefix and tended to favor NE. Replacing its scoring path with the decoder's exact branch structure made the leading probability agree with the generated label in 21/21 cases, up from 12/21. Mean probability assigned to the predicted lineage rose from 60.4% to 80.7%. This is an internal consistency check.

| Policy on the same 21 predictions | Accept | Review | Abstain |
|---|---:|---:|---:|
| Original | 0 | 14 | 7 |
| Revised evidence scaling and soft penalty, old probabilities | 4 | 17 | 0 |
| Revised with corrected probabilities | 7 | 14 | 0 |

Of seven accepts, four matched supported targets and three lacked supported targets. The known mismatch went to review. The corrected composite still requires an empirical check of reliability.

## Donor-grouped calibration results

The frozen uncertainty-aware model produced 71 valid training predictions on a Colab L4. Targets stayed local. All prompt hashes, label token paths and probability distributions were verified. The runtime was deleted. Neither the SLM nor its predictions were changed by fitting the calibration curve.

We held out each of the 11 contributing training donors in turn. All clusters from that donor were excluded from the retrieval percentile reference, including cases without targets. The curve used only supported labels and gave each fitting donor equal total weight. We fitted an intercept and a nonnegative slope on the standardized composite score, with a penalty of half the squared slope. All 11 fitting partitions contained both matches and mismatches. A constant comparator used the donor-weighted training agreement rate with Jeffreys smoothing. The final curve used all 71 supported training cases. The stored development responses and aligned probabilities were evaluated with the existing thresholds and evidence flags.

**Brier score** is the mean squared difference between predicted probability of broad-lineage agreement and observed agreement. Lower is better. Raw scores are the previous uncalibrated v2 composite. Results below weight each scored cluster equally.

| Evaluation | Matches | Raw | Constant | Calibrated |
|---|---:|---:|---:|---:|
| Training, held-out donors | 67/71 | 0.0607 | 0.0554 | 0.0343 |
| Development, supported targets | 10/11 | 0.0689 | 0.0853 | 0.0134 |

Averaging Brier scores equally across donors, training loss fell from 0.0578 to 0.0208 and development loss from 0.0708 to 0.0123. Loss improved for ten of eleven training donors and all three development donors with targets. The fourth development donor contributed only to routing.

| Cases and scoring rule | Accept | Review | Abstain | Accepted with supported target |
|---|---:|---:|---:|---:|
| Training held-out, raw | 42 | 28 | 1 | 42/42 matched |
| Training held-out, calibrated | 46 | 24 | 1 | 46/46 matched |
| Development, raw | 7 | 14 | 0 | 4/4 matched |
| Development, calibrated | 7 | 13 | 1 | 4/4 matched |

The same seven development clusters were accepted (33.3%). Three lacked supported targets. Seven other unsupported clusters stayed in review. The sole known error, a myeloid target predicted as neuroendocrine, moved from review to abstention as its score fell from 0.488 to 0.377. Nineteen of 21 calibrated scores reached 0.75, but objective caution flags blocked 12 of them. Ten of the 13 review cases had evidence disagreement. Calibration improved squared error without increasing development coverage.

**Interpretation.** Four training errors came from only two donors. One development error cannot establish reliable tail probabilities. The curve estimates agreement for marker-supported cases. Applying it to unresolved clusters is exploratory, and their acceptance cannot be counted as evidence of correctness. The development set informed earlier policy changes. The combined policy below retains the caution flags with two specified exceptions.

## Frozen decision policy · combined-v1

**Status.** The [policy manifest](combined-v1.json) fixes the checkpoint, constrained uncertainty-aware prompt implementation, atlas indexes, broad mapping, training percentile reference, fitted curve and decision rules. The local read-only snapshot holds the source and reference files identified by the manifest. The four-donor evaluation used this frozen version. A later change requires a new version and a separate analysis.

For a named resolved prediction, let x be the v2 composite after its uncertainty penalty. Use the final training fit from the manifest. The probability of matching the computational lineage is estimated by applying the logistic function to intercept + slope × (x − center) / scale. Use full precision. Unknown, unresolved lineage or missing score triggers abstention. Below 0.45 abstain. From 0.45 to below 0.75 review. At 0.75 and above accept the broad lineage if no objective flags remain. The subtype stays provisional. Self-reported uncertainty incurs the existing penalty once.

Two exceptions apply at or above 0.75. Each requires exactly one objective blocker. Never stack them.

- **Within-lineage disagreement.** If disagreement alone blocks acceptance, the model, leading centroid and leading marker hit must map to the same lineage, supported by at least 11 of 20 neighbors.
- **Stable cutoff.** If the only blocker is a tie at the neighbor cutoff, require a unique vote leader matching the prediction and concordant centroid and marker evidence. At least 11 votes for the lineage from at least three reference patients must remain strictly above the 20th cosine plus 0.000001. A tie for the leading vote stays under review.

### Retrospective routing comparison

| Rule | Training accepts /71 | Development accepts /21 | Supported development matches among accepts | Unverified development accepts |
|---|---:|---:|---:|---:|
| Previous calibrated rule | 46 | 7 | 4 | 3 |
| Within-lineage exception alone | 52 | 9 | 6 | 3 |
| Stable cutoff alone | 49 | 8 | 4 | 4 |
| Frozen combined rule | 55 | 10 | 6 | 4 |

Training uses donor-held-out scores. All 55 training accepts matched their computational targets. Development acceptance rose from 33.3% to 47.6%. Two additional myeloid calls matched their targets. The added stromal/mesenchymal call had no supported target. Ten development clusters stayed in review and the known mismatch remained an abstention. These decisions were designed using the same results. Independent confirmation of reliability remains open.

## Four-donor internal holdout

**The combined policy accepted two additional clusters, both matching supported broad lineages.** It met the [prespecified criterion](FOUR_DONOR_EVALUATION.md). Both gains came from the largest donor by cluster count (32 of 67), so evidence for improvement across donors is limited.

Six samples from seven libraries yielded 48,333 cells or nuclei. Excluding 5,406 doublets left 42,927 observations. All 67 clusters received one valid constrained prediction from untuned Nemotron 4B. The same predictions and training calibration were used for all four rules. Decisions were locked before joining reference outcomes.

| Policy | Accepted / 67 | Coverage | Review | Abstain | Matches / supported accepts | Unverified accepts |
|---|---:|---:|---:|---:|---:|---:|
| Previous calibrated | 41 | 61.2% | 17 | 9 | 37/37 | 4 |
| Stable cutoff alone | 41 | 61.2% | 17 | 9 | 37/37 | 4 |
| Within-lineage alone | 43 | 64.2% | 15 | 9 | 39/39 | 4 |
| Combined-v1 | 43 | 64.2% | 15 | 9 | 39/39 | 4 |

Pooled coverage rose **2.99 percentage points**. Weighting the four donors equally, coverage rose from 61.98% to 63.54% (+1.56 points). Within-lineage agreement moved one myeloid and one T-lymphoid prediction from review to acceptance. Subtypes remain provisional. Twelve clusters fell below 80% reference agreement and one failed marker support. All policies accepted the same four below-threshold cases. Their correctness remains unknown.

Across all 54 supported targets, broad agreement was **50/54 (92.6%)** and macro-F1 was **0.971** across seven represented lineages. All four misses were Unknown predictions on endothelial targets (8/12 matched). The other lineages matched 42/42. On the 50 scored supported predictions, Brier score fell from 0.0515 to 0.0106 after calibration. All 50 matched, so this subset cannot show whether calibration identifies wrong named predictions. Four Unknown calls lacked scores.

The holdout adapter reproduced all 21 archived development prompts exactly. One Unknown response at a neighbor tie lacked flags for a consistency check. The adapter applied mandatory abstention before named-label tie checks for every policy. No thresholds changed. L4 generation took 593 seconds with 16.03 GiB peak memory. CPU subsetting, classification, transfer and reconciliation took about 68 minutes excluding setup and file transfers. Both runtimes were deleted after output verification.

**Limits on independence.** The four donors were separate from training and development, but all 67 case IDs appeared in earlier GTC test artifacts. Only IDs were checked there. Biological donor overlap with NBAtlas remains unresolved. Retrieval and computational targets share NBAtlas. The observed agreement cannot establish expert-level accuracy or external generalization.

## Remaining research and publication work

1. Evaluate combined-v1 unchanged on an external neuroblastoma cohort with independent labels and documented donor provenance. Compare the SLM with direct centroid, neighbor and marker rules under equal review budgets. Report paired changes, donor effects, failure modes and risk versus coverage.
2. Investigate systematic errors by lineage, capture method, marker availability and donor. Check atlas overlap and obtain independent evidence for unresolved cases where possible. Record unresolved outcomes explicitly.
3. Repeat any selected training recipe across seeds and measure end-to-end compute, including reference setup, retrieval and fallback. Reserve fresh data for any subsequent policy changes.
4. Consider new neuroblastoma cohorts, osteosarcoma, larger open-weight models, active learning and multimodal evidence only where they address a specific remaining question.
5. Package reviewed source and synthetic examples, verify data and model licenses, then prepare an anonymized IEEE manuscript for [ICMLA 2027](https://www.icmla-conference.org/icmla27/). Recheck requirements before submission.

## Reproducibility and privacy

The GitHub documentation includes aggregate results and links to the starting notebook. Subsequent scripts, environments, manifests, case-level data, adapters and predictions reside in the local working project. A fresh clone alone cannot reproduce the full study. Colab runs use only the authorized inputs for the task. Keep credentials, donor-level records and private artifacts out of releases. No manuscript has been submitted.
