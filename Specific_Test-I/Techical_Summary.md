

#              Technical Summary

## Problem Statement

To develop a robust and reproducible automated pipeline for transcribing Spanish Elicited Imitation Task (EIT) audio recordings with strict fidelity to the participant's actual speech, including disfluencies, false starts, and code-switching.

## Transformer-Based ASR Model

I employed OpenAI's **Whisper** (`medium` variant) via the `faster-whisper` inference library. While computationally intensive, this choice was crucial for:

* **Multilingual Robustness:** The `medium` model is trained on a large multilingual corpus and handles Spanish EIT audio with strong word error rates, correctly managing accent marks (e.g., *¿Cómo?*) and code-switched English intrusions.
* **Voice Activity Detection (VAD) Integration:** Whisper's built-in VAD filter (`min_silence_duration_ms=1500`) is critical for EIT audio, which contains long inter-sentence silence pauses (4–8 s) while the participant listens. This prevents the model from hallucinating filler content across silent gaps.
* **Language Locking (`language="es"`):** Explicitly locking the decoder to Spanish prevents misclassification of the audio as Portuguese or Catalan, a known failure mode for multilingual models on short Spanish utterances.

This approach consciously shifts from generic, unconstrained ASR to a **task-specific, linguistically-aware transcription pipeline** tuned for the structural properties of EIT recordings.

## Multi-Stage Pipeline Methodology

Initial analysis of the EIT protocol revealed that raw Whisper output is insufficient to produce a correctly aligned, slot-by-slot transcription. Whisper generates continuous segments based on acoustic events, not the discrete 30-sentence structure of the EIT task. My goal was to create a pipeline that enforces this structure automatically.

To achieve this, I implemented a multi-stage processing approach:

1. **Preamble Trimming (Pre-processing):** `pydub` is used to programmatically remove the 12-minute administrative preamble from participant `038012-2A` before ASR, ensuring the model only processes the relevant EIT stimulus-response audio.
2. **Silence-Gap Utterance Chunking (Segmentation):** A custom `chunk_by_silence()` function re-merges Whisper's raw segments into sentence-level utterances using a 2.5-second inter-segment gap threshold. This threshold is chosen because within-response hesitation pauses are typically <2 s, while inter-sentence EIT pauses are 4–8 s.
3. **Slot Alignment (Structure Enforcement):** A `align_to_slots()` function maps the resulting utterance chunks to exactly 30 sentence slots in order. Under-runs are filled with `[no response]`; over-runs trigger a diagnostic warning for manual review.
4. **Disfluency-Preserving Post-processing:** A `postprocess()` function normalises Whisper noise tokens (e.g., `[inaudible]`) to the protocol-specified `[XXX]` token while explicitly *preserving* false starts (trailing hyphens), ellipsis pauses, and participant grammatical errors. No "correction" of the participant's output is applied.

The combination of these four stages—*acoustic pre-processing, VAD-based segmentation, structural alignment, and protocol-compliant post-processing*—produces a pipeline that mirrors the manual transcription procedure described in the EIT protocol.

## 

## Implementation Details of Pipeline Stages

**1\. Pre-processing (Preamble Trimming)**

* **Tool:** The `pydub` library was used to load and slice the MP3 audio at a precise millisecond offset.
* **Logic:** A `TRIM_START_MS` dictionary defines per-participant trim points. Only `038012-2A` required trimming (12 minutes = 720,000 ms).
* **Goal:** Ensures Whisper processes only participant EIT responses, preventing the model from consuming context tokens or confidence budget on irrelevant administrative audio.

     **2\. Whisper ASR (Automatic Speech Recognition)**

* **Tool:** `faster-whisper` (`WhisperModel`, `medium` size) with GPU auto-detection; falls back to CPU with `int8` quantisation.
* **Parameters:** `beam_size=5` for deterministic best-path decoding; `temperature=0` for reproducibility; `word_timestamps=True` for alignment support; `condition_on_previous_text=False` to prevent error propagation across sentence boundaries.
* **Initial Prompt:** A bilingual EIT-context prompt biases the decoder toward Spanish vocabulary and instructs the model to preserve disfluencies, reducing the hallucination of "cleaned-up" output.

**3\. Silence-Gap Chunking & Slot Alignment**

* **Chunking Threshold:** A `gap_threshold=2.5 s` inter-segment gap is used to determine sentence boundaries. Segments separated by fewer than 2.5 s are merged into the same utterance; a larger gap triggers a new slot.
* **Confidence Tracking:** The worst (minimum) `avg_logprob` and the highest `no_speech_prob` across merged segments are retained per chunk, providing a conservative confidence estimate for each final utterance.
* **Alignment Safety:** If Whisper produces more than 30 chunks, a `WARNING` is printed and chunks are truncated; if fewer, remaining slots are filled with `[no response]`. Both conditions are flagged for human review.

**4\. Post-processing (Protocol Compliance)**

* **Noise Tokens:** Any Whisper bracket notation (e.g., `[music]`, `[applause]`) is converted to `[XXX]` using a regular expression, matching the EIT protocol's unintelligibility marker.
* **Disfluency Preservation:** The function explicitly does *not* strip trailing hyphens (false starts such as `"la-"`), ellipsis tokens (`"..."`), or non-standard vocabulary. This preserves the phonological and fluency data required for EIT scoring.
* **No Normalisation:** Spelling, grammar, and accent marks are left exactly as Whisper outputs them. Only whitespace normalisation (collapsing double spaces) is applied.


## **Final Pipeline Summary**

| Stage | Tool / Method | Purpose |
| ----- | ----- | ----- |
| **Preamble Trim** | `pydub` millisecond slice | Removes non-EIT audio before ASR to avoid wasted model capacity. |
| **Waveform Inspection** | `librosa` + `matplotlib` | Visual QA to confirm speech-burst/silence EIT structure and locate the trim point. |
| **ASR** | `faster-whisper` (`medium`, VAD on) | Converts audio to raw text segments with per-segment timing and confidence. |
| **Silence-Gap Chunking** | Custom `chunk_by_silence()` (2.5 s gap) | Re-segments Whisper output into sentence-level utterances aligned with EIT structure. |
| **Slot Alignment** | Custom `align_to_slots()` (30 slots) | Enforces the fixed 30-sentence EIT structure; flags under/over-run for review. |
| **Post-processing** | `postprocess()` regex + protocol rules | Normalises noise tokens to `[XXX]`; preserves all disfluencies and participant errors. |
| **Excel Output** | `openpyxl` | Writes cleaned transcriptions into Column C of each participant tab in the submission file. |
