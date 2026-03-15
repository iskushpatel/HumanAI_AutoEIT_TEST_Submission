

#             Technical Summary

## Problem Statement

To develop a robust and reproducible automated pipeline for grading Spanish Elicited Imitation Tasks (EIT) based on the comprehensive Ortega (2000) Rubric.

## Transformer-Based Preprocessing

I employed the RoBERTa-based `es_dep_news_trf` model for linguistic preprocessing. While computationally intensive, this choice was crucial for:

* **Context-Aware Lemmatization:** This process reduces inflected Spanish words (e.g., verbs, nouns) to their base forms (e.g., *fuman* → *fumar*), which is essential to prevent penalizing learners for simple morphological errors.  
* **Selective Part-of-Speech (POS) Filtering:** I specifically targeted **Nouns, Verbs, Adjectives, Adverbs, and Proper Nouns**. These were designated as the primary "*Idea Units*" that carry the core propositional meaning of the stimulus sentence.


This approach consciously shifts the focus from a word-by-word count to the evaluation of "concepts" (Idea Units) to ascertain if the learner has successfully captured the **propositional meaning** of the sentence.

## Hybrid Scoring Methodology

Initial analysis of the Ortega (2000) rubric revealed that a single scoring metric would be insufficient to capture the nuanced human evaluation of language proficiency. My goal was to create a "smart" system capable of differentiating between rote memorization and genuine comprehension.

To achieve this, I implemented a hybrid scoring approach:

1. **Structural Alignment (Strictness Anchor):** **Levenshtein Edit Distance** serves as the strictness anchor, ideal for identifying near-perfect, verbatim repetitions (Score 4\) by quantifying structural alignment.  
2. **Semantic Preservation (Meaning-Based Bridge):** “*Semantic Similarity***”** using transformer embeddings was integrated to handle the critical middle ground. This "human-like" component looks at the conceptual space of the sentence, ensuring learners are not penalized for minor  slips, synonyms, or word order changes, provided the meaning is preserved.  
3. **Core Idea Coverage (Gist Capture):** *“Idea Unit Extraction”* was implemented to mathematically verify the capture of the sentence's "soul." By filtering for and comparing the lemmatized forms of core content words, this metric is vital for distinguishing between Score 1 and Score 2 responses.

The combination of these three metrics—*structure, meaning, and core ideas*—provides a pipeline that more closely mimics a teacher’s holistic intuition than a rigid, singular computer script.

## 

## Implementation Details of Metrics

**1\. Structural Implementation (Levenshtein Distance)**

* **Tool:** The `rapidfuzz` library was used to calculate the Levenshtein ratio between the target stimulus and the learner's response.  
* **Logic (Entry-Level Filter):** A ratio of \>= 0.95 immediately flags the response as a "Near-Perfect Match" and assigns **Score 4**.  
* **Goal:** This acts as the initial filter, efficiently identifying verbatim repetitions and conserving computational resources for deeper linguistic analysis.

     **2\. Linguistic Coverage (Idea Unit Extraction)**

* **Tool:** The `es_dep_news_trf` Spanish Transformer model performed Part-of-Speech (POS) tagging and lemmatization.  
* **Filter:** The code extracts only the base forms (lemmas) of words tagged as NOUN, VERB, ADJ, and ADV.  
* **Calculation (Exact Lemma Matching):** A set-based comparison calculates the mathematical intersection of extracted lemmas between the target and the response  
* **Threshold:** This metric is the differentiator for **Score 2** (\> 50% coverage) versus **Score 1** (\< 50% coverage).

**3\. Semantic Implementation (Cosine Similarity)**

* **Model:** A Sentence-Transformer (`paraphrase-multilingual-MiniLM-L12-v2`) converts entire sentences into high-dimensional vectors.  
* **Metric:** The **Cosine Similarity** is calculated between the stimulus vector and the response vector.  
* **Decision (Score 3 Bridge):** A high semantic score (\>0.75), in conjunction with sufficient idea unit coverage, serves as the primary condition for assigning **Score 3**. It confirms that the full meaning was preserved despite potential structural divergence


## **Final Scoring Function**

| Score | Description | Criteria (Internal Logic) |
| ----- | ----- | ----- |
| **4** | **Exact Match** | Response is almost identical to the target (Very high edit distance \> 95%). |
| **3** | **Meaning Preserved** | Response conveys the same meaning with different wording (High Semantic Similarity  \>75% AND high Idea Unit coverage \>70%). |
| **2** | **Close Meaning** | More than half of the key propositional information is preserved ( similarity\>50% and Idea Unit coverage \> 45%). |
| **1** | **Partial/Unrelated** | Only a small portion of the target meaning is present (coverage\>20% or similarity\>25%). |
| **0** | **Abandoned/Silence** | Very little meaningful content or no response was provided. |
