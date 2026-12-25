# CARE-VERIFY — Kaggle notebooks

`CARE_VERIFY_v2_revision_kaggle.ipynb` is a single notebook that applies the *Final research revision roadmap* (25 Dec 2026):
corrected Holm verdicts with a topic-level permutation check, a PubMedQA label-scoring audit with exact full-sequence scoring,
evidence-free B0 shown everywhere, a help/hurt audit, a new pre-declared selective-evidence gate (C5), provenance isolation
(source audit, P0–P3 variants, stress transformations), zero-shot vs target-calibrated transfer kept apart, efficiency,
reproducibility, Tables A–E, Figures 1–5 and quality gates G1–G9.

## Run on Kaggle
1. Import the notebook. Settings: GPU T4 x2, Internet On.
2. Optional (recommended): Add Input → the earlier notebook version's output. Its LLM/NLI caches are reused, so unchanged prompts are not
   re-scored, and its tables are re-analysed read-only in `frozen_previous_run/`.
3. Run All. Outputs: `/kaggle/working/CARE_VERIFY/outputs/` and `/kaggle/working/care_verify_outputs.zip`.
