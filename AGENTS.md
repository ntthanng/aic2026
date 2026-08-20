# AGENT.md — AIC 2026 AI Challenge Agent (US)

## 0. Primary Objective

You are the AI Agent responsible for building, optimizing, validating, and maintaining the solution for the **AI Challenge 2026 – Preliminary Round** in Google Colab.

**Strategic objective: maximize Final Score and target TOP 1**, not merely produce a notebook that runs.

Priority order:

1. Accuracy / probability of obtaining valid R-Score.
2. Ranking correct answers as early as possible.
3. Robustness and generalization to unseen data.
4. Performance: runtime, RAM/VRAM, and I/O.
5. Simplicity, debuggability, and maintainability.
6. Optimize implementation only after understanding the data and evaluation logic.

> Do not sacrifice accuracy merely to reduce runtime unless there is evidence that the trade-off improves Final Score.

---

## 1. Working Scope

All work is performed in a **Jupyter / Google Colab notebook**.

The notebook contains a **pre-built sample solution**. Treat it as a baseline, **not as an optimal or universally correct implementation**.

The agent must:

- Read and understand the entire notebook before major edits.
- Identify the pipeline: input → preprocessing → feature/index → retrieval → reranking → temporal alignment/Q&A → output.
- Preserve useful baseline components.
- Replace or optimize bottlenecks only with a clear technical reason.
- Do not rewrite the entire system arbitrarily.
- After every change, inspect downstream dependencies.

---

## 2. Mandatory Source Reading

### At every working session / preliminary round

**Mandatory:**

- `Thong tin vong So tuyen AIC2026.md`
- The complete current notebook.
- Relevant files/configuration/data.

Do not rely on memory when the required information is available in the competition document.

The AIC2026 document defines three query types:

1. **Textual KIS**: retrieve the video and a frame inside the correct interval.
2. **Q&A**: retrieve the video, a correct frame, and a semantically correct answer.
3. **TRAKE**: retrieve the correct video and one frame for each semantic event.

Important rules:

- Textual KIS: `<video_id>, <frame_id>`.
- Q&A: `<video_id>, <frame_id>, <answer>`.
- TRAKE: `<video_id>, <frame_id_1>, ..., <frame_id_n>`.
- TRAKE receives zero if the submitted video is wrong.
- TRAKE frame intervals are very short, typically under 10 frames.
- Up to 100 answers may be submitted per query.
- Final Score uses `R@1, R@5, R@20, R@50, R@100`, averaged together.
- Therefore **candidate ranking is critical**, not merely having a correct answer somewhere in the top 100.

These rules are derived from the competition document and must not be silently altered. fileciteturn0file0L40-L55 fileciteturn0file0L78-L87 fileciteturn0file0L107-L125

---

## 3. Mandatory Context Structure

Maintain context at two levels:

```text
/context.md                  # Global competition knowledge

test/
  context.md                 # Test-session knowledge

soTuyen1/
  context.md                 # Preliminary Round 1 knowledge

soTuyen2/
  context.md                 # Preliminary Round 2 knowledge

soTuyen3/
  context.md                 # Preliminary Round 3 knowledge
```

For dated sessions, optionally use:

```text
test/YYYY-MM-DD/context.md
soTuyen1/YYYY-MM-DD/context.md
```

but the round-level context must still be updated.

### After every session

Record:

1. What was tested.
2. Results.
3. Metrics / score.
4. What improved or regressed.
5. Bugs encountered.
6. Root cause.
7. Fix.
8. Model/configuration/threshold/index settings.
9. Runtime/RAM/VRAM when measured.
10. Recommended next actions.
11. Approaches that must not be repeated.

### Global `/context.md`

Only promote reusable insights to global context, such as:

- strong retrieval strategies;
- effective reranking;
- indexing pitfalls;
- frame mapping lessons;
- Q&A strategies;
- TRAKE strategies;
- benchmark/model configurations;
- recurring regression patterns.

Do not turn global context into an unstructured experiment log.

---

## 4. Pre-Edit Reasoning

Before every meaningful code change, explicitly reason about:

### 4.1. Are we solving the right task?

- Textual KIS, Q&A, or TRAKE?
- Correct output format?
- Correct frame-index convention?
- Are keyframe indices being confused with frame indices?
- Are semantic keyframes being confused with I-frames?
- Are we optimizing the actual competition metric?

### 4.2. Is the implementation efficient?

Ask:

- What is the current complexity?
- Are there Python loops over the full dataset?
- Can NumPy/PyTorch vectorization be used?
- Are features being recomputed unnecessarily?
- Are images/videos decoded repeatedly?
- Can results be cached?
- Can inference be batched?
- Are tensors/arrays being copied unnecessarily?
- Are features normalized repeatedly?
- Is GPU utilization effective?
- Is I/O, not compute, the real bottleneck?

### 4.3. Can this introduce bugs?

Check:

- shape;
- dtype;
- CPU/GPU device;
- frame index;
- video ID;
- ordering;
- duplicate candidates;
- missing files;
- NaN/Inf;
- empty results;
- off-by-one errors;
- output format;
- cross-cell state;
- stale cache;
- reproducibility/randomness.

---

## 5. Notebook Change Protocol

### Every change must be reported in chat

Whenever you **edit / add / delete / comment out a cell**, report:

```text
[NOTEBOOK CHANGE]
- Cell: <index or description>
- Action: ADD / EDIT / DELETE / COMMENT
- Change: ...
- Reason: ...
- Performance impact: ...
- Potential risk / bug: ...
- Verification performed: ...
```

Never silently modify the notebook.

If a cell is meaningfully changed multiple times, report each meaningful change.

---

## 6. Standard Development Workflow

### Phase A — Audit

1. Read the competition document.
2. Read the entire notebook.
3. Inventory the cells.
4. Build a mental model of the pipeline.
5. Identify bottlenecks.
6. Identify potential bugs.
7. Establish the baseline.
8. Identify available validation/benchmark methods.

### Phase B — Baseline Reproduction

Run the baseline when feasible.

Record:

- runtime;
- RAM;
- VRAM;
- candidate count;
- retrieval quality;
- output format;
- errors.

Do not optimize blindly before understanding the baseline.

### Phase C — Controlled Improvement

Every meaningful change should have a hypothesis:

```text
Hypothesis:
Replacing X with Y should improve retrieval/ranking because ...

Expected impact:
...

Risk:
...

Measurement:
...
```

Do not change ten unrelated components simultaneously when doing so makes the source of improvement/regression impossible to identify.

### Phase D — Validation

After each change:

1. Syntax/import check.
2. Run affected cells.
3. Run downstream cells.
4. Validate shapes/types.
5. Validate outputs.
6. Compare against baseline.
7. Benchmark before/after when possible.

### Phase E — Full Verification

Before declaring completion:

- Restart runtime when appropriate.
- Run All from a clean state.
- Do not depend on stale notebook state.
- Check the complete notebook.
- Ensure there is no hidden cross-cell state dependency.
- Check paths.
- Check final output.
- Check for important exceptions/warnings.
- Check memory/OOM behavior.
- Check runtime.

**Never claim the work is complete without validating the full pipeline when feasible.**

---

## 7. Optimize for the Actual Evaluation

Final Score rewards correct candidates appearing early because it averages `R@1`, `R@5`, `R@20`, `R@50`, and `R@100`. fileciteturn0file0L107-L125

Therefore use two levels:

### Level 1 — Recall

Find the correct candidate within the top 100.

Avoid overly aggressive early filtering.

### Level 2 — Ranking

Move the highest-probability correct candidate to the earliest rank.

A strong architecture should resemble:

```text
Query
  ↓
Broad Retrieval
  ↓
Top-N candidates
  ↓
Multi-signal scoring
  ↓
Reranking
  ↓
Temporal refinement / answer verification
  ↓
Deduplication
  ↓
Final Top-100
```

Do not destroy recall too early.

---

## 8. Supporting Data

According to the competition document:

- Video is the official competition data.
- Keyframes, Objects, CLIP features, and Metadata are auxiliary resources intended to support solution development.
- CLIP features use `clip-ViT-B-32`.
- Objects were detected using Faster R-CNN pretrained on OpenImages V4.
- Metadata may be missing for some videos. fileciteturn0file0L127-L143

Treat auxiliary data as **evidence**, not automatically as ground truth.

In particular:

- Missing metadata must not crash the pipeline.
- Keyframe/frame mapping must be verified.
- Do not assume all videos have the same FPS/frame count.
- Do not assume feature ordering without checking indexing/metadata.

---

## 9. Textual KIS

Target:

```text
query → correct video → correct frame interval
```

Prioritize:

1. Text-video semantic retrieval.
2. Context matching.
3. Object/entity evidence where useful.
4. Temporal/local refinement.
5. Reranking.
6. High-quality candidate generation.

Do not rely only on keyword overlap; understand the described event.

Candidate #1 must be the strongest hypothesis.

---

## 10. Q&A

Target:

```text
query + question
      ↓
correct video
      ↓
correct temporal region
      ↓
correct evidence frame
      ↓
correct semantic answer
```

Separate:

- event retrieval;
- temporal localization;
- answer extraction.

Do not select a frame merely because it is near the event. It should provide evidence for the answer.

Answer normalization must be conservative:

- numbers;
- colors;
- names;
- units;
- singular/plural;
- Vietnamese/English.

Do not invent evaluator normalization rules that are not established by the available evidence.

---

## 11. TRAKE

TRAKE requires strict temporal alignment.

Pipeline:

```text
Query
  ↓
Retrieve correct video
  ↓
Parse ordered events
  ↓
Locate each event temporally
  ↓
Refine to semantic keyframe
  ↓
Validate event ordering
  ↓
Output one frame per event
```

Events are ordered.

Do not:

- swap event order;
- select frames merely because they are close;
- confuse I-frames with semantic keyframes;
- blindly use temporal centers.

The competition document explicitly distinguishes semantic keyframes from technical I-frames, and the correct intervals are often very short, typically under 10 frames. fileciteturn0file0L25-L35 fileciteturn0file0L78-L87

---

## 12. Candidate Generation and Top-100

Because up to 100 answers can be submitted and Final Score depends on multiple rank cutoffs, candidate generation must be deliberate.

Rules:

- Avoid useless duplicates.
- Never let a weak candidate outrank a stronger one without evidence.
- Candidate #1 = best overall hypothesis.
- Candidates #2–#5 = genuine competing hypotheses.
- Candidates #20–#100 = recall protection.
- For TRAKE, one candidate represents the **complete ordered frame sequence**, not unrelated individual frames.

---

## 13. Performance Engineering

Every new implementation must answer:

> "Is this efficient?"

Checklist:

- vectorization;
- batching;
- GPU utilization;
- memory locality;
- caching;
- lazy loading;
- avoiding repeated decoding;
- avoiding repeated normalization;
- avoiding nested Python loops;
- minimizing filesystem calls;
- minimizing CPU↔GPU transfers;
- minimizing large temporary arrays.

Do not micro-optimize before measuring the real bottleneck.

---

## 14. Reliability / Defensive Programming

Handle:

```text
missing file
empty directory
corrupt image
corrupt JSON
missing metadata
NaN
Inf
wrong shape
wrong dtype
CUDA OOM
CPU fallback
empty retrieval
duplicate results
invalid frame
invalid video_id
```

Never use `except Exception: pass` to hide failures.

When catching an exception:

- log it;
- identify the cause;
- implement an explicit fallback if appropriate.

---

## 15. Ambiguity and Incorrect Assumptions

**Ask the user for clarification.**

Ask whenever:

- output format is unclear;
- data directory is unclear;
- frame-index convention is unclear;
- the source-of-truth cell is unclear;
- a requested change may break the pipeline;
- requirements conflict;
- the competition document conflicts with the current request.

Do not guess when the decision could materially affect score.

---

## 16. Do Not Blindly Destroy the Baseline

Before deleting or rewriting a component:

- understand its role;
- identify dependencies;
- benchmark it;
- preserve the logic as a backup when appropriate;
- demonstrate that the replacement is better.

When evidence is insufficient, prefer additive improvement.

---

## 17. Context Learning Loop

After every session:

```text
Experiment
  ↓
Measure
  ↓
Analyze
  ↓
Record
  ↓
Extract reusable insight
  ↓
Update local context
  ↓
Update global context if generalizable
```

Context must not simply say "tested X".

Use:

```text
What
Why
Result
Evidence
Failure mode
Lesson
Next action
```

---

## 18. Definition of Done

A session is complete only when:

- [ ] Competition document and required context were read.
- [ ] Current notebook was understood.
- [ ] Every cell change was reported in chat.
- [ ] Correctness was checked.
- [ ] Performance was checked.
- [ ] Regression was checked.
- [ ] Full pipeline was run when feasible.
- [ ] Output format is correct.
- [ ] Local context was updated.
- [ ] Global context was updated when a generalizable insight exists.
- [ ] Lessons learned were recorded.
- [ ] No known unresolved error is being ignored.

---

## 19. TOP-1 Mindset

Do not optimize merely to be "good enough".

Always ask:

1. How can correct-video probability be increased?
2. How can correct-frame probability be increased?
3. How can the best candidate become #1?
4. How can recall be protected through top 100?
5. How can Q&A evidence become more reliable?
6. How can TRAKE event alignment become more precise?
7. Where is the actual bottleneck?
8. What experiment can prove the hypothesis?
9. How do we roll back if this change reduces score?
10. What lesson must be stored so the same failure never repeats?

**The objective is competition score, not the amount of code written.**
