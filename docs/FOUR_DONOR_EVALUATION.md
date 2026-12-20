# Four-donor evaluation plan

**Completed as an internal holdout.** [Results and limitations](PROJECT_OVERVIEW.md#four-donor-internal-holdout). Original plan below. [Frozen combined-v1 manifest](https://github.com/rs25-labs/icmla-2027/blob/37e00a797b4bf3627a25dea4f9fac9f6814b098b/docs/combined-v1.json) · [Project overview](PROJECT_OVERVIEW.md)

**Question.** Does allowing within-lineage agreement and stable cutoff ties increase automatic broad-lineage coverage without adding observed disagreement with supported computational targets? No test outcomes or cluster counts informed this plan. Execution was authorized separately.

## 1. Establish the evaluation boundary

- Use all four originally reserved SCPCP000004 donors. After approval, reconcile a restricted roster against the training and development roster. Group libraries, repeat samples and derivatives by patient. Check prior GTC use and possible NBAtlas overlap from provenance before viewing outcomes. Record unresolved overlap. Prior exposure would limit claims of independence. Report the four as an internal holdout and seek an untouched external cohort if necessary.
- Verify the manifest and private snapshot, including reference hashes, model revision, token grammar, gene order, mapping and fitted parameters. Lock the eligible cluster roster and its checksum before inspecting labels. Include small clusters and mixed or difficult cases. Document any unavailable data or processing failures by donor. Do not replace donors.
- Use a separate test-only workspace. The existing runners contain training/development paths, fixed batch sizes and split checks. Prepare a separate input adapter after approval. Validate it against archived development outputs before opening the holdout. Preserve the frozen processing, prompt, decoder and decision logic. Stop and document integrity failures instead of silently changing the protocol.

## 2. Prepare evidence and a separate scoring key

Use the existing sample-level QC, doublet exclusions, expression-only Leiden membership and ranked markers. Build one packet per eligible cluster with the 43 measured panel genes, ranked top 50, five centroid candidates per level, 20 neighbors and marker retrieval. Preserve missingness, patient diversity and boundary ties. Use only the frozen atlas and training percentile reference. Never add test cases to a retrieval index or percentile distribution.

A separate evaluation process should restore the full NBAtlas SingleR and scANVI reference cache and apply the original per-donor transfer and reconciliation at 0.75. Apply the same 80% broad-lineage threshold including unresolved cells in the denominator, then the frozen marker screen. Keep three strata separate — supported, below agreement, and marker review. Keep the key inaccessible to inference and routing. The computational reference and retrieval share NBAtlas, which limits biological independence.

## 3. Generate once and compare paired decisions

For N eligible clusters, plan N constrained uncertainty-aware generations with aligned probability extraction on untuned Nemotron 4B BF16. Save the model inputs without identifiers, raw responses, branch scores, settings, timings and hashes. Retain malformed outputs, timeouts and missing scores in the accounting. Do not repair, resample or select answers after seeing outcomes. Infrastructure interruptions may resume only missing records using identical settings and a logged restart.

Apply the final training curve once. Never refit on the holdout. Route each identical prediction through the previous calibrated rule and combined-v1. Also report lineage-only and stable-tie-only decisions as secondary comparisons. No extra model calls are needed for these comparisons. Lock decisions before joining targets. Save accepted lineage and provisional subtype separately. Treat invalid responses as failures, ineligible for acceptance. Report them separately from review and abstention.

## 4. Score and interpret

| Measure | Denominator and reporting |
|---|---|
| Primary coverage gain | Combined minus previous accepted count divided by all eligible clusters, in percentage points. Also show matched transitions by donor. |
| Primary reliability check | Count newly accepted supported matches and mismatches. For each policy report accepted mismatches / accepted supported cases. A zero denominator is unavailable. |
| Unverified exposure | Count accepts without a supported reference separately, split by reason. Report how much of the coverage gain these explain. |
| Prediction agreement | Broad matches / supported targets, plus per-lineage support, confusion matrix and macro-F1 over represented targets. Invalid or unresolved outputs count as misses. Raw predictions are identical across routing policies. |
| Probability quality | Brier score before and after calibration on supported, resolved predictions with scores. Report exclusions, mean estimated probability and observed agreement. |
| Operational outcomes | Accept, review, abstain and failure counts across all clusters. Record GPU time, peak memory, reference preparation and cost. |

Report pooled counts and rates, all four donors individually, and equal-donor means for defined rates. Show the number of donors contributing to each measure. Report paired outcomes for the two exceptions separately. Four donors support descriptive conclusions. Avoid independent-cell significance tests and claims of noninferiority based on zero observed errors.

## 5. Decision and handoff

An encouraging result requires positive coverage gain, at least one additional supported match, and no additional supported mismatch. If only unsupported calls drive the gain, reliability is unresolved. If new supported errors occur, report them and analyze the affected rule separately. Even an encouraging result leaves unverified accepts uncertain.

Preserve all outputs, failure records and checksums locally. Verify transfers and close the evaluation runtime when authorized. Publish aggregate results only. Any change motivated by these outcomes gets a new version and needs a fresh validation cohort. No test-driven tuning of combined-v1.
