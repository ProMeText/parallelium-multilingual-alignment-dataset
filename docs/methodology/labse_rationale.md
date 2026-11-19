# LaBSE and Alignment Quality

This document explains the role of **LaBSE** in the methodological background of the **Parallelium multilingual alignment dataset**, and why alignment quality is central when working with historical multilingual corpora.

## Purpose

Parallelium is designed to support experiments in multilingual alignment, historical NLP, and cross-lingual representation learning.

One possible use case is the adaptation or evaluation of multilingual sentence embedding models on historical textual material. In this context, **LaBSE** provides an important reference point because it is widely used for cross-lingual sentence representation and alignment tasks.

This document does not describe a specific fine-tuned model released with the dataset. Rather, it explains why carefully curated historical alignments are useful for model adaptation and evaluation.

## LaBSE in Brief

**LaBSE** stands for **Language-Agnostic BERT Sentence Embedding**. It is a multilingual sentence embedding model designed to map sentences from different languages into a shared semantic vector space.

In such a representation space, semantically equivalent sentences in different languages are expected to appear close to one another, while unrelated sentences should be more distant.

This makes LaBSE useful for tasks such as:

- cross-lingual sentence retrieval
- bitext mining
- multilingual semantic similarity
- sentence or segment alignment

## Relevance for Historical Multilingual Corpora

LaBSE and similar multilingual embedding models are usually trained on large-scale modern multilingual data. Historical texts, however, introduce forms of variation that are often underrepresented in such training data.

The Parallelium dataset is intended to expose models to challenges such as:

- non-standardized spelling
- historical morphology and syntax
- archaic vocabulary
- strong dialectal and linguistic variation
- non-literal translation practices
- paraphrase, omission, expansion, and restructuring

These features are especially important in medieval multilingual material, where semantic equivalence often does not correspond to literal or sentence-by-sentence translation.

## Relevance for Model Adaptation

Because historical texts differ substantially from modern standardized language, base multilingual models may not always represent them optimally.

A curated alignment dataset can support model adaptation by providing high-quality examples of semantic correspondence across historical language varieties.

Such data may be used to:

- evaluate existing multilingual embedding models on historical material
- fine-tune or adapt sentence embedding models
- test alignment methods under conditions of orthographic and semantic variation
- compare model behavior across scriptural and narrative corpora

The purpose of the dataset is therefore not only to provide aligned text, but also to offer controlled material for studying how multilingual models handle historical variation.

## Why Alignment Quality Matters

Sentence embedding models learn from the relationships encoded in aligned pairs or groups of texts. If the alignments are noisy, inconsistent, or semantically weak, they can provide misleading training or evaluation signals.

For historical corpora, this issue is especially important because surface similarity is often unreliable. Two segments may be semantically equivalent despite major differences in wording, word order, spelling, or narrative structure. Conversely, two segments may look similar while serving different textual or narrative functions.

For this reason, Parallelium prioritizes:

- semantic correspondence
- coherent segmentation
- manually validated alignments
- transparent documentation of alignment decisions
- preservation of historical and orthographic variation where possible

The goal is to favor alignment quality and interpretability over scale alone.

## Implications for Parallelium

The design of Parallelium reflects the assumption that high-quality historical alignments are valuable for multilingual NLP even when the dataset is smaller than modern automatically mined corpora.

This has several methodological consequences:

- alignment units must be semantically coherent
- non-literal correspondences should be represented rather than discarded when meaningful
- one-to-many and many-to-one alignments may be necessary
- uncertain or weak correspondences should not be forced
- documentation should make corpus-specific decisions explicit

These principles apply especially to the medieval prose corpus, where narrative structure may vary substantially across witnesses and translations. They also help frame the scriptural corpus as a complementary resource with more stable reference structures.

Together, these components make Parallelium a controlled dataset for studying multilingual alignment across both stable and structurally divergent historical textual traditions.