# Master Research PRD and Experimental Plan

**ICMLA 2027 · Main conference regular paper · Planning version 1**

**Research question.** When does a small language model improve single-cell annotation over direct use of the same reference evidence, and what does that improvement cost?

**Current position.** [Phase 2 gate P2-G1](P2-G1.md) is complete. Retrieval matched 319/367 external targets versus 287/367 for Nemotron. Both routed methods produced 179 mapped matches at 190 accepts.

**Next action after approval.** Repeat the same comparison with the five Gemma 4 and MedGemma 2 checkpoints under P3-G1. Preserve the current solution through this comparison.

This document supersedes the [earlier checklist](icmla_2027_experimental_checklist.md) for sequencing, model choices and status. It preserves the [original evaluation protocol](FOUR_DONOR_EVALUATION.md) and [frozen configuration](combined-v1.json). Proposed experiments, spending, dataset access and submission require separate authorization.

| Phase | Status | Deliverable and decision |
|---|---|---|
| 1. Neuroblastoma proof of concept and external validation | Complete for combined-v1 | Frozen reference results and known failure modes |
| 2. Component ablation and baselines | Partial | Establish where the SLM adds value at equal review capacity |
| 3. Model comparison and efficiency | Planned | Identify the smallest competitive model and quantify its cost |
| 4. Osteosarcoma transfer | Planned | Evaluate the locked method on fresh donors from a second disease |
| 5. Statistical analysis, reproducibility and paper | Planned | Auditable results, reproducible research package and anonymous IEEE paper |

## Research product requirements

**Intended user.** A pediatric cancer researcher with single-cell or single-nucleus expression data, domain knowledge and limited programming support. The intended workflow lets the researcher select a disease reference, inspect cluster evidence and prioritize cases for expert review. A researcher-facing interface and measured time savings remain future work.

| Requirement | Acceptance criterion |
|---|---|
| Prepare traceable inputs | Preserve donor, specimen, library, capture type, QC, gene mapping and source versions locally. Keep related samples in one partition. Account for every eligible cluster. |
| Provide evidence | Show ranked genes, expression and detection, reference neighbors, marker support, missing features and contradictions. Distinguish zero expression from unavailable evidence. |
| Produce a reviewable decision | Return a broad lineage or Unknown, provisional fine type, alternatives, evidence keys, uncertainty reasons, calibrated score when defined and accept/review/abstain action. Record invalid outputs separately. |
| Protect the comparison | Keep scoring keys, donor IDs, treatment and author labels outside model inputs. Lock case order, prompts, raw responses and decisions before joining outcomes. |
| Support practical use | Record elapsed time, memory, compute cost, review burden and failures. Use local evidence preparation and approved inference environments. Provide a reproducible example with synthetic inputs. |

Acceptance applies to broad lineages only. Review means evidence needs inspection. Abstention means the solution declines an automatic call. This is a research workflow. Clinical decisions, autonomous diagnosis and claims of expert equivalence are outside scope.

## Phase 1 · Established evidence

### What was evaluated

The frozen solution uses untuned Nemotron 3 Nano 4B in BF16, structured cluster evidence, NBAtlas retrieval, constrained JSON decoding, donor-grouped confidence calibration and a decision policy. The SLM weights did not change during calibration. The earlier LoRA feasibility pilot is separate.

- **ScPCA** [SCPCP000004](https://scpca.alexslemonade.org/projects/SCPCP000004) uses reproduced OpenScPCA computational assignments. SingleR, scANVI and consensus inform reconciliation at 0.75. A supported cluster requires at least 80% broad agreement including unresolved observations in the denominator, plus marker support. NBAtlas contributes to both targets and retrieval.
- **HTAN–CHOP** uses [Yu et al.](https://www.nature.com/articles/s41588-025-02158-6) [author annotations](https://github.com/tanlabcode/NBL_scMultiomics_Paper/blob/main/snRNA-seq-analysis/CellAnnotation/01_cell_type_ann.R) from the [all-cell release](https://cellxgene.cziscience.com/collections/cee845e3-ec04-4781-9e2a-28734bb4f7ba). Pool regions within each specimen. Keep both specimens with their donor. Eight author types map to seven broad lineages. At least 80% agreement is required for a mapped target or pooled outside-taxonomy designation. Keep other cases mixed. No NBAtlas marker screen was applied to these targets.

| Cohort | Donors | Cells or nuclei | Clusters | Evaluable | Other |
|---|---:|---:|---:|---:|---:|
| ScPCA training | 12 | 41,406 | 101 | 71 from 11 donors | 30 |
| ScPCA development | 4 | 13,674 | 21 | 11 from 3 donors | 10 |
| ScPCA internal holdout | 4 | 42,927 | 67 | 54 | 13 |
| HTAN–CHOP external | 22 | 372,619 | 437 | 367 | 43 mixed, 27 outside |

The four internal donors were disjoint from training and development. Their cases appeared in earlier GTC artifacts. CHOP was absent from the seven frozen atlas datasets, but distinct identifiers prevent definitive donor exclusion. Both evaluation cohorts have now been examined. Label subsequent analyses on these cohorts as retrospective. Changes prompted by these results require fresh confirmation.

### Frozen processing and calibration

Use expression-only Leiden clusters per specimen, top 50 ranked genes, 43 shared panel genes, five fine and five broad centroid candidates, 20 nearest atlas cells and weighted marker overlap. The atlas contains 359,793 cells. CHOP had RGS5, masked in the dedicated panel to preserve the original feature set. Recomputed CHOP matrix totals were 0.11% below published UMI totals in aggregate. All exported rows matched the matrix.

The score weights are 30% constrained model probability, 25% centroid, 20% neighbors and 25% marker support, with a 0.02 reported-uncertainty penalty. Fit the logistic calibration curve on supported training cases with equal donor weighting. Unknown or missing scores abstain. Scores below 0.45 abstain, scores below 0.75 otherwise go to review, and higher scores require clear evidence. The previous rule blocks all objective warnings. Combined-v1 permits one qualifying within-lineage disagreement or stable neighbor cutoff tie. Never stack exceptions. See the [exact policy](PROJECT_OVERVIEW.md#frozen-decision-policy--combined-v1).

### Results already recorded

| Experiment | Finding | Interpretation |
|---|---|---|
| Feasibility on 11 development targets | Logistic regression 11/11, untuned 4B 5/11, LoRA 4B 11/11 | Single-seed pilot with different inputs and vocabulary. No evidence of superiority. |
| Constrained prompts on 21 development cases | All 63 outputs valid. Gene-only 5/11, enriched 10/11, uncertainty-aware 10/11 | Evidence helped in this small comparison. Structured inputs and retrieval still need isolation. |
| Calibration | Donor-held-out training Brier 0.0607 → 0.0343. Development 0.0689 → 0.0134 | Few errors and few contributing donors limit interpretation. |
| Internal holdout | 50/54 matched, macro-F1 0.971. Accepts 41 → 43 of 67. Both additions matched in one donor. | Four endothelial targets were called Unknown. Four accepted cases lacked supported targets. |

| External cohort | Agreement before routing | Previous accepts | Combined accepts | Combined matches among mapped accepts | Outside accepts, previous → combined |
|---|---:|---:|---:|---:|---:|
| Diagnosis | 125/164 | 76/191 | 79/191 | 75/76 | 0 → 1 of 7 |
| Post-treatment | 162/203 | 102/246 | 111/246 | 104/104 | 2 → 2 of 20 |
| All | 287/367 (78.2%) | 178/437 (40.7%) | 190/437 (43.5%) | 179/180 (99.4%) | 2 → 3 of 27 |

- **Selection trade-off.** Combined-v1 added 11 mapped matches across nine donors and one kidney cluster called fibroblast. Stable cutoff ties added six matches. Within-lineage agreement added five matches and the kidney error. Both policies accepted seven mixed cases. The 99.4% figure excludes all ten mixed or outside accepts. Including outside accepts as failures and excluding mixed cases gives 168/171 versus 179/183.
- **Failure modes.** Combined-v1 reviewed 19 outside cases and abstained on five. Both policies misclassified one hepatocyte and one adrenal cortex cluster, and accepted one mapped stromal cluster as neuroendocrine. Across mapped clusters, macro-F1 was 0.664. Neuroendocrine matched 159/159, myeloid 19/42, T cells 4/21 and B cells 2/12.
- **Calibration and cost.** Brier score on 346 scored mapped predictions changed from 0.1212 to 0.1181. It worsened at diagnosis and improved after treatment. All 437 generations were valid. L4 generation took 3,502 seconds with peak allocation of 15.54 GiB. Dollar cost has not been verified.
- **Scope.** These are agreements with computational or author-derived references. Differences by treatment are descriptive. Neither biological truth nor a causal treatment effect follows from these data.

## Phase 2 · Component ablation and competitive baselines

### Existing evidence to preserve

Saved local baseline reports show the deterministic composite matched 70/71 training cases, 11/11 development targets and 54/54 internal targets. Corresponding Nemotron results were 67/71, 10/11 and 50/54. On the internal holdout the routed composite accepted 48/67 with 42 supported matches and six unverified accepts. The solution accepted 43/67 with 39 supported matches and four unverified accepts. Shared atlas evidence may favor retrieval here.

The locked external composite routed 207 accepts, 229 reviews and one abstention. It matched 194/195 mapped accepts. See [P2-G1](P2-G1.md) for the equal-budget analysis. **Do not interpret a higher accept count as higher accuracy.** Verify the existing baseline lock before joining labels. Expected SHA-256 for the private baseline file is `4e0402b77f7e13a9a6bd8649a67217ed376e307b19b110e2a55d177293a170b1`.

An archived automated audit of 159 internal responses found 270/305 supporting and 232/236 conflicting citations consistent with the evidence rules. Supporting citation consistency fell to 106/133 on the internal holdout. All 159 responses reported uncertainty, so that binary signal alone could not distinguish errors. These checks assess evidence consistency, not human usefulness.

### Experiment matrix

“Retrieval alone” means deterministic decisions from the same evidence without a language model. RAG refers to retrieval followed by generation. Preserve both the fixed operational thresholds and separate equal-budget comparisons.

| ID | Arm | What changes | Decisive comparison | Execution status |
|---|---|---|---|---|
| A1 | Marker only | Select highest weighted marker overlap | Value of marker evidence alone | Scored · [P2-G1](P2-G1.md) |
| A2 | Neighbor only | Top-20 vote with frozen tie handling | Local atlas evidence versus A1 | Scored · [P2-G1](P2-G1.md) |
| A2c | Centroid only | Highest fine centroid cosine | Profile similarity versus A2 | Scored · [P2-G1](P2-G1.md) |
| A3 | Retrieval composite | Maximize (0.25 centroid + 0.20 neighbor + 0.25 marker) / 0.70 on normalized evidence | Principal non-generative comparator | Scored · [P2-G1](P2-G1.md) |
| A4 | Model + ranked genes | Top 50 gene names only | Minimal model input | Development variant exists, check parity |
| A5 | Model + structured expression | Add QC, detection, enrichment and panel values, omit atlas evidence | A5 − A4 isolates structured context | Planned |
| A6 | Model + structured expression + retrieval | Add atlas candidates, marker overlap, neighbors and conflict diagnostics | A6 − A5 isolates retrieval. A6 versus A3 tests the decision maker. | Frozen 4B responses exist |
| A7 | A6 + calibration | Transform the raw composite using a model-specific training curve | Compare raw and calibrated Brier on identical scored cases | Reuse A6 responses |
| A8 | Complete solution | Apply accept, review and abstain rules to A7 | Compare score-only, previous and combined routing | Frozen 4B complete |

### Execution order and interpretation

1. **Score existing locks.** Verify identical case IDs, evidence versions, target definitions and split membership. Compare A3 and A6 on all 367 mapped CHOP clusters before routing. Report paired wins, losses, ties, Unknown calls and per-lineage confusion. Treat invalid and Unknown responses as misses for this endpoint.
2. **Match review capacity.** Compare A3 with its own training calibration and equivalent objective routing against A8. Report native decisions and a separate score-ranked comparison at 190 of 437 accepts, the observed A8 budget. Rank both arms independently without outcomes. Break exact score ties by stable case ID. Never force an invalid or unresolved prediction into acceptance. Report any shortfall. Score mapped errors, outside accepts and mixed exposure separately. Also compare the common attainable risk–coverage range.
3. **Isolate inputs.** Hold instructions, response grammar, ontology, cluster set, decoding and token budget constant across A4–A6 wherever possible. Remove references to unavailable evidence keys. Audit prompt parity before reusing earlier gene-only outputs. A3 and A6 differ in accessible context as well as decision logic. Include a retrieval-fields-only model control if attributing a gain specifically to reasoning over identical evidence.
4. **Separate scoring from routing.** Compare branch probability alone, retrieval support alone, raw composite and calibrated composite. Compare A7 threshold-only actions with A8 flags, then enable each exception individually. Use saved branches when available. Report missing scores and avoid refitting on evaluation cases.
5. **Investigate errors.** Stratify by immune lineage, assay, cluster size, reference diversity and evidence conflict. Audit evidence direction and missingness. On development cases only, mask leading markers, introduce conflicting neighbors or withhold the correct candidate one change at a time. Keep synthetic stress results separate from observed outside tissues.

Retain logistic regression as a supervised feasibility comparator. A matched rerun would need identical splits, vocabulary and features. The pilot does not establish noninferiority. If retrieval wins, report the negative result and evaluate whether selective escalation or better evidence presentation merits a separate study.

## Phase 3 · Six-model comparison and computational efficiency

**Gate P3-G1 · planned.** Preserve the [P2-G1](P2-G1.md) solution and compare six instruction-following checkpoints on the same 437 blinded HTAN–CHOP packets. This roster supersedes Gemma 3 4B and Qwen3 32B. Only Nemotron has run. Reuse its locked outputs. Pin the other revisions and check access and license conditions before scheduling.

| Model and checkpoint | Design | Planned BF16 GPU | Hours per 437 | Compute units | USD equivalent |
|---|---|---|---:|---:|---:|
| [Nemotron 3 Nano 4B](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-4B-BF16) | Frozen comparator | L4 24 GB | 0.97 measured generation | ~1.9 | ~$0.19 historical estimate, $0 new |
| [Gemma 4 E4B IT](https://huggingface.co/google/gemma-4-E4B-it) | General, 4B effective | A100 40 GB | 1–2 | 7–14 | $0.70–1.40 |
| [MedGemma 2 E4B IT](https://huggingface.co/google/medgemma-2-E4B-it) | Medical, 4B effective | A100 40 GB | 1–2 | 7–14 | $0.70–1.40 |
| [Gemma 4 26B A4B IT](https://huggingface.co/google/gemma-4-26B-A4B-it) | General, mixture of experts | A100 80 GB | 1.5–3 | 13.5–27 | $1.35–2.70 |
| [MedGemma 2 26B A4B IT](https://huggingface.co/google/medgemma-2-26B-A4B-it) | Medical, mixture of experts | A100 80 GB | 1.5–3 | 13.5–27 | $1.35–2.70 |
| [Gemma 4 31B IT](https://huggingface.co/google/gemma-4-31B-it) | General, dense | A100 80 GB | 2–4 | 18–36 | $1.80–3.60 |
| **Five new passes** | **2,185 generations** | **Sequential** | **7–14** | **59–118** | **$5.90–11.80** |

**Primary contrasts.** Compare each [MedGemma 2](https://developers.google.com/health-ai-developer-foundations/medgemma/model-card) checkpoint with its general Gemma 4 counterpart at the same architecture and precision. Prioritize the 26B pair, then E4B. Use 31B as a dense capacity comparison and Nemotron as the existing anchor. Assess whether specialization improves paired agreement, reduces endothelial abstentions and recovers myeloid calls without increasing outside accepts. Training recipes can differ beyond medical data. A comparison across sizes also changes architecture.

**Memory assumptions.** These are conservative targets for one text prompt at a time, not measured minimums. E4B has roughly 8B parameters with embeddings, so plan around 16 GB of BF16 weights plus cache and runtime overhead. L4 may fit with efficient kernels. The 26B models activate roughly 4B parameters per token but still need roughly 52 GB for resident BF16 weights. The dense model needs roughly 62 GB before overhead. Verify actual GPU VRAM at allocation. High host RAM does not imply 80 GB VRAM. If only a 40 GB A100 is assigned for a large model, reprice a suitable G4 or defer. Do not silently change precision.

**Budget assumptions.** One A6 pass per new checkpoint, including constrained decoding and branch scoring, using 5,474–7,155 Nemotron input tokens as a workload reference. Nemotron took 3,502 seconds. New times are planning scenarios of roughly 8–16, 12–25 and 16–33 seconds per cluster respectively, without measured Gemma throughput. Use [reported Colab rates](https://fastero.com/blog/colab-compute-units) rounded to 1.94, 7 and 9 units per hour for L4, A100 40 GB and A100 80 GB. Assume US [pay-as-you-go](https://colab.research.google.com/signup) at $9.99 per 100 units. Figures value credits consumed. Purchases are in packs. Check the live rate, availability and remaining credits before execution.

**Additional work.** A7–A8 require 71 training predictions per new checkpoint for calibration, 355 more generations. At proportional throughput the five passes plus calibration cost about 69–137 units ($6.90–13.70). Allow 25% extra for startup, downloads and idle time, giving a planning allowance of roughly 86–172 units ($8.60–17.20). This excludes A4/A5, separate development runs and retries. Revise after an approved timing sample. These estimates are not spending authorization.

- Start with development compatibility and cost estimates. Plan A4–A6 for each model, eighteen model/input combinations before reuse. A1–A3 are shared. Derive A7–A8 from A6, with training predictions for each model's calibration. No fine-tuning in the primary comparison.
- Use the same evidence order and semantics, greedy constrained decoding, disabled thinking where supported, 384 output tokens and a common context budget. Use native chat templates. Rebuild legal token paths per tokenizer and verify exact label round trips. Log any unavoidable differences. Never silently truncate evidence.
- Prefer matched BF16 inference. Quote hardware and cost before committing resources. Treat quantization, sharding changes and alternative decoding as separate conditions. Record GPU type, peak memory, cold start, retrieval time, latency distribution, token counts, failures and cost per 100 clusters and per accepted mapped match.
- Compare each model with A3 and frozen Nemotron using paired donors. Size, architecture and pretraining vary together. Avoid a causal claim about parameter count. Choose a primary model using development evidence and operational constraints before opening a fresh holdout.
- Optional extensions include multi-seed LoRA, active learning from reviewed cases and multimodal evidence. Keep them outside the core matrix unless a specific unresolved question warrants expansion.

## Phase 4 · Osteosarcoma transfer

1. Audit [ScPCA SCPCP000023](https://scpca.alexslemonade.org/projects/SCPCP000023) before committing to a sample size. Verify diagnosis, donor count, eligibility, repeat specimens, expression format, annotation provenance, available marker panels, reference overlap and permitted use.
2. Group by patient and freeze training, development and untouched test rosters before tuning. Reserve enough independent donors to estimate uncertainty. If credible labels or a suitable reference are unavailable, narrow the claim and document the gap.
3. Retain the evidence schema, separation of targets, retrieval interface, constrained output and evaluation code. Version disease-specific atlas, gene panel, label mapping, marker rules and prompts. Fit disease-specific calibration only on training donors. This evaluates portability with adaptation.
4. Run the primary A3 versus A6 comparison and routed A3 versus A8 on identical clusters first. Freeze disease-specific artifacts, then evaluate the selected configuration once on held-out donors. Report agreement, deferrals, unknowns, outside cases, calibration and cost by disease.
5. Seek a fresh neuroblastoma cohort for any revised neuroblastoma policy. A second cancer addresses transportability and cannot independently confirm a revised neuroblastoma-specific threshold.

## Phase 5 · Analysis, reproducibility and manuscript

### Statistical plan

| Endpoint | Definition and reporting |
|---|---|
| Primary annotation comparison | Paired A6 minus A3 broad-lineage agreement on mapped clusters. Also report macro-F1 over represented target classes, label supports and confusion matrices. |
| Primary operational comparison | At equal acceptance budget, compare mapped mismatches divided by mapped accepts. Report correct accepted calls per 100 eligible clusters alongside outside and mixed accepts. A zero denominator is unavailable. |
| Coverage and safety | Accepts divided by all eligible clusters. Preserve review, abstention and invalid counts. Report outside accepts divided by all outside cases, and a sensitivity analysis counting outside accepts as errors. |
| Calibration | Brier score, mean estimated versus observed agreement and reliability plots on scored mapped cases. Report exclusions and compare on common scored cases. Use risk–coverage curves with explicit denominators. |
| Explanation and efficiency | Valid citations by type, unsupported claims, cost and latency. Demonstrating review time savings requires a separately designed blinded user study. |

The donor is the sampling unit. Show pooled counts and equal-donor estimates, with contributing donors for each metric. For the 22 paired CHOP donors, propose 10,000 paired donor bootstrap draws with a recorded seed and 95% percentile intervals. Keep both time points and all related clusters together. Recompute both arms within each draw. Report undefined draws. Show four-donor results descriptively. Use within-donor treatment differences and avoid causal treatment claims.

Prespecify the primary model, budget, endpoints, practical improvement and acceptable outside-error limits before fresh validation. Report remaining contrasts as exploratory, with multiplicity adjustment for any additional formal tests. Claim incremental value only for demonstrated endpoints, including uncertainty and resource trade-offs. An ambiguous interval or zero observed errors cannot establish equivalence.

### Delivery schedule and release criteria

| Proposed milestone | Required output |
|---|---|
| January 2027 | Review P2-G1, agree on estimands and freeze ablation specifications |
| February | Finish approved model comparisons, cost accounting and evidence audit |
| March | Complete the osteosarcoma feasibility decision and approved transfer evaluation |
| April | Freeze tables, figures, limitations, release package and full draft |
| May 1–10 | Independent reproduction check, anonymity review and target submission by May 10 |

- Preserve model revisions, exact prompts, label paths, training-only calibration, environment versions, checksums, exclusion counts, failure logs and run costs. Publish reviewed source, synthetic examples and aggregate results only. The current repository alone cannot reproduce the private runs.
- Prepare a pipeline diagram, paired ablation and cost table, risk–coverage curves and per-lineage failure analysis. If phase 4 remains incomplete, scope the title and conclusions to neuroblastoma.
- Review data and model licenses, prior GTC dissemination, citation obligations and publication overlap. Remove identifying metadata and links from the review manuscript. Keep essential results in the paper.
- Use the [IEEE conference template](https://conferences.ieeeauthorcenter.ieee.org/write-your-paper/authoring-tools-and-templates/). The [ICMLA instructions](https://www.icmla-conference.org/icmla27/howtosubmit.html) specify double-blind review, six regular pages and up to two additional pages at $50 each, including references. The [main-track deadline](https://www.icmla-conference.org/icmla27/keydates.html) is **May 15, 2027 at 11:59 p.m. Pacific**, with notification scheduled for June 15. Recheck before submission.

### Supporting records

[Research brief](../README.md) · [Project overview and internal results](PROJECT_OVERVIEW.md) · [Implementation record](IMPLEMENTATION.md) · [Combined-v1 manifest](combined-v1.json) · [Four-donor protocol](FOUR_DONOR_EVALUATION.md)

Aggregate external results, retrieval comparisons and citation diagnostics above were transcribed from existing private reports. No new scoring, inference or training was performed to prepare this plan.
