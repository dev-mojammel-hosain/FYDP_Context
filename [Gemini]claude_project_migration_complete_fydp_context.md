# Project Migration & Complete Context Handoff: Multimodal Crowd Stance Detection & Media Trial Alignment Framework (FYDP)

> **Purpose of This Document:** This file captures the entire chronological conversation, debugging history, dataset specifications, exact prompts, Google Drive directory structure, CSV schemas, model configurations, evaluation metrics, and Mermaid.js architecture diagrams from our prior sessions. Use this document to onboard Claude with zero loss of context or technical detail.

---

## 1. Project Overview & Research Objective

* **Project Type:** Final Year Design Project (FYDP) in Multimodal NLP & Computational Social Science.
* **Core Research Problem:** Evaluating zero-shot Vision-Language Models (VLMs) on **4-class crowd stance classification** (`SUPPORT`, `DENY`, `QUERY`, `OOC`) across social media news discourse, and aggregating comment-level stances into a post-level **Media Trial Alignment Framework** to diagnose public deception (`Successful Media Trial`) versus collective debunking (`Mitigated Misinformation`) or skepticism (`Suspicious Claim`).
* **Compute Environment:** Google Colab with NVIDIA T4 GPU (`cuda:0`, 16 GB VRAM) and Google Drive mounted at `/content/drive`.
* **Models Evaluated:**
  1. `meta-llama/Llama-3.2-11B-Vision-Instruct` (4-bit NF4 quantized via `bitsandbytes`)
  2. `Qwen/Qwen3-VL-8B-Instruct` (4-bit NF4 quantized via `bitsandbytes`)
* **Datasets Evaluated:**
  1. **Fakeddit Human Validation Subset** (`human_validation_sheet.csv` + local post images in `downloaded_image/`)
  2. **RumourEval 2019 Validation Set** (`rumoureval_2019_validation_balanced.csv`)
  3. **RumourEval 2019 Test Set** (`rumoureval_2019_test.csv`)

---

## 2. Chronological Session History, Bugs Resolved & User Requirements

Every interaction, error, architectural adjustment, and user constraint from day one to the latest turn is logged below in exact sequence:

### Turn 1: Fixing `NameError` in `Llama-3.2-11B-Vision-Instruct` (Prompt V2)
* **Issue Encountered:** After mounting Google Drive, verifying `934 valid comments across 50 posts` (`50/50 post images on disk`), and downloading/loading `meta-llama/Llama-3.2-11B-Vision-Instruct` (21.3 GB reconstructed into 4-bit NF4 on `cuda:0`), inference crashed at row `0` with:
  ```text
  NameError: name 'title' is not defined
  ```
* **Root Cause:** `build_prompt_v2(post_title, comment_text)` accepted `post_title` and `comment_text` as function parameters, but its internal f-string referenced `{title}` and `{comment}`.
* **Fix Applied:** Replaced `{title}` and `{comment}` with `{str(post_title).strip()}` and `{str(comment_text).strip()}`, and added `is_llama32_loaded_on_gpu(MODEL_ID)` so re-running the Colab cell triggers `[GPU CACHE HIT]` without re-downloading weights.

### Turn 2 & Turn 3: Runtime Disconnection & Mandatory Per-Row Google Drive Flushing (`os.fsync`)
* **Issue Encountered:** The Colab runtime stopped mid-run (before reaching row 50), and the user found **no CSV saved in Google Drive**.
* **Root Causes:**
  1. The original script only checkpointed every 50 rows (`(idx + 1) % 50 == 0`), so stopping before row 50 wrote nothing.
  2. Google Colab's Drive FUSE mount buffers file writes in local cache and only syncs asynchronously; abrupt runtime stops discard buffered writes.
* **Fix Applied (Mandatory Rule for All Scripts):**
  * Write/append to the target CSV **after every single completed row**.
  * Immediately call `f.flush()` followed by `os.fsync(f.fileno())` inside the file context manager so the OS and Google Drive FUSE client commit each row to Drive immediately.
  * On startup, check `os.path.exists(final_csv_path)`, count completed rows, and set `start_idx = len(predictions)` for exact-row resumption.

### Turn 4 & Turn 5: Eliminating Duplicate Label Columns in Fakeddit CSV
* **User Feedback:**
  * Initially noted too many unnecessary/duplicate label columns (`human_clean`, `llm_v1_clean`, `llm_v2_clean`, `llm_v2_raw_output`) and asked for only `human_label` and `v2_label`.
  * When all metadata columns were stripped down to 2 columns, the user clarified: **keep all context columns** (`serial_no`, post metadata, image metadata, comment text, `is_correct`), and **only remove duplicate stance label columns** so that `human_label` and `v2_label` are the strictly only two stance label columns in `llama_3_2_vision_fakeddit_refined_v2.csv`.
* **Fix Applied:** Defined `DUPLICATE_LABEL_COLS = {"llm_prediction", "human_clean", "human_label_clean", "llm_v1_clean", "llm_v2_clean", "llm_v2_raw_output"}` and exported `base_context_cols + ["human_label", "v2_label", "is_correct"]`.

### Turn 6 & Turn 7: Running `Qwen/Qwen3-VL-8B-Instruct` on Fakeddit Human Validation
* **User Requirements:**
  * Evaluate `Qwen/Qwen3-VL-8B-Instruct` with image input on `human_validation_sheet.csv`.
  * Exclude image dimension (`width`, `height`, `megapixels`) and color mode (`color_mode`) columns from the exported CSV.
  * Export **strictly 7 columns** in the exact order:
    `submission_id`, `2_way_label`, `clean_title`, `image_url`, `comment_text`, `llm_prediction`, `human_label`
* **Bug Encountered & Fixed:** When integrating the user's prompt snippet (`{title}` and `{comment}` inside `build_prompt(post_title, comment_text)`), `NameError: name 'title' is not defined` occurred at row `0`. Fixed by explicitly defining `title = str(post_title).strip()` and `comment = str(comment_text).strip()` at the top of `build_prompt`.

### Turn 8: Running `Qwen/Qwen3-VL-8B-Instruct` on RumourEval 2019 Validation Set
* **User Requirements:**
  * Evaluate `Qwen/Qwen3-VL-8B-Instruct` on `rumoureval_2019_validation_balanced.csv`.
  * Save all outputs inside `/content/drive/MyDrive/FYDP Testing/RumourEval 2019/`.
  * Export **6 columns**: `split`, `id`, `source_text`, `reply_text`, `stance_label`, `llm_prediction`.

### Turn 9: Running `Qwen/Qwen3-VL-8B-Instruct` on RumourEval 2019 Test Set
* **User Requirements:**
  * Run the identical pipeline, prompt, per-row `os.fsync` persistence, and reporting structure on `rumoureval_2019_test.csv`, saving outputs inside `/content/drive/MyDrive/FYDP Testing/RumourEval 2019/`.

### Turn 10 & Turn 11: Restoring Exact System Architecture Mermaid.js Diagram
* **User Requirements:** Requested the exact Mermaid.js diagram code corresponding to their 4-stage multimodal pipeline diagram (`1. Multimodal Input Layer` $\rightarrow$ `2. Parallel Feature & Multimodal Stance Extraction` $\rightarrow$ `3. Media Trial Alignment Framework` $\rightarrow$ `4. Diagnostic Outcomes`). Provided in Section 8 below.

---

## 3. Google Drive Directory Map & File Inventory

### Base Directory: `/content/drive/MyDrive/FYDP Testing`

| File / Folder Path | Role | Schema / Notes |
| :--- | :--- | :--- |
| `human_validation_sheet.csv` | **Input (Read-Only)** | Ground-truth Fakeddit human validation dataset (934 valid rows across 50 posts). **Never overwrite.** |
| `downloaded_image/` | **Input (Read-Only)** | Local post images stored as `{submission_id}.{ext}` (`50/50` verified on disk). |
| `/content/drive/MyDrive/fyp_multimodal_project/raw_data/multimodal_train.tsv` | **Input (Read-Only)** | Optional metadata lookup (`id`, `subreddit`, `6_way_label`) for subreddit-level breakdown in reports. |
| `llama_3_2_vision_fakeddit_refined_v2.csv` | **Output CSV** | Context columns + strictly 2 stance label columns (`human_label`, `v2_label`) + `is_correct`. Flushed per row. |
| `llama_3_2_vision_fakeddit_refined_v2_report.txt` | **Output Report** | Full evaluation metrics, V1 vs. V2 comparison, confusion matrix, veracity & multimodal audit. |
| `llama_3_2_vision_fakeddit_refined_v2_errors.csv` | **Output Error CSV** | Misclassified rows sorted serially by descending confusion-pair frequency (`True_X -> Pred_Y`). |
| `llama_3_2_vision_fakeddit_refined_v2_errors_report.txt` | **Output Error TXT** | Human-readable serially sorted error log with raw model outputs. |
| `qwen3_vl_8b_fakeddit_validation.csv` | **Output CSV** | Strictly 7 columns: `submission_id`, `2_way_label`, `clean_title`, `image_url`, `comment_text`, `llm_prediction`, `human_label`. |
| `qwen3_vl_8b_fakeddit_validation_report.txt` | **Output Report** | Full Qwen3-VL-8B evaluation report on Fakeddit human validation set. |
| `qwen3_vl_8b_fakeddit_validation_errors.csv` & `_errors_report.txt` | **Output Errors** | Serially sorted error analysis for Qwen3-VL-8B on Fakeddit. |

### Subdirectory: `/content/drive/MyDrive/FYDP Testing/RumourEval 2019`

| File Path | Role | Schema / Notes |
| :--- | :--- | :--- |
| `rumoureval_2019_validation_balanced.csv` | **Input (Read-Only)** | Balanced RumourEval 2019 validation split (`split`, `id`, `source_text`, `reply_text`, `stance_label`). |
| `qwen3_vl_8b_rumoureval2019_validation.csv` | **Output CSV** | Strictly 6 columns: `split`, `id`, `source_text`, `reply_text`, `stance_label`, `llm_prediction`. |
| `qwen3_vl_8b_rumoureval2019_validation_report.txt` | **Output Report** | Official Macro F1, Accuracy, Kappa, Platform breakdown (Twitter vs. Reddit), Reply Length tiers. |
| `qwen3_vl_8b_rumoureval2019_validation_errors.csv` & `_errors_report.txt` | **Output Errors** | Serially sorted error breakdown for RumourEval 2019 validation set. |
| `rumoureval_2019_test.csv` | **Input (Read-Only)** | RumourEval 2019 test split (`split`, `id`, `source_text`, `reply_text`, `stance_label`). |
| `qwen3_vl_8b_rumoureval2019_test.csv` | **Output CSV** | Strictly 6 columns: `split`, `id`, `source_text`, `reply_text`, `stance_label`, `llm_prediction`. |
| `qwen3_vl_8b_rumoureval2019_test_report.txt` | **Output Report** | Official Macro F1, Accuracy, Kappa, Platform breakdown, Reply Length tiers for test set. |
| `qwen3_vl_8b_rumoureval2019_test_errors.csv` & `_errors_report.txt` | **Output Errors** | Serially sorted error breakdown for RumourEval 2019 test set. |

---

## 4. Datasets, Label Normalization & Observed Ground-Truth Statistics

### 4.1 Label Normalization & 4-Class Taxonomy (`SDQC` / `OOC`)
All ground-truth and predicted labels are mapped to the canonical 4-class taxonomy `CLASSES = ["SUPPORT", "DENY", "QUERY", "OOC"]`:

```python
LABEL_NORMALIZER = {
    "SUPPORT": "SUPPORT", "SUPPORTS": "SUPPORT", "S": "SUPPORT",
    "DENY": "DENY", "DENIES": "DENY", "D": "DENY",
    "QUERY": "QUERY", "QUERIES": "QUERY", "Q": "QUERY",
    "OOC": "OOC", "COMMENT": "OOC", "OUT OF CONTEXT": "OOC", "O": "OOC"
}
```

### 4.2 Fakeddit Human Validation Dataset (`human_validation_sheet.csv`)
* **Total Validated Scope:** `934` valid comments across `50` unique posts (`submission_id`), with `50/50` post images verified on disk.
* **Observed Ground-Truth Class Counts Across Session Runs:**
  * *Initial Snapshot (Run 1):* `SUPPORT`: 514 | `DENY`: 324 | `QUERY`: 33 | `OOC`: 63 (Total = 934)
  * *Updated Sheet Snapshot (Subsequent Runs after annotation refinement):* `SUPPORT`: 482 | `DENY`: 317 | `QUERY`: 40 | `OOC`: 95 (Total = 934)

### 4.3 RumourEval 2019 Datasets (`validation_balanced` & `test`)
* **Input Columns:** `split`, `id`, `source_text`, `reply_text`, `stance_label`
* **Platform Heuristic Used in Reports:** Numeric `id` (`str(id).isdigit()`) $\rightarrow$ `Twitter`; alphanumeric `id` $\rightarrow$ `Reddit`.
* **Reply Length Tiers Used in Reports:** `Short (1-5 words)`, `Medium (6-15 words)`, `Long (>15 words)`.

---

## 5. Exact Prompts Registry (Verbatim)

### 5.1 Llama-3.2-11B-Vision-Instruct (Prompt V2 — Fakeddit Multimodal)
```python
def build_prompt_v2(post_title, comment_text):
    return (
        "You are an NLP misinformation researcher evaluating crowd discourse on news media.\n"
        f"Post Headline: {str(post_title).strip()}\n"
        f"User Comment: {str(comment_text).strip()}\n\n"
        "Evaluate the comment's stance with respect to both the headline and the accompanying image.\n"
        "Classify the stance into EXACTLY ONE label:\n"
        "- SUPPORT: Validates, agrees with, or defends the headline/image.\n"
        "- DENY: Refutes, contradicts, disputes, or disproves the headline/image.\n"
        "- QUERY: Expresses doubt, asks questions, or demands verification/evidence.\n"
        "- OOC: Out of context, spam, bot reply, irrelevant chatter, contains only a link/URL, or says 'deleted' or 'removed'.\n\n"
        "Output ONLY the category name:"
    )
```

### 5.2 Qwen3-VL-8B-Instruct (Fakeddit Multimodal)
```python
def build_prompt(post_title, comment_text):
    title = str(post_title).strip()
    comment = str(comment_text).strip()
    return (
        "You are an NLP misinformation researcher evaluating crowd discourse on news media.\n"
        f"Post Headline: {title}\n"
        f"User Comment: {comment}\n\n"
        "Evaluate the comment's stance with respect to both the headline and the accompanying image.\n"
        "Classify the stance into EXACTLY ONE label from below:\n"
        "- SUPPORT: Validates, agrees with, or defends the headline/image.\n"
        "- DENY: Refutes, contradicts, disputes, or disproves the headline/image.\n"
        "- QUERY: Expresses doubt, asks questions, or demands verification/evidence.\n"
        "- OOC: Out of context, spam, bot reply, irrelevant comment or says '[deleted]' or '[removed]'.\n\n"
        "Output ONLY the category name:"
    )
```

### 5.3 Qwen3-VL-8B-Instruct (RumourEval 2019 Validation & Test)
```python
def build_prompt(source_text, reply_text):
    title = str(source_text).strip()
    comment = str(reply_text).strip()
    return (
        "You are an NLP misinformation researcher evaluating crowd discourse on news media.\n"
        f"Post Headline: {title}\n"
        f"User Comment: {comment}\n\n"
        "Evaluate the comment's stance with respect to both the headline and the accompanying image.\n"
        "Classify the stance into EXACTLY ONE label:\n"
        "- SUPPORT: Validates, agrees with, or defends the headline/image.\n"
        "- DENY: Refutes, contradicts, disputes, or disproves the headline/image.\n"
        "- QUERY: Expresses doubt, asks questions, or demands verification/evidence.\n"
        "- OOC: Out of context, spam, bot reply, or irrelevant chatter.\n\n"
        "Output ONLY the category name:"
    )
```

### 5.4 Deterministic Stance Output Parser
```python
def parse_stance(raw_output):
    cleaned = raw_output.strip().upper()
    if cleaned in CLASSES:
        return cleaned
    match = re.search(r"\b(SUPPORT|DENY|QUERY|OOC|COMMENT)\b", cleaned)
    if match:
        tok = match.group(1)
        return "OOC" if tok == "COMMENT" else tok
    if "OUT OF CONTEXT" in cleaned:
        return "OOC"
    return "OOC"
```

---

## 6. Model Loading, Quantization & Persistence Architecture

### 6.1 4-Bit NF4 Quantization Config (T4 GPU Optimized)
Both VLMs use 4-bit NormalFloat (`nf4`) quantization with `float16` compute dtype and double quantization:
```python
bnb_config = BitsAndBytesConfig(
    load_in_4bit=True,
    bnb_4bit_quant_type="nf4",
    bnb_4bit_compute_dtype=torch.float16,
    bnb_4bit_use_double_quant=True
)
```
* **Llama 3.2 Vision Details:**
  * Class: `MllamaForConditionalGeneration` + `AutoProcessor`
  * Requires Hugging Face token (`HF_TOKEN`) for gated Meta Llama repository.
  * Image preprocessing: `rgb_im.thumbnail((1120, 1120))` (matches Mllama max tile resolution).
  * Dependency check: `bitsandbytes>=0.46.1`.
* **Qwen3-VL-8B-Instruct Details:**
  * Class: `Qwen3VLForConditionalGeneration` + `AutoProcessor`
  * Public Apache-2.0 repo (`HF_TOKEN` optional).
  * Processor pixel bounds: `min_pixels=256 * 32 * 32`, `max_pixels=1024 * 32 * 32`, `rgb_im.thumbnail((1024, 1024))`.
  * Dependency check: `transformers>=4.57.0`, `bitsandbytes>=0.46.1`, `qwen-vl-utils`.
* **Decoding Parameters (Both Models):** `max_new_tokens=10`, `do_sample=False` (greedy deterministic decoding).

### 6.2 Mandatory Per-Row Drive Flush & Exact-Row Resumption Pattern
```python
write_mode = "w" if idx == 0 else "a"
write_header = (idx == 0) or (not os.path.exists(final_csv_path))
with open(final_csv_path, write_mode, encoding="utf-8", newline="") as f:
    row_df[EXPORT_COLS].to_csv(f, header=write_header, index=False)
    f.flush()
    os.fsync(f.fileno())
```

---

## 7. Media Trial Alignment Framework & Evaluation Metrics

### 7.1 Post-Level Media Trial Aggregation Formula
For each post (`submission_id`), `OOC` comments are pruned to construct the 3D Crowd Stance Vector $[S\%, D\%, Q\%]$ from counts $(S, D, Q)$:
* If $S + D + Q = 0$, the post is marked `"PRUNED"` and excluded from post-level Media Trial evaluation.
* Otherwise, given ground-truth veracity $V \in \{\text{Fake}, \text{Real}\}$:
  $$\text{MediaTrial}(V, S, D, Q) = \begin{cases} 1, & \text{if } V = \text{Fake} \land S > D \land S > Q \quad (\text{Successful Media Trial}) \\ 0, & \text{otherwise} \end{cases}$$
* **4 Diagnostic Outcomes in the Cross-Referencing Alignment Matrix:**
  1. `REAL + Any Stance` $\rightarrow$ **Standard Public Discourse** (`MediaTrial = 0`)
  2. `FAKE + Dominant SUPPORT` $\rightarrow$ **Successful Media Trial (Public Deception & Confusion)** (`MediaTrial = 1`)
  3. `FAKE + Dominant DENY` $\rightarrow$ **Mitigated Misinformation (Public Debunked Claim)** (`MediaTrial = 0`)
  4. `FAKE + Dominant QUERY` $\rightarrow$ **Suspicious Claim (Public Skepticism)** (`MediaTrial = 0`)

### 7.2 Standard Evaluation Report Sections
Every experiment generates a `.txt` report containing:
1. Summary Header: Posts evaluated, valid comments evaluated, inference runtime (minutes), Overall Accuracy (%), Macro F1-Score, Weighted F1-Score, and Cohen's Kappa ($\kappa$) with Landis & Koch agreement interpretation.
2. `[1]` Per-class Precision, Recall, F1-Score, and Support (`SUPPORT`, `DENY`, `QUERY`, `OOC`).
3. `[2]` $4 \times 4$ Confusion Matrix (`True_{c}` rows $\times$ `Pred_{c}` columns).
4. Veracity-Stratified Performance (`Fake` vs. `Real` on Fakeddit) or Platform-Stratified Performance (`Twitter` vs. `Reddit` on RumourEval 2019).
5. Post-Level Media Trial Aggregation Agreement (Accuracy % and Cohen's Kappa on Fakeddit).
6. Multimodal Image Analysis Audit (Visually Grounded vs. Purely Textual comments via regex visual cue matching, resolution tiers `<0.25 MP`, `0.25-1.0 MP`, `>1.0 MP`, and Subreddit Community breakdown).
7. Serially Sorted Error Analysis (`_errors.csv` and `_errors_report.txt`): All misclassified rows grouped by `error_pair = "True_{X} -> Pred_{Y}"`, sorted descending by `error_group_count`, with `error_serial`, `group_rank`, `within_group_serial`, and raw model output.

---

## 8. System Architecture Diagram (Mermaid.js)

Below is the exact Mermaid.js diagram representing our 4-stage multimodal stance & Media Trial architecture:

```mermaid
flowchart TD
    subgraph S1["1. Multimodal Input Layer"]
        direction TB
        IMG["Post Image<br/>(RGB Visual<br/>Content)"]
        CMT["Raw Comment<br/>Thread<br/>(Social Noise &<br/>Emojis)"]
        CAP["Post Headline /<br/>Caption"]
    end

    subgraph S2["2. Parallel Feature & Multimodal Stance Extraction"]
        direction TB
        subgraph S2A["Unified Multimodal Stance Stream (meta-llama/Llama-3.2-11B-Vision-Instruct)"]
            direction TB
            V_ENC["Vision Adapter /<br/>Image Encoder"]
            V_REP["Image<br/>Representation<br/>(Visual Features)"]
            T_TOK["Text Parsing &<br/>Tokenizer"]
            T_EMB["Text Embeddings<br/>(Headline +<br/>Comment Thread)"]

            subgraph LLM["Language Model Core (Transformer)"]
                direction TB
                SA["Self-Attention"]
                CA["Cross-Attention<br/>(Vision-Language<br/>Fusion)"]
                FFN["Feedforward<br/>Network"]
            end

            OUT_TOK["Output Text Token<br/>(Stance<br/>Predictions)"]
            VEC_3D["3D Crowd Stance<br/>Vector<br/>[Support %, Deny<br/>%, Query %]"]

            V_ENC --> V_REP
            T_TOK --> T_EMB
            T_EMB --> SA
            V_REP --> CA
            SA --> CA
            CA --> FFN
            FFN --> OUT_TOK
            OUT_TOK --> VEC_3D
        end

        subgraph S2B["Authenticity Stream"]
            direction TB
            GT_AUTH["Ground-Truth<br/>News Authenticity<br/>(FAKE / REAL)"]
        end
    end

    subgraph S3["3. Media Trial Alignment Framework"]
        direction TB
        MAT{"Cross-Referencing<br/>Alignment Matrix"}
    end

    subgraph S4["4. Diagnostic Outcomes"]
        direction TB
        OUT1["☐ Standard<br/>Public Discourse"]
        OUT2["⚠️ Successful<br/>Media Trial<br/>(Public Deception<br/>& Confusion)"]
        OUT3["🛡️ Mitigated<br/>Misinformation<br/>(Public Debunked<br/>Claim)"]
        OUT4["❓ Suspicious<br/>Claim<br/>(Public Skepticism)"]
    end

    IMG --> V_ENC
    CMT --> T_TOK
    CAP --> T_TOK
    CAP --> GT_AUTH

    VEC_3D --> MAT
    GT_AUTH --> MAT

    MAT -->|"REAL + Any Stance"| OUT1
    MAT -->|"FAKE + Dominant SUPPORT"| OUT2
    MAT -->|"FAKE + Dominant DENY"| OUT3
    MAT -->|"FAKE + Dominant QUERY"| OUT4

    %% Subgraph Styling
    style S1 fill:#fdf2f8,stroke:#e9d5ff,stroke-width:1.5px,color:#1e293b
    style S2 fill:#f0fdfa,stroke:#99f6e4,stroke-width:1.5px,color:#1e293b
    style S2A fill:#ecfeff,stroke:#06b6d4,stroke-width:1.5px,color:#0f172a
    style LLM fill:#f0fdf4,stroke:#86efac,stroke-width:1.5px,color:#1e293b
    style S2B fill:#fff7ed,stroke:#fdba74,stroke-width:1.5px,color:#1e293b
    style S3 fill:#eef2ff,stroke:#c7d2fe,stroke-width:1.5px,color:#1e293b
    style S4 fill:#fef2f2,stroke:#fecaca,stroke-width:1.5px,color:#1e293b

    %% Node Styling
    classDef whiteBox fill:#ffffff,stroke:#94a3b8,stroke-width:1.2px,color:#1e293b
    classDef darkBorderBox fill:#ffffff,stroke:#334155,stroke-width:1.5px,color:#0f172a
    classDef visionBox fill:#fef3c7,stroke:#f59e0b,stroke-width:1.2px,color:#1e293b
    classDef textBox fill:#dbeafe,stroke:#93c5fd,stroke-width:1.2px,color:#1e293b
    classDef outcomeNeutral fill:#f8fafc,stroke:#94a3b8,stroke-width:1.2px,color:#1e293b
    classDef outcomeAlert fill:#fee2e2,stroke:#b91c1c,stroke-width:2px,color:#991b1b

    class IMG,CMT,CAP whiteBox
    class V_ENC,V_REP,CA visionBox
    class T_TOK,T_EMB,SA,FFN textBox
    class OUT_TOK,VEC_3D,GT_AUTH,MAT darkBorderBox
    class OUT1,OUT3,OUT4 outcomeNeutral
    class OUT2 outcomeAlert
```

---

## 9. Critical Engineering Constraints for Continuing in Claude

When writing or modifying code for this project, adhere strictly to these rules established by the user:
1. **Never modify input datasets** (`human_validation_sheet.csv`, `rumoureval_2019_validation_balanced.csv`, `rumoureval_2019_test.csv`).
2. **Always save and `os.fsync()` after every single row** so Colab runtime disconnects never lose completed predictions.
3. **Always support automatic checkpoint resumption** from existing output CSVs on Google Drive.
4. **Never add duplicate stance label columns** or unwanted image metadata columns (`width`, `height`, `megapixels`, `color_mode`) to the final CSVs—follow the exact column lists documented in Section 3.
5. **Always include GPU cache checks** (`is_llama32_loaded_on_gpu` / `is_qwen3vl_loaded_on_gpu`) to avoid reloading multi-gigabyte models on cell re-runs.