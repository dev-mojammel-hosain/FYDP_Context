# Methodological, Strategic & Analytical Handoff: Multimodal Crowd Stance Detection & Media Trial Alignment Framework (FYDP)

> **Document Scope:** This handoff document is a pure research, methodological, and strategic synthesis of our Final Year Design Project (FYDP). It contains **no programming code or implementation syntax**. Instead, it documents our theoretical framing, experimental design decisions, dataset insights, empirical findings, failure-mode discoveries, and analytical solutions so you can continue advising on thesis writing, result interpretation, error analysis, and next-step research strategy in Claude.

---

## 1. Core Research Vision & Theoretical Framing

### 1.1 Beyond Binary Veracity: Why Crowd Stance Matters
Traditional automated misinformation detection treats veracity as a static binary classification problem (`Fake` vs. `Real`) based solely on the publisher's content. However, in real-world social media ecosystems, the societal harm of a false claim depends heavily on **how the crowd receives, interprets, and responds to it**:
* If a fabricated post is immediately refuted or questioned by commenters, its deceptive impact is neutralized by collective intelligence.
* If a fabricated post is overwhelmingly validated and amplified by commenters, it triggers a **Media Trial**—a state of public deception and false consensus.

### 1.2 The Four-Class Crowd Stance Taxonomy (`SDQC` + `OOC`)
To model public reaction systematically, every user reply is classified into one of four mutually exclusive pragmatic stances relative to the source post (headline and accompanying image):
1. **`SUPPORT`:** Validates, agrees with, reinforces, or defends the claim or visual premise of the post.
2. **`DENY`:** Refutes, contradicts, exposes manipulation, or disproves the claim or visual authenticity of the post.
3. **`QUERY`:** Expresses skepticism, asks clarifying questions, or demands external verification and evidence.
4. **`OOC` (Out-of-Context / Social Noise):** Off-topic chatter, spam, bot replies, bare hyperlinks without commentary, or platform moderation artifacts (such as deleted or removed comment placeholders).

### 1.3 The Post-Level Media Trial Alignment Framework
Comment-level predictions are aggregated into a post-level diagnostic framework through a two-stream architecture:
* **Stream A (Unified Multimodal Stance Extraction):** Extracts comment-level stances using a Vision-Language Model (VLM), filters out `OOC` noise, and computes a normalized **3D Crowd Stance Vector** representing the proportions of substantive discourse: $[S\%, D\%, Q\%]$.
* **Stream B (Ground-Truth News Authenticity):** Captures the verified veracity label of the underlying post ($\text{Fake}$ or $\text{Real}$).
* **Cross-Referencing Alignment Matrix:** Intersects the dominant crowd stance with post veracity to produce four diagnostic outcomes:

| Ground-Truth Veracity | Dominant Crowd Stance | Diagnostic Outcome | Societal Interpretation |
| :--- | :--- | :--- | :--- |
| **REAL** | Any Stance ($S, D,$ or $Q$) | **Standard Public Discourse** | Normal organic engagement around factual content. |
| **FAKE** | Dominant **`SUPPORT`** ($S > D$ and $S > Q$) | **Successful Media Trial** | **Critical Risk:** Public deception and false consensus achieved. |
| **FAKE** | Dominant **`DENY`** ($D > S$ and $D > Q$) | **Mitigated Misinformation** | Collective intelligence successfully debunked the false claim. |
| **FAKE** | Dominant **`QUERY`** ($Q > S$ and $Q > D$) | **Suspicious Claim** | Crowd exhibits active skepticism and demands proof. |

Formally, for any post where substantive discourse exists ($S + D + Q > 0$), a **Successful Media Trial** ($\text{MediaTrial} = 1$) is triggered if and only if:
$$\text{Veracity} = \text{Fake} \quad \land \quad S > D \quad \land \quad S > Q$$
Posts consisting exclusively of `OOC` noise ($S + D + Q = 0$) are explicitly pruned from post-level aggregation so noise never masquerades as public consensus.

---

## 2. Strategic Decision-Making

### 2.1 Model Selection Strategy: Zero-Shot Vision-Language Models (VLMs)
Rather than training task-specific supervised classifiers that overfit to a single platform's vocabulary, we adopted **zero-shot multimodal instruction-tuned VLMs**:
* **Why Multimodal over Text-Only:** On visual-first platforms like Reddit (Fakeddit), user comments frequently rely on visual coreference (e.g., pointing out Photoshop artifacts, unnatural shadows, cropping, or visual satire) that cannot be understood from the headline alone.
* **Why Cross-Model Comparison (`Llama-3.2-11B-Vision-Instruct` vs. `Qwen3-VL-8B-Instruct`):**
  * **`Llama-3.2-11B-Vision-Instruct`** represents a gated cross-attention fusion architecture that injects visual features into language transformer layers.
  * **`Qwen3-VL-8B-Instruct`** represents a native dynamic-resolution multimodal architecture optimized for fine-grained visual detail and OCR alignment.
  * Comparing both models under identical zero-shot prompting establishes whether architectural advances in visual-textual grounding translate into higher stance accuracy and lower class confusion.

### 2.2 Dual-Benchmark Dataset Strategy
To prove both **multimodal depth** and **cross-domain generalization**, we structured evaluation across two complementary benchmarks:
1. **Fakeddit Human Validation Subset (Primary Multimodal Testbed):**
   * Comprises **934 human-annotated comments across 50 posts**, with **100% visual coverage** (all 50 post images verified and paired with headlines and comments).
   * Enables evaluation of visual-textual coreference, image resolution sensitivity, subreddit community dynamics, and post-level Media Trial alignment.
2. **RumourEval 2019 — Balanced Validation & Test Splits (Cross-Platform Conversational Benchmark):**
   * Evaluates generalization on established rumour-stance benchmarks spanning **Twitter** and **Reddit** conversational threads (`source_text` + `reply_text`) without relying on paired imagery.
   * Testing on both the balanced validation split and the held-out test split ensures prompt decisions are not overfitted to validation artifacts.

### 2.3 Prompt Engineering Strategy: Minimalist Pragmatic Boundaries
A core strategic decision was to keep prompts **concise, role-anchored, and strictly zero-shot** (no few-shot examples that might bias class priors):
* Each prompt frames the model as an *"NLP misinformation researcher evaluating crowd discourse on news media"* and enforces a single-token categorical output (`SUPPORT`, `DENY`, `QUERY`, or `OOC`).
* **Prompt V1 $\rightarrow$ Prompt V2 Refinement:** Rather than rewriting the entire prompt when errors were observed, we applied targeted boundary clarification exclusively to the `OOC` category—explicitly instructing the model to treat bare URLs/links, spam, bot replies, and deleted/removed placeholders as `OOC`. This preserved direct comparability with V1 while fixing systematic noise misclassifications.

### 2.4 Evaluation & Governance Strategy
* **Multi-Metric Rigor:** Because crowd stance datasets are naturally imbalanced (`SUPPORT` and `DENY` vastly outnumber `QUERY`), raw accuracy alone is misleading. We standardized on **Macro F1-Score** (the official RumourEval benchmark metric), **Weighted F1-Score**, **Per-Class F1**, and **Cohen's Kappa ($\kappa$)** to measure inter-rater agreement beyond chance against human ground truth.
* **Data Hygiene & Non-Destructive Auditing:** Master ground-truth sheets remain strictly read-only. Output artifacts were streamlined to eliminate redundant label columns, retaining only clean metadata alongside a single human ground-truth column and a single model prediction column, while analytical metadata (error ranks, visual cue flags, resolution tiers) are isolated in dedicated diagnostic reports.
* **Fault-Tolerant Execution Strategy:** Because multi-hundred-row VLM inference on cloud GPUs is vulnerable to session timeouts, we instituted an incremental row-by-row persistence and resumption strategy so no completed inference work is ever lost.

---

## 3. Key Findings & Empirical Insights

### 3.1 Fakeddit Human Annotation Audit & Label Distribution Dynamics
During dataset auditing and annotation refinement across the **934 validated comments (50 posts)**, two distinct ground-truth distributions were observed:

| Stance Class | Initial Sheet Count | Refined Sheet Count | Net Shift | Analytical Takeaway |
| :--- | :---: | :---: | :---: | :--- |
| **`SUPPORT`** | 514 (55.03%) | 482 (51.61%) | $-32$ | Dominant crowd behavior; high baseline prior. |
| **`DENY`** | 324 (34.69%) | 317 (33.94%) | $-7$ | Second largest class; strong presence on fake posts. |
| **`QUERY`** | 33 (3.53%) | 40 (4.28%) | $+7$ | Rare minority class; hardest for zero-shot models to recall. |
| **`OOC`** | 63 (6.75%) | 95 (10.17%) | $+32$ | Grew by over 50% after strict audit of links and deleted posts. |
| **Total** | **934 (100%)** | **934 (100%)** | **0** | Balanced across 50 multimodal posts (50/50 images verified). |

* **Key Finding 1 — Noise Masquerading as Agreement:** In the initial human annotation pass, 32 comments were labeled as `SUPPORT` and 7 as `DENY` despite consisting of off-topic jokes, bare URLs, or deleted/removed markers. Reclassifying them into `OOC` (raising `OOC` from 63 to 95) established a much cleaner boundary between substantive discourse and social noise.
* **Key Finding 2 — Severe Minority Scarcity (`QUERY`):** At ~3.5%–4.3% of total discourse, `QUERY` represents the primary bottleneck for Macro F1-Score, as subtle skepticism or rhetorical questions are easily absorbed into `DENY` or `OOC`.

### 3.2 Prompt V1 Failure Modes & The Need for OOC Boundary Guidance
* **Key Finding 3 — Literal Interpretation of Deleted/Removed Artifacts:** Under Prompt V1, when a comment contained platform placeholders (such as deleted or removed markers) or standalone hyperlinks, the VLM attempted to infer a stance relative to the headline rather than recognizing the absence of user discourse, inflating false positives in `SUPPORT` and `DENY`.
* **Key Finding 4 — Impact on Post-Level Media Trials:** Because post-level Media Trial detection relies on majority voting ($S > D$ and $S > Q$), misclassifying `OOC` noise as `SUPPORT` artificially tips borderline `Fake` posts into false-positive `Successful Media Trials`. Filtering `OOC` accurately at the comment level is therefore directly responsible for post-level diagnostic validity.

### 3.3 Visual-Textual Coreference & Domain Stratification Insights
* **Key Finding 5 — Discourse Modality Split:** Separating Fakeddit comments into **Visually Grounded Comments** (explicitly referencing visual elements such as photos, edits, shadows, faces, cropping, or artwork) versus **Purely Textual Comments** reveals whether visual grounding improves stance precision or introduces multimodal distraction.
* **Key Finding 6 — Cross-Platform Structural Shift (Fakeddit vs. RumourEval 2019):**
  * Fakeddit discourse consists of top-level Reddit comments reacting directly to a headline + image pair, often using visual humor or satire.
  * RumourEval 2019 spans both **Twitter** (short, conversational, hashtag/mention-heavy replies) and **Reddit** (longer, nested threaded discussions) where no image is supplied in the prompt. Evaluating Qwen3-VL-8B across both platforms tests whether a multimodal backbone retains strong pure-text pragmatic reasoning across short (1–5 words), medium (6–15 words), and long ($>15$ words) replies.

---

## 4. Analytical & Methodological Solutions Implemented

To resolve every bottleneck discovered during experimentation, we established five concrete methodological solutions:

1. **Targeted Prompt V2 (`OOC` Boundary Clarification):**
   * Added explicit recognition rules inside the `OOC` definition for standalone links/URLs, spam, bot replies, and deleted/removed placeholders while leaving `SUPPORT`, `DENY`, and `QUERY` definitions intact for controlled ablation against Prompt V1.
2. **Deterministic Stance Normalization & Fallback Handling:**
   * Standardized all raw model outputs and human annotations into the canonical 4-class taxonomy (`SUPPORT`, `DENY`, `QUERY`, `OOC`), preventing formatting variations (e.g., `SUPPORTS`, `COMMENT`, `OUT OF CONTEXT`) from corrupting evaluation metrics.
3. **Serially Ranked Confusion-Pair Error Analysis:**
   * Rather than inspecting misclassifications in random order, all errors are automatically grouped by confusion pair ($\text{True}_X \rightarrow \text{Pred}_Y$) and ranked from the highest-frequency error group to the lowest. This allows immediate identification of the #1 systematic confusion pattern (e.g., `True_OOC -> Pred_SUPPORT` or `True_QUERY -> Pred_DENY`) for thesis error analysis tables.
4. **Multi-Level Granular Reporting:**
   * Automated generation of stratified diagnostic breakdowns across:
     * **Comment-Level Metrics:** Accuracy, Macro F1, Weighted F1, Cohen's $\kappa$, and $4 \times 4$ Confusion Matrix.
     * **Post-Level Aggregation:** Media Trial detection accuracy and inter-rater $\kappa$ after `OOC` pruning.
     * **Stratified Slices:** `Fake` vs. `Real` veracity (Fakeddit), `Visually Grounded` vs. `Purely Textual` discourse, `Image Resolution Tiers`, `Subreddit Communities`, `Twitter` vs. `Reddit` platforms (RumourEval 2019), and `Reply Length Tiers`.
5. **Lean, Standardized Result Schemas:**
   * Enforced strict column governance across all exported datasets—eliminating duplicate label columns and extraneous image dimension/color columns from primary prediction sheets so downstream statistical analysis and thesis tables remain clean and reproducible.

---

## 5. Recommended Next Steps for Continuing in Claude

When resuming this project in Claude, you are positioned to focus directly on **analysis, synthesis, and thesis writing**:
1. **Cross-Model & Cross-Dataset Synthesis:** Paste the generated `.txt` evaluation reports from `Llama-3.2-11B-Vision-Instruct (V2)` and `Qwen3-VL-8B-Instruct` (across Fakeddit, RumourEval Validation, and RumourEval Test) into Claude to construct comparative thesis tables and statistical significance discussions.
2. **Qualitative Error Taxonomy:** Use the serially ranked `_errors_report.txt` files to categorize the top error groups into linguistic/pragmatic failure modes (e.g., *Sarcasm & Satire Misinterpretation*, *Implicit Visual Debunking*, *Rhetorical Questions as Denial*, *Context-Dependent Short Replies*).
3. **Ablation & Prompt V3 Design (If Needed):** If `QUERY` recall or `OOC` precision remains a bottleneck on either model, use the top confusion pairs from the error reports to design a targeted Prompt V3 ablation or confidence-thresholding rule for post-level Media Trial aggregation.
4. **Thesis Chapter Drafting:** Use the Media Trial Alignment Framework (Section 1.3) and stratified findings (Section 3) to draft the **Methodology**, **Experimental Setup**, **Results & Discussion**, and **Error Analysis** chapters of your FYDP report.