# Reproducibility Materials

## Paper

**Operationalizing Cultural Semantic Spans in Low-Resource Heritage Metadata: Evidence from Japanese--Chinese Ukiyo-e Titles**

This directory contains the compact reproducibility package accompanying the ICADL 2026 paper. It separates the instructions given to the human annotators from the prompts used by the two GPT segmentation systems.

Terminological note: the annotation task constructs a full-coverage title inventory. The paper distinguishes qualifying cultural semantic spans from supporting functional units retained for alignment. For example, the recurrent construction `之図` may qualify as a title-forming span, whereas an isolated grammatical `の` or generic `図` is retained without thereby being classified as a cultural semantic span. The original annotator instructions below are preserved as issued.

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

The accompanying paper is Zipei Liu and Akira Maeda, *Operationalizing Cultural Semantic Spans in Low-Resource Heritage Metadata: Evidence from Japanese--Chinese Ukiyo-e Titles*, accepted as a short paper at ICADL 2026. Its proceedings citation and DOI are not yet available.

Repository URL: https://github.com/LIUZIPEI-RYUSHIHAI/icadl2026-cultural-semantic-spans

No archival DOI has been assigned. Until an archived release exists, cite the repository URL and the specific Git commit used; add an archival DOI here only after it has actually been minted.

The original guidelines, prompts, and documentation in this release are licensed under CC BY 4.0. See [LICENSE.md](LICENSE.md) for terms and exclusions. The authors should confirm that all co-authors approve the public release and licensing before changing this repository's visibility.
