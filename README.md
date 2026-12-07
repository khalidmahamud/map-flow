# MAP-Flow

**MAP-Flow: a multi-annotator mixture prior for few-step flow-based segmentation of ambiguous medical images**

Khalid Bin Mahamud Bhuiya, Department of Computer Science, American International University-Bangladesh

> **Code status:** the code, trained models and per-image test results will be released here upon publication.

## Abstract

Experts often disagree about where a boundary lies in a medical image. Stochastic segmentation models represent this disagreement by sampling several plausible segmentations. Flow-based models are among the most accurate, but their quality drops with only one or two network evaluations per sample. The Flow Stochastic Segmentation Network (Flow-SSN) starts every sample from noise around one average prediction. We propose MAP-Flow, which instead starts from one of several candidate outlines, each learned from annotators who draw outlines of similar size, and lets the flow refine it. We compared the two models on lung nodules in computed tomography (LIDC-IDRI) and the optic cup in fundus photographs (REFUGE-MultiRater), with identical networks, an equal training budget and three seeds. With one evaluation, MAP-Flow reduced the generalised energy distance between samples and annotations by 47% and 35%, respectively. One evaluation of MAP-Flow matched ten of Flow-SSN, which made sampling at that quality more than eight times faster. At equal budget, MAP-Flow was also more accurate than single-pass baselines on LIDC-IDRI, but not on REFUGE-MultiRater. The released Flow-SSN models, trained 2-30 times longer, remained more accurate at ten evaluations. A prior built around the annotators thus lets flow-based models sample diverse segmentations in one or two steps.

## Datasets

- [LIDC-IDRI](https://www.cancerimagingarchive.net/collection/lidc-idri/) (lung nodules in CT, four annotators)
- REFUGE-MultiRater (optic cup in fundus photographs, seven annotators)

## Built on

[Flow Stochastic Segmentation Networks](https://github.com/biomedia-mira/flow-ssn) (De Sousa Ribeiro et al., ICCV 2025).

## Citation

A BibTeX entry will be added once the preprint has an arXiv identifier.
