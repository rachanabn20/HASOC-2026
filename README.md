# HASOC 2026: Multilingual and Multimodal Offensive Content Analysis

**System Development and Experimental Study | FIRE 2026**

[![Workshop](https://img.shields.io/badge/Workshop-FIRE%202026-blue)](https://hasocfire.github.io/hasoc/official/index.html)
[![Domain](https://img.shields.io/badge/Domain-NLP%20%7C%20Multimodal%20AI-purple)](https://hasocfire.github.io/hasoc/official/index.html)
[![Languages](https://img.shields.io/badge/Languages-Tamil%20%7C%20Telugu%20%7C%20Punjabi%20%7C%20Multilingual-green)](https://hasocfire.github.io/hasoc/official/index.html)

## 1. Research Overview

The increasing prevalence of harmful, offensive, and context-dependent content on social media presents significant challenges for automated content understanding. These challenges become more pronounced in multilingual and low-resource language settings, where linguistic variation, code-mixing, cultural context, and multimodal expressions complicate conventional classification approaches.

This repository documents our experimental systems developed for **HASOC 2026 (Hate Speech and Offensive Content Identification)**, associated with the Forum for Information Retrieval Evaluation (FIRE 2026).

The study explores different computational strategies for multilingual text classification and multimodal social media analysis. It investigates the application of classical machine-learning techniques, pretrained language models, vision-language representations, and ensemble learning across the participating subtasks.

Rather than relying on a single modelling paradigm, the experiments examine task-specific architectures and feature representations according to the characteristics of the input data and prediction objectives.

## 2. Shared Task Description

The repository is organized into three subtasks.

| Subtask | Research Focus | Language / Data |
|---|---|---|
| Subtask 1 | Multimodal meme analysis and harmful-content classification | Tamil and Telugu |
| Subtask 2 | Multimodal sentiment classification of memes | Punjabi |
| Subtask 3 | Multilingual text classification and regret-related analysis | English, Tulu and Kannada |

### Subtask 1: Tamil and Telugu Meme Classification

This subtask investigates the identification of harmful and offensive characteristics in memes using textual and contextual information.

The experimental approach focuses on classical machine-learning-based classification and feature representations rather than deep-learning architectures.

**Research considerations:**
- Language-specific text preprocessing.
- Textual feature extraction.
- Classical machine-learning classification.
- Separate evaluation across Tamil and Telugu tracks.

**Reported performance:**

| Language | Macro F1-score | Official Rank |
|---|---:|---:|
| Tamil | 0.47261 | 3 |
| Telugu | 0.43121 | 9 |

### Subtask 2: Punjabi Multimodal Meme Sentiment Analysis

This subtask explores sentiment classification in Punjabi memes, where semantic interpretation requires consideration of both textual and visual information.

The experiments investigate combinations of pretrained vision-language encoders and language-specific text representations.

**Evaluated model combinations:**

1. SigLIP + XLM-R
2. CLIP ViT-B/16 + MuRIL
3. CLIP ViT-B/32 + DistilBERT

A soft-voting ensemble was employed to combine predictions from the individual model configurations.

**Evaluation results:**

| Evaluation | Macro F1-score |
|---|---:|
| Validation | 0.5563 |
| Official test evaluation | 0.404456 |

**Official leaderboard position:** 18

The difference between validation and official test performance highlights the challenges associated with generalization in multimodal, low-resource language classification.

### Subtask 3: Multilingual Regret Detection

This subtask investigates multilingual text classification across English, Tulu, and Kannada.

The experiments incorporate both conventional machine-learning techniques and deep-learning-based text representations.

**Explored approaches:**
- TF-IDF-based textual feature extraction.
- SentencePiece-based subword representation.
- Machine-learning classification.
- Deep-learning-based text classification.

**Reported performance:**

| Language | Macro F1-score | Official Rank |
|---|---:|---:|
| English | 0.6381 | 9 |
| Tulu | 0.6406 | 5 |
| Kannada | 0.9144 | 6 |

The results demonstrate variation in classification performance across the three language tracks, motivating further investigation into language-specific representations and model generalization.

## 3. Repository Organization

The repository follows a subtask-oriented structure to maintain separation between the experimental implementations.

```text
HASOC-2026/
│
├── Subtask1/
│   └── [Implementation and experimental files]
│
├── Subtask2/
│   └── [Implementation and experimental files]
│
├── Subtask3/
│   └── [Implementation and experimental files]
│
└── README.md
```

Each subtask directory contains its corresponding implementation and experimental resources.

## 4. Experimental Methodology

The experimental study considers different modelling strategies based on the characteristics of each task.

| Modelling Component | Techniques |
|---|---|
| Text representation | TF-IDF, SentencePiece, pretrained language models |
| Visual representation | SigLIP, CLIP |
| Language models | XLM-R, MuRIL, DistilBERT |
| Classification | Classical machine learning and neural classification |
| Ensemble learning | Soft voting |
| Evaluation | Macro F1-score |

The multimodal experiments investigate complementary representations of textual and visual information, while the text-based experiments examine feature-based and contextual language representations.

## 5. Overall Experimental Results

The following table summarizes the reported official test performance.

| Subtask | Track | Macro F1 | Rank |
|---|---|---:|---:|
| 1 | Tamil | 0.47261 | 3 |
| 1 | Telugu | 0.43121 | 9 |
| 2 | Punjabi | 0.404456 | 18 |
| 3 | English | 0.6381 | 9 |
| 3 | Tulu | 0.6406 | 5 |
| 3 | Kannada | 0.9144 | 6 |

*Note: The validation score for Subtask 2 is 0.5563. It is reported separately from the official test score.*

## 6. Reproducibility

The implementation files are organized according to their corresponding subtasks. Researchers interested in reproducing or extending the experiments should:

1. Navigate to the relevant subtask directory.
2. Review the available implementation files and experimental configurations.
3. Prepare the corresponding dataset in accordance with the official task guidelines.
4. Install the required dependencies used by the implementation.
5. Execute the experiments using the configurations specified in the respective files.

Dataset access and usage should follow the policies established by the respective task organizers.

## 7. Research Contributions

This work contributes an experimental investigation of different approaches to multilingual and multimodal social media content analysis.

The principal research aspects include:

- Investigation of classical machine-learning methods for multilingual classification.
- Exploration of vision-language representations for Punjabi meme understanding.
- Evaluation of ensemble-based multimodal prediction.
- Comparative investigation of subword and contextual text representations.
- Assessment of model performance across languages with differing resource availability.

The experiments also illustrate the importance of task-specific model selection rather than assuming that a single architecture will generalize equally well across different languages and modalities.

## 8. Acknowledgements

We acknowledge the organizers of HASOC 2026 and FIRE 2026 for providing the shared-task framework and facilitating research in multilingual and multimodal content analysis.

We also acknowledge the dataset contributors and research community working towards safer and more inclusive digital communication environments.

## 9. References and Resources

- **HASOC Official Website:** https://hasocfire.github.io/hasoc/official/index.html
- **HASOC 2026 Task Information:** https://hasocfire.github.io/hasoc/2026/
- **IMUSA – Punjabi Meme Understanding:** https://yashdman.github.io/IMUSA/
- **FIRE Workshop:** https://fire.irsi.res.in/

## 10. Repository

**GitHub:** https://github.com/rachanabn20/HASOC-2026

This repository is intended to serve as a research resource documenting the experimental approaches, implementation strategies, and evaluation outcomes associated with HASOC 2026.

---

*Research focus: Multilingual NLP · Multimodal Learning · Low-Resource Languages · Offensive Content Analysis*
