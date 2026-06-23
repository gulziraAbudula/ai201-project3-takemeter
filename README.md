# TakeMeter: NBA Reddit Post Classifier

## Project Overview

TakeMeter classifies NBA Reddit posts into four discourse categories: **analysis**, **hot-take**, **reaction**, and **fact-telling**. This project fine-tunes DistilBERT on labeled posts and evaluates performance using accuracy, per-class metrics, and error analysis.

### Label Definitions

| Label | Definition |
| --- | --- |
| **analysis** | Explains or evaluates information using evidence, stats, or reasoning. |
| **hot-take** | Makes speculative, predictive, or unverified claims. |
| **reaction** | Expresses feelings, excitement, or invites discussion. |
| **fact-telling** | Reports what happened or what someone said, with minimal interpretation. |

---

## Evaluation Results

### Overall Accuracy

| Model | Accuracy |
| --- | --- |
| Base (llama-3.3-70b) | 0.6000 (60%) |
| Fine-tuned (DistilBERT) | 0.3333 (33%) |

Change: -0.2667 (29.3% drop)

### Per-Class Metrics (Fine-Tuned Model)

| Class | Precision | Recall | F1-Score | Support |
| --- | --- | --- | --- | --- |
| analysis | 0.00 | 0.00 | 0.00 | 7 |
| hot-take | 0.00 | 0.00 | 0.00 | 7 |
| reaction | 1.00 | 0.14 | 0.25 | 7 |
| fact-telling | 0.31 | 1.00 | 0.47 | 9 |

### Confusion Matrix (Fine-Tuned Model)

| True \ Predicted | analysis | hot-take | reaction | fact-telling |
| --- | --- | --- | --- | --- |
| **analysis** | 0 | 0 | 0 | 7 |
| **hot-take** | 0 | 0 | 0 | 7 |
| **reaction** | 0 | 0 | 1 | 6 |
| **fact-telling** | 0 | 0 | 0 | 9 |

---

## Wrong Prediction Analysis

### Error Pattern

**27 out of 30 predictions (90%) are classified as `fact-telling`.** The model collapsed into predicting a single class, indicating **class imbalance in training data** rather than boundary confusion.

### Case 1: Reaction → Fact-Telling

**Post:** "AutomaticCharge4169 | Thunder 1.Jordan 2.Kobe 3.Shai 4.Wade"

**True Label:** reaction | **Predicted:** fact-telling (confidence: 0.26)

**Why it failed:** The emoji and ranking format resembles neutral reporting, but the intent is expressive fandom. The model weights list-like structure (fact-telling signal) over emotional tone (reaction signal).

**Fix:** Add short-form fan posts with ranking/list structure to reaction class. Strengthen reaction guidelines for minimal-text posts.

### Case 2: Hot-Take → Fact-Telling

**Post:** "[Fischer] Timberwolves circled back with Bucks this week on Giannis... asking for even more now than they were at the deadline..."

**True Label:** hot-take | **Predicted:** fact-telling (confidence: 0.27)

**Why it failed:** The rumor post uses journalist-style reporting ("The X did Y"), which the model conflates with neutral fact-telling. The speculative intent is hidden under factual wording.

**Fix:** Increase hot-take examples that cite sources but remain unverified. Add trigger phrases ("could," "might," "reportedly") to hot-take training examples.

### Case 3: Analysis → Fact-Telling

**Post:** "Top 4 picks (AJ Dybantsa, Darryn Peterson, Cam Boozer, Caleb Wilson) averaged a combined 88.0 points in college. That'd be the highest sum in the entire 2000s."

**True Label:** analysis | **Predicted:** fact-telling (confidence: 0.28)

**Why it failed:** Analytical posts with explicit numbers can look like raw factual statements when reasoning is brief. The model struggles to detect interpretive framing in stat-heavy posts.

**Fix:** Add more compact, stat-driven analysis samples. Refine annotations to mark implicit interpretation in brief posts.

---

## Sample Classifications

| Post | Predicted Label | Confidence | Explanation |
| --- | --- | --- | --- |
| "Knicks beat Spurs 94-90 to secure NBA championship. Congratulations to the New York Knicks!" | fact-telling | 0.27 | Correct prediction. The post reports an outcome with minimal commentary. |
| "Thunder 1.Jordan 2.Kobe 3.Shai 4.Wade" | fact-telling | 0.26 | **Incorrect.** Should be reaction — expresses fandom preference through ranking. |
| "[Fischer] Boston Celtics inquired about Rudy Gobert. Timberwolves interested in Derrick White." | fact-telling | 0.27 | **Incorrect.** Should be hot-take — reports unverified trade rumors. |

---

## Reflection

### What the Model Captured vs. Intended

The model learned to identify `fact-telling` posts but failed to distinguish the other three classes. It treats `analysis`, `hot-take`, and `reaction` posts as if they were facts, collapsing them into one category.

**Root cause:** The training data likely has 3-4x more `fact-telling` examples than other classes. With imbalanced data, DistilBERT learned a shortcut: *"Predict `fact-telling` → 33% accuracy."* This is a **data distribution problem**, not a labeling or boundary problem.

**What was missed:** The model did not learn to detect:
- Interpretive framing in analytical posts (stats + reasoning)
- Speculation and unverified claims in hot-takes (rumor language, forecast signals)
- Emotional tone and personal expression in reactions (emoji, exclamations, casual voice)

### Spec Reflection

**One way the spec helped:** The spec requirement to define mutually exclusive label definitions forced explicit boundary checks. Before labeling each post, I asked: "Is this interpretation, reporting, reaction, or speculation?" This consistency rule reduced label drift.

**One way implementation diverged:** The spec expected high accuracy on balanced data. My implementation showed that the fine-tuned model underperformed the baseline (33% vs 60%), which was unexpected. Instead of hiding this, I prioritized transparent error analysis to identify the root cause (class imbalance) before retraining.

---

## AI Usage Disclosure

### Instance 1: Pattern Analysis on Wrong Predictions

**What I asked:** Analyze 15 misclassified examples from the fine-tuned model. Identify common themes — similar post length, sarcasm, specific label pairs, low-information posts, etc.

**AI output:** Identified that 90% of predictions collapse to `fact-telling`, found no semantic pattern in errors (short and long posts both fail, clear and ambiguous posts both fail), and diagnosed class imbalance as the root cause.

**What I changed/verified:** I verified the analysis myself by re-reading all 15 examples and confirmed the collapse pattern. I used the AI finding to structure my error analysis (root cause ≠ boundary confusion) rather than assuming label definitions were wrong.

### Instance 2: Pre-labeling Candidate Posts

**What I asked:** Use the 4-label taxonomy to suggest labels for an initial batch of Reddit posts.

**AI output:** Returned draft labels for ~20 posts.

**What I changed/verified:** I manually reviewed every AI-suggested label, applied corrections based on the label definitions, and kept only human-verified labels as final ground truth. No AI labels were accepted automatically.

---

## Next Steps

To improve the model:

1. **Balance training data** — Downsample `fact-telling` or upsample other classes to ~equal size.
2. **Retrain fine-tuned model** on balanced data.
3. **Expect accuracy improvement** to 50%+ if class imbalance was the main issue.