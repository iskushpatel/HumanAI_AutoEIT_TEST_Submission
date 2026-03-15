# GSoC AutoEIT — Test Submission

**Author:** Iskush Patel  
**Project:** AutoEIT — Automated Scoring of Elicited Imitation Tasks  
**Email:** human-ai@cern.ch | Subject: *Evaluation Test: AutoEIT*

---

## Overview

This repository contains my complete submissions for both evaluation tests for the **AutoEIT GSoC project**. The project's ultimate goal is to build an end-to-end automated pipeline that can (1) transcribe learner speech from audio, and (2) assign a linguistically motivated score to each response — replacing or augmenting time-intensive manual grading of Spanish Elicited Imitation Tasks (EIT).

I completed **both tests**, so this submission demonstrates the full pipeline from raw audio to final scores.

---

## Repository Structure

```
gsoc_AutoEIT_test_submission/
│
├── Specific_Test-I/           ← Test I: Audio-to-Text Transcription
│   ├── Techical_Summary.md    ← Technical write-up
│   ├── data/                  ← 4 participant MP3 recordings + input Excel
│   ├── notebook/              ← Jupyter notebook + PDF export (Colab)
│   └── output/                ← Completed transcription Excel file
│
└── Specific_Test-II/          ← Test II: Automated Scoring System
    ├── Technical_Summary.md   ← Technical write-up
    ├── data/                  ← Input transcription Excel file
    ├── notebook/              ← Jupyter notebook + PDF export (Colab)
    └── output/                ← Completed scores Excel file
```

---

## Test I — Audio File Transcription

> **Task:** Generate transcriptions of 4 sample participant audio files (30 sentences each), preserving disfluencies and avoiding correction of participant errors.

### Approach

I used OpenAI's **Whisper** (`medium` variant) through the `faster-whisper` library, building a four-stage pipeline on top of raw ASR output:

| Stage | Tool | Purpose |
|---|---|---|
| Preamble Trim | `pydub` | Removes 12-min admin audio from participant `038012-2A` |
| Waveform QA | `librosa` + `matplotlib` | Confirms EIT speech-burst/silence structure visually |
| ASR | `faster-whisper` (VAD on) | Converts audio to timed text segments |
| Silence-Gap Chunking | Custom `chunk_by_silence()` | Re-merges segments into sentence-level utterances using a 2.5 s gap |
| Slot Alignment | Custom `align_to_slots()` | Maps utterances to exactly 30 slots; flags under/over-runs |
| Post-processing | `postprocess()` | Normalises noise tokens → `[XXX]`; preserves all disfluencies |
| Excel Output | `openpyxl` | Writes transcriptions into per-participant tabs |

Key design choices: **language lock** (`language="es"`) to prevent misclassification as Portuguese/Catalan; `condition_on_previous_text=False` to avoid error propagation across sentence boundaries; `temperature=0` for reproducibility.

### Outputs

- 📓 **Notebook:** [`Specific_Test-I/notebook/AutoEIT_Test1_Transcription.ipynb`](Specific_Test-I/notebook/AutoEIT_Test1_Transcription.ipynb)
- 📄 **PDF export:** [`Specific_Test-I/notebook/AutoEIT_Test1_Transcription.ipynb - Colab.pdf`](<Specific_Test-I/notebook/AutoEIT_Test1_Transcription.ipynb - Colab.pdf>)
- 📊 **Results:** [`Specific_Test-I/output/AutoEIT_Test1_Transcriptions_Completed.xlsx`](Specific_Test-I/output/AutoEIT_Test1_Transcriptions_Completed.xlsx)
- 📝 **Technical summary:** [`Specific_Test-I/Techical_Summary.md`](Specific_Test-I/Techical_Summary.md)

---

## Test II — Automated Scoring System ⭐

> **Task:** Implement a reproducible script that applies the meaning-based Ortega (2000) rubric to transcribed EIT responses, producing sentence-level scores (0–4) for each utterance.

This is the component I invested the most time in, and I believe it is the most intellectually interesting part of the AutoEIT challenge. Assigning a linguistically valid score automatically requires the system to genuinely *understand* meaning — not merely count matching words.

### Core Design Philosophy

A single metric cannot capture the rubric's intent. A purely string-matching approach would penalise paraphrases; a purely semantic approach would ignore verbatim accuracy. I designed a **three-metric hybrid** that mirrors the way a human evaluator reads a response:

1. **Structural Alignment** — *Did the learner reproduce the exact sentence?*  
2. **Semantic Preservation** — *Is the full meaning present, even if worded differently?*  
3. **Core Idea Coverage** — *Which key concepts were captured?*

### Pipeline Architecture

```
Stimulus Sentence ──┐
                    ├─► edit_distance_ratio()      ─► Score 4 (≥ 0.95)
Learner Response ───┤
                    ├─► semantic_similarity()       ─► Score 3 (sim > 0.75 AND cov > 0.70)
                    │        ↑
                    │   Sentence Transformers        ─► Score 2 (sim > 0.50 AND cov ≥ 0.45)
                    │   (multilingual MiniLM-L12)
                    │
                    └─► content_words() / coverage() ─► Score 1 (cov ≥ 0.20 OR sim > 0.25)
                              ↑                         Score 0 (otherwise)
                    RoBERTa lemmatization
                    (es_dep_news_trf)
```

### Implementation Details

**1. Transformer-Based Lemmatization (`es_dep_news_trf`)**

Rather than using a rule-based stemmer, I employed the RoBERTa-powered `es_dep_news_trf` spaCy model for context-aware lemmatization and POS tagging. This ensures that morphological variants (*fuman* → *fumar*, *corriendo* → *correr*) are correctly unified before coverage is calculated — preventing the system from unfairly penalising a learner who correctly captured an idea but used a different tense or inflection.

The `content_words()` function filters exclusively for **Nouns, Verbs, Adjectives, Adverbs, and Proper Nouns** — the POS tags that carry propositional meaning — rather than comparing all tokens. This operationalises the linguistic concept of "Idea Units" directly in code.

**2. Levenshtein Edit Distance (`rapidfuzz`)**

The `edit_distance_ratio()` function provides a precision anchor for Score 4. An edit distance ratio ≥ 0.95 indicates a near-verbatim response, which the rubric defines as the highest proficiency category. Using `rapidfuzz` ensures this computation is efficient even on larger datasets.

**3. Multilingual Sentence Embeddings (`sentence-transformers`)**

The semantic bridge between Scores 2 and 3 is the most linguistically interesting component. A `paraphrase-multilingual-MiniLM-L12-v2` model maps both the stimulus and the response into a shared high-dimensional semantic space. The resulting **cosine similarity** score captures meaning preservation independent of surface form — correctly treating synonyms, word-order variation, and minor grammatical slips as equivalent to the target when the propositional content is intact.

This "human-like" component is what lifts the system beyond a keyword counter.

**4. Scoring Decision Tree**

| Score | Label | Decision Criteria |
|---|---|---|
| **4** | Exact Match | Edit distance ratio ≥ 0.95 |
| **3** | Meaning Preserved | Semantic similarity > 0.75 **AND** Idea Unit coverage > 70% |
| **2** | Close Meaning | Similarity > 0.50 **AND** coverage ≥ 45% |
| **1** | Partial/Unrelated | Coverage ≥ 20% **OR** similarity > 25% |
| **0** | Abandoned/Silence | None of the above |

### Evaluation

The notebook includes three live demonstrations that validate the system's behaviour before applying it to participant data:

- **Demo 1 — Idea Unit identification:** Verifies that `content_words()` correctly isolates the lexical core of a sentence.
- **Demo 2 — Synonym handling:** Confirms that semantically equivalent responses (different surface words, same meaning) yield high similarity scores, as expected for Score 3.
- **Demo 3 — Grammar change recognition:** Demonstrates that the system correctly identifies tense or agreement changes while still capturing meaning.

### Outputs

- 📓 **Notebook:** [`Specific_Test-II/notebook/Test-II_implementation.ipynb`](Specific_Test-II/notebook/Test-II_implementation.ipynb)
- 📄 **PDF export:** [`Specific_Test-II/notebook/Test-II_implementation.pdf`](Specific_Test-II/notebook/Test-II_implementation.pdf)
- 📊 **Results:** [`Specific_Test-II/output/AutoEIT_Test2_Transcriptions_Completed.xlsx`](Specific_Test-II/output/AutoEIT_Test2_Transcriptions_Completed.xlsx)
- 📝 **Technical summary:** [`Specific_Test-II/Technical_Summary.md`](Specific_Test-II/Technical_Summary.md)

---

## Technology Stack

| Library | Purpose |
|---|---|
| `faster-whisper` | Transformer-based multilingual ASR (Test I) |
| `pydub` | Audio slicing and preprocessing (Test I) |
| `librosa` | Waveform analysis and visualisation (Test I) |
| `spacy` + `es_dep_news_trf` | RoBERTa-powered lemmatization and POS tagging (Test II) |
| `sentence-transformers` | Multilingual sentence embeddings for semantic similarity (Test II) |
| `rapidfuzz` | Fast Levenshtein edit distance (Test II) |
| `scikit-learn` | Cosine similarity computation (Test II) |
| `pandas` / `openpyxl` | Excel I/O for both tests |

---

## How to Run

All code is implemented as **Google Colab notebooks** and can be run cell-by-cell without any local environment setup.

1. Open the relevant notebook in [Google Colab](https://colab.research.google.com/).
2. Run the installation cell to install all dependencies.
3. Upload the corresponding data file when prompted.
4. Execute the remaining cells in order — the final cell writes the output Excel file and triggers a download.

Notebooks are also available as PDF exports (with cell outputs) for immediate review without execution.
