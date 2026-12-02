# CellGemma pressure test: plan, written before any model output was seen

Model: google/cellgemma-e4b @ 6212145e (released 2026-12-01). Local 8-bit MLX copy on an M5, 24 GB.
Settings match the official code: temperature 0.7, plus top_k 64 and top_p 0.95 from generation_config.json.

## T0 Is my copy faithful?
Teacher-force the same text through the original bf16 weights (transformers, CPU) and the 8-bit MLX copy.
PASS: top-1 next-token agreement >= 90% and median KL <= 0.05. If it fails, no later result counts.

## T1 Do the 2 official examples run?
Panobinostat (tahoe) and MYC knockdown (k562). PASS: ends by itself, >= 95% valid signed genes.

## T2 Repeatability
Same prompt, 5 samples. Report overlap of the top 50 genes and correlation of the predicted change.

## T3 Does it read the drug? (tahoe, 1 control cell)
Panobinostat vs: same molecule with SMILES written differently, name only, SMILES only,
name of one drug with SMILES of another, made-up name with no SMILES, DMSO, and a 100x lower dose.
Compare each difference with the sample-to-sample noise from T2. A difference inside that noise counts as NO effect.

## T4 Accuracy on knockdowns it never saw (the main test)
Truth: Replogle K562 essential raw bulk, change vs pooled non-targeting controls.
Held out: 46 genes in the VCC validation + test lists (report: quarantined from all Nadig/Replogle training).
(Corrected below: the report says this only for the test-list genes.)
Probably seen: 35 genes from the VCC training list.
Metric: Pearson of predicted vs true change over all shared genes, also without the target gene itself.
Baselines: (a) shipped global mean shift, (b) mean of all non-held-out K562 knockdowns in the same data.
Control: score each prediction against OTHER genes' truth (wrong-gene match). If right and wrong match
score the same, the model is not using which gene was knocked down.
PASS: beats (a) and (b), and right-gene beats wrong-gene, each with a paired bootstrap 95% CI above 0.
Primary set: all held-out genes. Secondary: strong effects only (>= 50 changed genes by mann_whitney_counts).

## Known differences from the paper (so absolute scores will not match exactly)
Whole-condition pseudobulk truth instead of their k=3 micro-pseudobulks, fewer control cells per gene,
8-bit weights. Read the gaps between rows, not the absolute score.

## Scope change, 1 Dec 2026, made before any T4 output existed
Cut to a proof of concept, because generation runs at about 6 to 8 tokens per second on this laptop.
- T0: 1 prompt (the MYC example), 200 generated tokens. Same pass rule.
- T1: the MYC example only. Panobinostat was run for 120 tokens as a speed check, so it is not a result.
- T2 (repeatability) and T3 (does it read the drug?): not run.
- T4: the first 20 of the 46 held-out genes, in the random order already fixed by seed 0 in scripts/t4_run.py.
  1 control cell and 1 sample per gene. No probably-seen genes, so there is no memorization check.
- T4 pass rule unchanged. With 20 genes the intervals are wide: a miss means "not shown", not "shown to fail".

## Note added after T0 ran, before any T4 result was scored
macOS has no fast bf16 CPU kernels, so in T0 the original-weights run does its matrix multiplies and attention
in float32 and rounds each result back to bf16. The weights are the original bf16 files, unchanged.

## Correction, 1 Dec 2026, made before any T4 output was scored or read
The T4 section overstates what the report says. Its cross-dataset holdout rules (page 33) say the VCC test
targets were kept out of training in all 4 Nadig & Replogle cell lines, K562 included. The report splits VCC
into Train, Val and Test subsets, but it does not say the validation targets were kept out of K562 training.
- Of the 46 held-out genes, 28 are on the VCC Test list (kept out, per the report) and 18 are on the
  Validation list (not confirmed either way).
- Of the 20 tested genes, 12 are on the Test list and 8 are on the Validation list.
- The pass rule is unchanged and still uses all 20 genes. The scorer now also reports the Test-list and
  Validation-list genes on their own. With 12 and 8 genes, a gap between them is a hint, not proof.
