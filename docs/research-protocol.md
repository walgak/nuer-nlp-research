# Proposed research protocol

## Objective

Measure the contribution of structured bilingual review to translation quality for Thok Naath, and identify which review stages are most valuable relative to their effort. Bidirectional text translation is the measurable first step toward the longer-term spoken interpretation goal.

## Data and design

1. Pilot the rubric and alignment checks on approximately 50–100 English–Thok Naath pairs. Identify inadequate translations, orthographic problems and cases where dialect context is needed.
2. Aim for approximately 1,500–2,000 matched training pairs as reviewer capacity permits. Preserve the original pair, first fluent bilingual correction, independent second review and adjudicated wording as separate versions.
3. Compare three training conditions: original source pairs, first-corrected pairs, and independently reviewed pairs. Retain matched source coverage, training configuration and compute budget. Report exclusions and attrition; do not force bad alignments into the experiment.
4. Independently author and translate approximately 200–300 evaluation examples, with appropriate consent. Cover everyday conversation, educational examples and fictional humanitarian service scenarios. Do not use identifiable stories, real complaints or sensitive personal records. Keep all variants and related examples together in a single data partition; reserve this test material before training.

The existing production review process uses a minimum of three independent matching agreements, with five for everyday vocabulary. The experimental second-review stage is a separate research condition; it is not a relaxation of production validation or export eligibility.

## Models

Use the existing lightweight neural translation prototype as an engineering baseline. Assess feasibility of a multilingual pretrained sequence-to-sequence model, such as mT5, in the pilot. Check tokenizer coverage of Thok Naath orthography, digit support and input limitations. If feasible, fine-tune a small model or use parameter-efficient adaptation. Compare conditions using identical checkpoints, optimization settings and fixed evaluation examples. Use multiple seeds where resources allow.

## Evaluation

- **Human meaning preservation:** bilingual judges who did not create the candidate evaluated, blinded to condition and presentation order. Use the companion rubric. Record serious omissions, additions, changed names, reversed negation, quantities and units.
- **Automatic comparison:** report chrF/chrF++ against independent references; use coverage and exact-match results as complementary diagnostics, not proof of meaning.
- **Dialect and spelling:** accept legitimate alternatives; distinguish linguistic errors from orthographic preferences and record uncertainty.
- **Efficiency:** record review time, decisions, disagreements, adjudication, and incremental benefits of each condition.
- **Uncertainty:** report sample sizes, per-direction results, inter-rater agreement and variation across examples and seeds when practical.
- **Leakage:** check source IDs, normalized duplicates, alternative translations and near-duplicates against evaluation partitions. Score model outputs directly; translation-memory matches are not model performance.

A pilot may also assess FLORES-200 Nuer coverage for an external comparison, with any overlap disclosed. The existing reference dataset is not a claim to a new benchmark.

## Compute and deliverables

Initial planning allowance: approximately 100–150 GPU hours, CPU preprocessing and secure storage; refine after the pilot. Proposed outputs are a transparent research report, reproducible experimental scripts, the review rubric and a separately consented evaluation dataset under agreed licences where ethically and legally appropriate. No permission to redistribute third-party source text is presumed.

No experiment described here has been reported as completed.
