# AIC 2026 - Global Context

## Overview
This file tracks global competition knowledge, reusable insights, and effective strategies for the AIC 2026 Preliminary Round.

## Known Strategies & Observations
- **Retrieval Pipeline Architecture**: Broad retrieval -> Top-N candidates -> Multi-signal scoring -> Reranking -> Temporal refinement / answer verification -> Deduplication -> Final Top-100.
- **Evaluation Metric**: Final Score is the average of R@1, R@5, R@20, R@50, and R@100. High ranking of the correct answer is critical. Do not destroy recall too early.
- **Query Types**: 
  - Textual KIS (Output: `video_id, frame_id`)
  - Q&A (Output: `video_id, frame_id, answer`)
  - TRAKE (Output: `video_id, frame_id_1, ..., frame_id_n`)
- **TRAKE specifics**: Semantic keyframes are distinct from technical I-frames. The temporal window for semantic keyframes is usually very short (under 10 frames). Order of events strictly matters.
- **Data Attributes**: The official competition data is the Video. Keyframes, Objects, CLIP features (clip-ViT-B-32), and Metadata are auxiliary.

## Reusable Insights
*(To be populated as we run experiments and optimize the pipeline)*

## Recurring Regression Patterns / Pitfalls to Avoid
- Blindly assuming feature ordering without checking indexing/metadata.
- Allowing missing metadata to crash the pipeline.
- Over-aggressive early filtering destroying recall before reranking can happen.
- Confusing technical I-frames with semantic keyframes (especially in TRAKE).
- Relying on keyword overlap alone instead of understanding the described event context.
