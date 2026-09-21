# Reproducibility Materials

## Paper

**Operationalizing Cultural Semantic Spans in Low-Resource Heritage Metadata: Evidence from Japanese--Chinese Ukiyo-e Titles**

This directory contains the compact reproducibility package accompanying the ICADL 2026 paper. It separates the instructions given to the human annotators from the prompts used by the two GPT segmentation systems.

## Contents

- `human_annotation_guidelines.md`: the instructions used for the blind two-annotator study, with an English rendering for readers and the original Chinese instructions supplied to the annotators.
- `prompts/cultural_span_segmentation.md`: the complete C1/C3 cultural-span segmentation prompt, including the eight few-shot examples used by the prompt builder and the user-message and retry templates.
- `prompts/generic_phrase_segmentation.md`: the complete C6 generic phrase-segmentation prompt, including the six few-shot examples used by the prompt builder and the user-message and retry templates.

## Experimental context

- Model: `gpt-4o-mini`
- Temperature: `0`
- Test set: 99 Japanese ukiyo-e titles
- Cultural-span prompt identifier in the experiment cache: `c1_structure_v3`
- Generic-prompt identifier in the experiment cache: `c6_generic_phrase_v1`
- Prompt examples were drawn from a ten-example development bank with zero title overlap with the 99-title test set.
- At inference time, the current title was excluded from the development-example bank. Because the development bank and test set had zero overlap, the generated system prompt was constant across the 99 test titles.
- Model outputs were cached and reused for evaluation.

## Scope

These files document the source-side segmentation experiment. The legacy `Structure--Ground--Select--Compose` protocol is not reproduced here because the five-condition title-composition experiment did not use parallel-vocabulary retrieval during inventory construction.

The repository does not include API credentials, model weights, annotator identities, or third-party collection data whose redistribution rights have not been established.

## Provenance

The prompts were generated without rewriting from the experiment implementation in `experiments/dh2026_five_conditions.py`. The few-shot content comes from `data/guideline_fewshot_dev.json`. The human instructions derive from `data/annotation_blind_20_README.md`.

## Citation and license

Repository URL, archival DOI, and licenses must be added before public release.
