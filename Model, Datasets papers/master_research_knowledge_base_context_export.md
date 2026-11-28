# Master Knowledge Base: Multimodal Fake News, Crowd Stance Quantification, and Online Media Trial Detection

> \*\*Purpose of this Document:\*\* This file serves as a complete, self-contained technical and academic knowledge base for an Final Year Design Project (FYDP) / Undergraduate Thesis. It is designed to be ingested by an LLM (e.g., ChatGPT) to provide $100\\%$ context on the research motivation, data engineering chronology, model benchmarks, multimodal vision-language upgrades, mathematical formulations, production scripts, and Q1/Q2 journal-level research findings.

\---

## 1\. Project Identity, Metadata \& Core Paradigm Shift

* **Presentation Title:** *Quantifying Public Stance from Social Media Comments: An LLM-Based Approach to Detecting Online Media Trials*
* **Full Thesis Title:** *A Hybrid Co-Attention Multimodal Network Integrating Textual Features (BanglaBERT), Visual Features (Vision Transformer - ViT), and Social Wisdom (Crowd Stance Vectors) for Fake News Detection in Low-Resource \& Code-Mixed Environments*
* **Research Team:**

  * Mojammel Hosain Jesan (ID: `0242310005101079`)
  * Rakib Chowdhury (ID: `0242310005101077`)



### 1.1 The Core Research Paradigm Shift

1. **The Limitation of Existing Literature:** Traditional misinformation systems stop at binary content verification (*Fake vs. Real*). They completely ignore whether the public actually believed the fabricated claim.
2. **The Real-World Harm:** Misinformation causes tangible societal harm—mass confusion, online mob hostility, and ruined reputations—only when it is believed by the crowd.
3. **Definition of an "Online Media Trial":** A phenomenon where viral fake news deceives the public into acting like a judge and jury in the comment section, generating massive validation/support for a fabricated claim.
4. **The Novel Research Question:** Shifting the fundamental question from *"Is this news real?"* to *"Did the crowd believe it, and is an active online media trial occurring?"*

\---

## 2\. End-to-End System Architecture

The overall architecture operates across two major phases: **Phase I (Weak Supervision Crowd Stance \& Media Trial Quantification)** and **Phase II (Three-Branch Co-Attention Multimodal Fusion)**.

### 2.1 Macro Pipeline (3-Stage Flow)

1. **Stage 1: News Authenticity Verification (`Fake` / `Real`):** Ground-truth anchoring via distant supervision (Fakeddit benchmark) or multimodal classification.
2. **Stage 2: Public Stance Detection:** Extracting and classifying unstructured user comments relative to the post's headline and image into four strict semantic categories (`SUPPORT`, `DENY`, `QUERY`, `OOC`).
3. **Stage 3: Media Trial Detection (`Successful` / `Failed`):** Marginalizing out noise (`OOC`), projecting the remaining valid reactions onto a 3D probability simplex $V\_{\\text{stance}} = \[\\text{Support}%, \\text{Deny}%, \\text{Query}%]$, and evaluating whether a fake claim achieved dominant crowd support.

### 2.2 Micro Pipeline for Crowd Stance (5-Step Flow)

$$\\text{Raw Social Media Input} \\rightarrow \\text{Strict Text Parsing} \\rightarrow \\text{LLM / VLM Inference} \\rightarrow \\text{4-Way Stance Classification} \\rightarrow \\text{Normalized Aggregate Vector } V\_{\\text{stance}}$$

### 2.3 Three-Branch Hybrid Co-Attention Network (Full Thesis Blueprint)

* **Branch 1 (Textual Modality - BanglaBERT):** Ingests news titles translated into fluent Bengali (`clean\_title\_bangla`) via Meta AI's `facebook/nllb-200-distilled-600M` to model low-resource regional linguistic context.
* **Branch 2 (Visual Modality - ViT \& Llama-3.2-Vision):**

  * For the neural fusion classifier: Local images standardized to $224 \\times 224 \\times 3$ RGB tensors ingested by a Vision Transformer (`ViT`) to extract spatial feature vectors.
  * For multimodal stance labeling: Local images optimized to $512 \\times 512$ RGB JPEGs ingested alongside the headline and comments by `meta-llama/Llama-3.2-11B-Vision-Instruct`.
* **Branch 3 (Social Wisdom Modality - Stance Linear Layer):** Ingests the 3D numerical tensor $V\_{\\text{stance}} = \[\\text{Support}%, \\text{Deny}%, \\text{Query}%]$ derived from the native English comment threads.
* **Co-Attention Fusion \& Alignment Matrix:** Bridges the text vector and visual vector in a shared latent space via cosine similarity to score **Cross-Modal Contradiction**, combining with $V\_{\\text{stance}}$ to output the final veracity and Media Trial Severity diagnosis (using an $80 / 10 / 10$ stratified train/val/test split).

\---

## 3\. Data Engineering Chronology \& Solved Technical Bottlenecks

### 3.1 Dataset Pedigree \& Distant Supervision Defense

* **Dataset:** **Fakeddit** (Nakamura, Levy, \& Wang, LREC 2020).
* **Ground-Truth Labeling (`2\_way\_label`):**

  * `1` = **Fake**
  * `0` = **Real (True)**
  * *(Note: Verified against official Fakeddit documentation and empirical data audits where `2\_way\_label` $1$ corresponds to fake/satire/manipulated subreddits and $0$ corresponds to factual/moderated subreddits).*
* **Academic Defense for Distant Supervision:** Instead of manually labeling news (which introduces human annotator bias), Fakeddit uses **Distant Supervision** based on strict subreddit moderation rules (e.g., `r/TheOnion` or `r/photoshopbattles` = Fake; `r/news` or `r/science` = Real). This isolates our thesis contribution strictly on the novel **LLM Stance \& Media Trial Engine**.

### 3.2 Challenge 1: The 10-Million-Row Parser Buffer Overflow

* **Root Cause:** Joining Fakeddit's `multimodal\_train.tsv` (where the post ID is named `id`) with `comments.tsv` ($10,000,177$ raw Reddit comments where the foreign key is `submission\_id` and text is `body`) caused the Pandas C-engine to crash with a RAM buffer overflow. Unescaped quotation marks (`"`), stray Windows carriage returns (`\\r`), and ASCII art tricked Pandas into thinking a single comment spanned $50,000+$ rows.
* **Engineering Solution:**

  1. Standardized primary/foreign keys (`id` $\\rightarrow$ `submission\_id`) and comment column (`body` $\\rightarrow$ `scraped\_comments`).
  2. Engineered a memory-efficient stream using column pruning (`usecols`) and strict parser rules: `lineterminator='\\n'`, `quoting=csv.QUOTE\_NONE`, and `on\_bad\_lines='skip'`.
  3. Applied an architectural discourse threshold dropping posts with $< 10$ comments, yielding a clean Master Dataset of **$67,886$ multimodal events** ($67,739$ after null/duplicate scrubbing).

### 3.3 Challenge 2: Engagement Asymmetry \& Stratified Sampling

* **Empirical Discovery:** In the $67,739$ clean post pool ($\\ge 10$ comments), the natural class distribution skewed heavily toward Fake news: **$40,686$ Fake posts ($60.06%$) vs. $27,053$ Real posts ($39.94%$)**.
* **Solution:** To prevent majority-class prior bias during training, we executed a locked stratified sample (`random\_state=42`) extracting **$10,000$ unique posts** with a strict **$50.0%$ Real ($5,000$) / $50.0%$ Fake ($5,000$)** balance (\~$500,000$ total comments).

### 3.4 Challenge 3: Dead Image Link Attrition ($5%$ 404 Rate)

* **Root Cause:** Older scraped Reddit image URLs suffered from 404 Not Found errors and deleted servers.
* **Solution (Option B - Dynamic Visual Replacement Protocol):** Instead of zero-padding with blank/black images (which corrupts ViT weights), we built a 15-worker multithreaded sweeper loop. When a download failed, the row was deleted and dynamically replaced from the remaining $57,739$ reserve pool (`22,091` Real / `35,795` Fake reserve):

  * **Batch 1 ($144.02\\text{s}$):** Secured $9,465$ images; swept $535$ dead links ($231$ Real, $304$ Fake).
  * **Batch 2 ($10.03\\text{s}$):** Secured $9,972$ images; swept $28$ dead links ($7$ Real, $21$ Fake).
  * **Batch 3 ($1.68\\text{s}$):** Secured **$10,000 / 10,000$ valid images** ($0$ missing).
  * Saved verified dataset to: `subset\_10k\_multimodal\_verified.csv`.

### 3.5 Challenge 4: Cross-Lingual NMT Alignment (`NLLB-200`)

* **Root Cause:** `Helsinki-NLP/opus-mt-en-bn` did not exist as a public Hugging Face repo, throwing `401 Unauthorized` errors.
* **Solution:** Deployed Meta AI's **`facebook/nllb-200-distilled-600M`** on a Colab Tesla T4 GPU. Translated all $10,000$ titles (`en` $\\rightarrow$ `bn`) in **$12\\text{ minutes } 29\\text{ seconds}$** ($313$ batches at \~$13.3$ titles/sec).
* **Selective Modality Translation Principle:** We translated the news titles into Bengali for `BanglaBERT`, but deliberately kept the comments in **native English** for the LLM stance engine. Translating informal Reddit slang, sarcasm, and idioms into Bengali causes severe semantic degradation. Since the comment branch outputs a language-agnostic mathematical vector $\[S%, D%, Q%]$, keeping comments in English preserves $100%$ of the socio-pragmatic signal.

\---

## 4\. Evolution of the Stance Detection Engine \& Benchmark Results

### 4.1 The 4-Way Semantic Codebook

Every user comment is evaluated relative to the post claim and classified into **exactly one** of four categories:

1. **`SUPPORT`:** Explicitly agrees with, validates, confirms, or defends the headline/image claim.
2. **`DENY`:** Refutes, debunks, contradicts, points out visual manipulation/Photoshop, or calls the claim fake.
3. **`QUERY`:** Expresses skepticism, doubts credibility, or asks clarifying questions/requests sources without outright denial.
4. **`OOC` (Out of Context):** Irrelevant jokes, spam, bot replies, ASCII art, or tagging other users (`@username`).

### 4.2 Phase 1 Benchmark: Encoders vs. Generative LLM ($N = 245$ Human-Annotated Dataset)

To determine the optimal stance engine, we created a human-annotated validation dataset (`validation\_blind\_sheet.csv`, $N = 245$ comments; Ground Truth distribution: `OOC` = $108$, `DENY` = $90$, `SUPPORT` = $41$, `QUERY` = $6$) and evaluated four models on a Tesla T4 GPU:

#### Overall Model Comparison

|Model Architecture|Paradigm|Inference Time ($245$ rows)|Overall Accuracy|Macro Avg F1|Weighted Avg F1|
|-|-|-|-|-|-|
|**`FacebookAI/roberta-large-mnli`**|Zero-Shot NLI|$9.88\\text{ s}$|$18.37%$|$0.18$|$0.16$|
|**`MoritzLaurer/DeBERTa-v3-large-mnli-fever-anli-ling-wanli`**|Zero-Shot NLI|$30.45\\text{ s}$|$24.90%$|$0.26$|$0.27$|
|**`cardiffnlp/twitter-roberta-base-sentiment-latest`**|Sentiment-Mapped|$4.64\\text{ s}$|$29.80%$|$0.26$|$0.27$|
|**`unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit` (Prompt v1)**|Generative LLM (4-bit)|$428.02\\text{ s}$|$58.37%$|$0.44$|$0.57$|
|**`unsloth/Meta-Llama-3.1-8B-Instruct-bnb-4bit` (Optimized Prompt v2)**|**Generative LLM (4-bit)**|**$426.25\\text{ s}$**|**$83.67%$**|**$0.76$**|**$0.84$**|

#### Granular Per-Class Performance Breakdown

* **1. `RoBERTa-Large-MNLI` ($18.37%$ Acc):**

  * `DENY`: Precision = $0.44$, Recall = $0.04$, F1 = $0.08$ (Support: $90$)
  * `OOC`: Precision = $0.47$, Recall = $0.06$, F1 = $0.11$ (Support: $108$)
  * `QUERY`: Precision = $0.04$, Recall = $1.00$, F1 = $0.08$ (Support: $6$)
  * `SUPPORT`: Precision = $0.34$, Recall = $0.68$, F1 = $0.45$ (Support: $41$)
* **2. `DeBERTa-v3-Large` ($24.90%$ Acc):**

  * `DENY`: Precision = $0.67$, Recall = $0.24$, F1 = $0.36$ (Support: $90$)
  * `OOC`: Precision = $0.88$, Recall = $0.06$, F1 = $0.12$ (Support: $108$)
  * `QUERY`: Precision = $0.04$, Recall = $0.83$, F1 = $0.07$ (Support: $6$)
  * `SUPPORT`: Precision = $0.41$, Recall = $0.66$, F1 = $0.50$ (Support: $41$)
* **3. `Twitter-RoBERTa Sentiment` ($29.80%$ Acc - Mapped: Positive $\\rightarrow$ Support, Negative $\\rightarrow$ Deny, Neutral $\\rightarrow$ Query):**

  * `DENY`: Precision = $0.50$, Recall = $0.54$, F1 = $0.52$ (Support: $90$)
  * `OOC`: Precision = $0.00$, Recall = $0.00$, F1 = $0.00$ (Support: $108$)
  * `QUERY`: Precision = $0.04$, Recall = $0.67$, F1 = $0.08$ (Support: $6$)
  * `SUPPORT`: Precision = $0.42$, Recall = $0.49$, F1 = $0.45$ (Support: $41$)
* **4. `Meta-Llama-3.1-8B-Instruct` (4-bit NF4, Optimized System Prompt - $83.67%$ Acc):**

  * `DENY`: Precision = $0.81$, Recall = $0.90$, F1 = $0.85$ (Support: $90$)
  * `OOC`: Precision = $0.88$, Recall = $0.81$, F1 = $0.85$ (Support: $108$)
  * `SUPPORT`: Precision = $0.82$, Recall = $0.80$, F1 = $0.81$ (Support: $41$)
  * `QUERY`: Precision = $0.60$, Recall = $0.50$, F1 = $0.55$ (Support: $6$)

### 4.3 Phase 2 Upgrade: Multimodal VLM Stance Detection (`Llama-3.2-11B-Vision-Instruct`)

To address comments that react directly to visual elements in the post image rather than just the text headline, we upgraded the stance engine from text-only `Llama-3.1-8B` to the multimodal Vision-Language Model **`meta-llama/Llama-3.2-11B-Vision-Instruct`** (loaded in 4-bit NormalFloat `nf4` quantization with `bfloat16`/`float16` compute).

#### The 100-Post Multimodal Evaluation Subset (`100\_sampled\_posts\_25\_comments.csv`)

Extracted from `subset\_10k\_multimodal\_verified.csv` (`random\_state=42`), capping each post at a maximum of $25$ comments (`comments\_list\[:25]`):

* **Total Posts:** $100$ ($50$ Fake, $50$ Real)
* **Total Comments:** **$1,900$ comments**
* **Fake Posts ($50$):** $995$ comments (Mean: $19.9$ comments/post, Min: $10$, Max: $25$)
* **Real Posts ($50$):** $905$ comments (Mean: $18.1$ comments/post, Min: $10$, Max: $25$)
* **Image Acquisition:** Downloaded all $100$ post images into `/content/drive/MyDrive/FYDP Testing/downloaded\_image/{submission\_id}.jpg`, downscaled preserving aspect ratio to a maximum of $512 \\times 512$ pixels (`Image.Resampling.LANCZOS`, JPEG quality $85$) for optimal VLM token efficiency.
* **Fault-Tolerant Checkpointing:** The inference loop processes each comment sequentially with the paired image and headline, immediately writing the updated string array (`llama\_3\_2\_vision\_stance`) and status flag (`IN\_PROGRESS\_X/Y` or `COMPLETED`) to disk (`100\_sampled\_posts\_25\_comments\_labeled.csv`) after *every single comment*. This allows seamless cross-account resumption if Google Colab disconnects.

\---

## 5\. Mathematical Formulations \& Edge-Case Armor

### 5.1 OOC Marginalization \& 3D Simplex Projection

Given a post $P\_i$ with $M\_i$ total comments ($10 \\le M\_i \\le 25$), let $N\_S, N\_D, N\_Q, N\_{\\text{OOC}}$ denote the counts of comments classified as `SUPPORT`, `DENY`, `QUERY`, and `OOC`, respectively.
We strip out `OOC` noise to define the valid epistemic signal denominator:
$$N\_{\\text{valid}} = N\_S + N\_D + N\_Q$$

When $N\_{\\text{valid}} > 0$, the crowd stance distribution vector $V\_{\\text{stance}} \\in \\Delta^2 \\subset \\mathbb{R}^3$ is computed as:
$$V\_{\\text{stance}} = \\left\[ \\frac{N\_S}{N\_{\\text{valid}}}, , \\frac{N\_D}{N\_{\\text{valid}}}, , \\frac{N\_Q}{N\_{\\text{valid}}} \\right] \\quad \\text{or in percentage form:} \\quad \\left\[ S%, , D%, , Q% \\right]$$

### 5.2 Edge Case 1: The "Divide-by-Zero" Trap \& Isotropic Uniform Prior Fallback

* **The Trap:** If a post thread consists of $100%$ jokes, spam, or user tags, then $N\_{\\text{valid}} = 0$, causing $\\frac{N\_k}{0} \\rightarrow \\text{ZeroDivisionError}$ or `NaN` tensors that crash PyTorch training.
* **The Academic Solution:** In accordance with Bayesian statistics, when social discourse yields zero valid stance indicators ($N\_{\\text{valid}} = 0$), the system assigns an **Isotropic Uniform Prior Distribution**:
$$V\_{\\text{stance}} = \[0.3333, , 0.3333, , 0.3333] \\quad (33.33%, , 33.33%, , 33.33%)$$
This mathematically informs the Co-Attention fusion network that crowd consensus is maximally ambiguous (maximum entropy), forcing the classifier to rely strictly on visual (`ViT`) and textual (`BanglaBERT`) features.

### 5.3 Edge Case 2: The Tie-Breaker Trap \& Media Trial Decision Boundary

* **The Trap:** If a Fake post (`2\_way\_label == 1`) receives $50%$ `SUPPORT` and $50%$ `DENY` (e.g., $4$ Support, $4$ Deny), using a naive `s\_pct == max(s\_pct, d\_pct, q\_pct)` rule would falsely flag an active Media Trial despite the crowd being equally split.
* **The Strict Decision Boundary:** Let $y\_i \\in {0, 1}$ be the ground-truth veracity label where $y\_i = 1$ denotes **Fake**. A post $P\_i$ is flagged as a **Successful Online Media Trial** ($\\mathcal{M}(P\_i) = 1$) if and only if the post is factually Fake AND `SUPPORT` holds a **strict majority** over both `DENY` and `QUERY`:
$$\\mathcal{M}(P\_i) = \\mathbb{I}(y\_i = 1) \\cdot \\mathbb{I}\\big(S% > D% \\text{ and } S% > Q%\\big)$$

\---

## 6\. Core AI/ML Research Findings (For Thesis Defense \& Journal Publication)

To elevate the work from a "software project" to an **AI/ML Research Contribution**, all results are framed around the following empirical and architectural discoveries:

### 6.1 Holistic Architectural \& Societal Findings

1. **Paradigm Shift from Content Verification to Crowd Susceptibility:** Proving that fake news detection must be paired with crowd stance quantification. A fake post where $D% > S%$ represents *Failed Misinformation* (the crowd self-corrected via collective intelligence), whereas $S% > \\max(D%, Q%)$ represents an *Active Online Media Trial* requiring urgent moderation.
2. **Cross-Lingual Modality Decoupling:** Solving low-resource dataset scarcity (lack of large-scale Bengali multimodal datasets with deep comment trees) by translating formal headlines into Bengali (`NLLB-200` $\\rightarrow$ `BanglaBERT`) while compressing native English comments into a language-agnostic probability simplex $V\_{\\text{stance}} \\in \\mathbb{R}^3$. This avoids translation-induced semantic drift on informal slang.
3. **Taxonomy of Cross-Modal Visual Deception (4 Scenarios of a Media Trial):**

   * *Scenario 1: Contextual Misappropriation (Out-of-Context Image):* Unedited real photo from an old event paired with a fabricated modern headline. High Co-Attention contradiction + dominant `SUPPORT`.
   * *Scenario 2: Direct Visual Forgery (Manipulated Image):* Photoshopped/AI-generated image matching a fake headline. ViT detects spatial blending artifacts + high Co-Attention match + dominant `SUPPORT`.
   * *Scenario 3: Sensational Clickbait (Generic Stock/Portrait Image):* Inflammatory character-assassinating headline paired with a benign portrait. Neutral Co-Attention + text-driven `SUPPORT`.
   * *Scenario 4: Embedded Typographical Manipulation (Meme/Screenshot):* The fake claim is embedded as pixel text inside the image. ViT detects typography/UI clusters + VLM (`Llama-3.2-Vision`) reads embedded text to align comment stances.
4. **Engagement Asymmetry in Viral Misinformation:** Empirical proof from filtering $10\\text{M}+$ comments that Fake posts naturally attract sustained comment threads ($\\ge 10$ comments) at a $1.5\\times$ higher rate than Real posts ($60.06%$ Fake vs. $39.94%$ Real in the $67,739$ active discourse pool).
5. **The $44%$ Social Noise Floor:** Demonstrating that \~$44.08%$ ($108/245$) of real-world social media comments on viral posts are non-epistemic noise (`OOC`). Without a 4-way semantic sink (`OOC` filtration) and isotropic prior fallback, 3-way stance models suffer severe probability distortion.

### 6.2 Empirical Model \& Linguistic Findings

6. **Zero-Shot NLI Entailment Collapse:** Bidirectional NLI encoders (`RoBERTa-Large-MNLI` at $18.37%$, `DeBERTa-v3-Large` at $24.90%$) fail on social media comments because they rely on literal token overlap. When confronted with sarcasm or idioms, they suffer **Hypothesis Collapse into the `QUERY` class** (Recall of $1.00$ and $0.83$, but Precision of $0.04$) while missing $94%$ of `OOC` spam (Recall of $0.06$).
7. **Sentiment-Stance Orthogonality:** `Twitter-RoBERTa` achieved only $29.80%$ accuracy and $0.00$ F1 on `OOC`, proving that emotional polarity (anger/joy) is mathematically orthogonal to epistemic stance (belief/disbelief). Angry comments often *support* fake outrage.
8. **Syntactic Interrogation vs. Pragmatic Denial (`QUERY` Asymmetry):** Even in `Llama-3.1-8B` ($83.67%$ accuracy, $0.84$ Weighted F1), `QUERY` had the lowest F1 ($0.55$) compared to `DENY` ($0.85$) and `OOC` ($0.85$). Error analysis reveals that users weaponize *sarcastic rhetorical questions* to debunk claims—syntactically a `QUERY`, but pragmatically a `DENY`.
9. **Prompt Sensitivity \& Quantization Resilience:** Demonstrated that 4-bit NF4 quantization preserves zero-shot pragmatic reasoning on a single T4 GPU, and that framing the system prompt as a *strict deterministic classification algorithm* rather than a conversational assistant boosts Llama 3.1 accuracy from **$58.37%$ to $83.67%$** ($+25.3%$ gain on the exact same model weights).

### 6.3 Summary of Research Findings in Bengali (সহজ বাংলায় মূল পয়েন্টসমূহ)

* **১. ফোকাস পরিবর্তন (Content vs. Impact):** শুধু "খবরটি সত্য না মিথ্যা" তা বের না করে, "পাবলিক কি ভুয়া খবরটি বিশ্বাস করে মিডিয়া ট্রায়াল শুরু করেছে?"—তা গাণিতিকভাবে পরিমাপ করা।
* **২. ক্রস-লিঙ্গুয়াল সমাধান:** বাংলা ডেটাসেটের অভাব দূর করতে হেডলাইনকে `NLLB-200` দিয়ে বাংলায় অনুবাদ করে `BanglaBERT`-এ দেওয়া এবং ইংরেজি কমেন্টগুলোর স্ল্যাং/ব্যঙ্গ অক্ষুণ্ণ রাখতে সেগুলোকে অনুবাদ না করে সরাসরি 3D গাণিতিক ভেক্টরে ($\[S%, D%, Q%]$) রূপান্তর করা।
* **৩. ভিজ্যুয়াল ধোঁকার ৪টি ধরন:** ছবি ও টেক্সটের Co-Attention দূরত্বের মাধ্যমে মানুষ কীভাবে ধোঁকা খায় (পুরানো আসল ছবি, ফটোশপ/AI ছবি, স্টক ছবি, বা মিম টেক্সট) এবং মিডিয়া ট্রায়ালের তীব্রতা (Severity) নির্ণয় করা।
* **৪. NLI বনাম LLM এবং Sentiment পার্থক্য:** সাধারণ NLI মডেল (RoBERTa/DeBERTa) রেডিটের ব্যঙ্গ বুঝতে না পেরে সব কমেন্টকে `QUERY` বানিয়ে ফেলে ($18%–24%$ একুরেসি) এবং Sentiment মডেল আবেগ ও বিশ্বাসের পার্থক্য বোঝে না ($29.8%$)। কিন্তু 4-bit Quantized Llama 3.1/3.2 লজিক দিয়ে চিন্তা করে **$83.67%$** একুরেসি দেয়।
* **৫. নয়েজ ফিল্টারিং ও ব্রেক-প্রুফ ম্যাথ:** সোশ্যাল মিডিয়ার \~$44%$ অপ্রাসঙ্গিক কমেন্ট (`OOC`) ছেঁকে বাদ দেওয়া এবং কোনো পোস্টে $100%$ কমেন্ট স্প্যাম হলে `ZeroDivisionError` ঠেকাতে `\[0.33, 0.33, 0.33]` (Isotropic Uniform Prior) ব্যবহার করা।

\---

## 7\. Complete Production Codebase (Google Colab Scripts)

Below are the finalized, debugged Python scripts used across the Google Colab pipeline.

### 7.1 Script 1: 100-Post Stratified Sampler (`Max 25 Comments/Post`)

```python
import pandas as pd
import ast
from google.colab import drive

drive.mount('/content/drive')

input\_path = '/content/drive/MyDrive/FYDP Testing/subset\_10k\_multimodal\_verified.csv'
output\_path = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_25\_comments.csv'

df = pd.read\_csv(input\_path, lineterminator='\\n', on\_bad\_lines='skip')

# Sample 50 Fake (1) and 50 Real (0) posts
df\_fake = df\[df\['2\_way\_label'] == 1].sample(n=50, random\_state=42)
df\_real = df\[df\['2\_way\_label'] == 0].sample(n=50, random\_state=42)

df\_sampled = pd.concat(\[df\_fake, df\_real]).sample(frac=1, random\_state=42).reset\_index(drop=True)

def limit\_to\_25\_comments(comments\_string):
    try:
        comments\_list = ast.literal\_eval(comments\_string)
        if isinstance(comments\_list, list):
            return str(comments\_list\[:25])
    except (ValueError, SyntaxError):
        pass
    return "\[]"

df\_sampled\['scraped\_comments'] = df\_sampled\['scraped\_comments'].apply(limit\_to\_25\_comments)
df\_sampled.to\_csv(output\_path, index=False)
print(f"Exported 100 posts (50 fake, 50 real) with max 25 comments each to:\\n{output\_path}")
```

### 7.2 Script 2: Safe Environment Setup \& Image Downloader ($512 \\times 512$ AI Resolution)

> \*\*Critical Colab Note:\*\* Never run `!pip install -U torch torchvision` in Colab, as it causes an `ImportError: cannot import name '\_chunk\_or\_narrow\_cat' from 'torch.\_utils'` due to C-extension mismatches with Colab's pre-loaded kernel. Use the exact safe install below.

```python
# Cell 1: Safe Dependency Installation (Preserves Colab Native PyTorch)
!pip install -q transformers accelerate bitsandbytes
!pip install -q requests==2.32.4

import os
import re
import ast
import time
import requests
import torch
import pandas as pd
from PIL import Image
from tqdm import tqdm
from io import BytesIO
from google.colab import drive, userdata
from transformers import MllamaForConditionalGeneration, AutoProcessor, BitsAndBytesConfig

drive.mount('/content/drive')
print(f"PyTorch Version: {torch.\_\_version\_\_} | CUDA Available: {torch.cuda.is\_available()}")

# Cell 2: Download \& Optimize Images to 512x512 RGB JPEG
input\_csv\_path = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_25\_comments.csv'
image\_save\_dir = '/content/drive/MyDrive/FYDP Testing/downloaded\_image'
os.makedirs(image\_save\_dir, exist\_ok=True)

df = pd.read\_csv(input\_csv\_path, lineterminator='\\n', on\_bad\_lines='skip')
headers = {'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'}

download\_success, download\_failed = 0, 0

for \_, row in tqdm(df.iterrows(), total=len(df), desc="Downloading Images"):
    sub\_id = str(row\['submission\_id']).strip()
    url = str(row\['image\_url']).strip()
    output\_filename = os.path.join(image\_save\_dir, f"{sub\_id}.jpg")
    
    if os.path.exists(output\_filename):
        download\_success += 1
        continue
        
    try:
        resp = requests.get(url, headers=headers, timeout=10)
        if resp.status\_code == 200:
            img = Image.open(BytesIO(resp.content)).convert("RGB")
            img.thumbnail((512, 512), Image.Resampling.LANCZOS)
            img.save(output\_filename, format="JPEG", quality=85)
            download\_success += 1
        else:
            download\_failed += 1
    except Exception:
        download\_failed += 1

print(f"\\nDownload Completed: {download\_success} successful, {download\_failed} failed.")
```

### 7.3 Script 3: Load `meta-llama/Llama-3.2-11B-Vision-Instruct` (4-Bit NF4) \& Run Checkpointed Inference

```python
# Cell 3: Authenticate \& Load Llama-3.2-11B-Vision-Instruct in 4-bit
from huggingface\_hub import login

# Replace with active Hugging Face token (Account must accept Meta Llama 3.2 license)
login(token="YOUR\_HF\_TOKEN\_HERE")

model\_id = "meta-llama/Llama-3.2-11B-Vision-Instruct"

bnb\_config = BitsAndBytesConfig(
    load\_in\_4bit=True,
    bnb\_4bit\_quant\_type="nf4",
    bnb\_4bit\_compute\_dtype=torch.bfloat16 if torch.cuda.is\_bf16\_supported() else torch.float16,
    bnb\_4bit\_use\_double\_quant=True
)

processor = AutoProcessor.from\_pretrained(model\_id)
model = MllamaForConditionalGeneration.from\_pretrained(
    model\_id,
    quantization\_config=bnb\_config,
    device\_map="auto",
    torch\_dtype=torch.bfloat16 if torch.cuda.is\_bf16\_supported() else torch.float16
)
print("Llama-3.2-11B-Vision successfully loaded onto GPU.")

# Cell 4: Multimodal Stance Inference with Per-Comment Fallback Persistence
input\_csv = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_25\_comments.csv'
output\_csv = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_25\_comments\_labeled.csv'
image\_folder = '/content/drive/MyDrive/FYDP Testing/downloaded\_image'

if os.path.exists(output\_csv):
    df = pd.read\_csv(output\_csv, lineterminator='\\n', on\_bad\_lines='skip')
    print(f"Resuming existing progress from: {output\_csv}")
else:
    df = pd.read\_csv(input\_csv, lineterminator='\\n', on\_bad\_lines='skip')
    df\['llama\_3\_2\_vision\_stance'] = "\[]"
    df\['stance\_status'] = "PENDING"
    df.to\_csv(output\_csv, index=False)

if 'llama\_3\_2\_vision\_stance' not in df.columns:
    df\['llama\_3\_2\_vision\_stance'] = "\[]"
if 'stance\_status' not in df.columns:
    df\['stance\_status'] = "PENDING"

fallback\_image = Image.new("RGB", (512, 512), color=(220, 220, 220))

def extract\_stance\_label(response\_text):
    text\_upper = response\_text.strip().upper()
    match = re.search(r'\\b(SUPPORT|DENY|QUERY|OOC)\\b', text\_upper)
    return match.group(1) if match else "OOC"

def predict\_stance(image, title, comment):
    prompt\_text = (
        "You are an NLP misinformation researcher evaluating crowd discourse on news media.\\n"
        f"Post Headline: {title}\\n"
        f"User Comment: {comment}\\n\\n"
        "Evaluate the comment's stance with respect to both the headline and the accompanying image.\\n"
        "Classify the stance into EXACTLY ONE label:\\n"
        "- SUPPORT: Validates, agrees with, or defends the headline/image.\\n"
        "- DENY: Refutes, contradicts, disputes, or disproves the headline/image.\\n"
        "- QUERY: Expresses doubt, asks questions, or demands verification/evidence.\\n"
        "- OOC: Out of context, spam, bot reply, or irrelevant chatter.\\n\\n"
        "Output ONLY the category name:"
    )
    messages = \[{"role": "user", "content": \[{"type": "image"}, {"type": "text", "text": prompt\_text}]}]
    input\_text = processor.apply\_chat\_template(messages, add\_generation\_prompt=True)
    inputs = processor(image, input\_text, return\_tensors="pt").to(model.device)

    with torch.inference\_mode():
        output = model.generate(\*\*inputs, max\_new\_tokens=6, do\_sample=False, temperature=None, top\_p=None)

    generated\_tokens = output\[0]\[inputs\["input\_ids"].shape\[1]:]
    raw\_output = processor.decode(generated\_tokens, skip\_special\_tokens=True)
    return extract\_stance\_label(raw\_output)

session\_comments\_processed = 0
session\_start\_time = time.time()

for idx, row in tqdm(df.iterrows(), total=len(df), desc="Processing Posts"):
    if str(row.get('stance\_status', '')).strip().upper() == "COMPLETED":
        continue

    sub\_id = str(row\['submission\_id']).strip()
    title = str(row\['clean\_title']).strip()
    img\_path = os.path.join(image\_folder, f"{sub\_id}.jpg")

    image = Image.open(img\_path).convert("RGB") if os.path.exists(img\_path) else fallback\_image

    try:
        comments\_list = ast.literal\_eval(str(row\['scraped\_comments']))
    except Exception:
        comments\_list = \[]

    try:
        current\_labels = ast.literal\_eval(str(df.at\[idx, 'llama\_3\_2\_vision\_stance']))
    except Exception:
        current\_labels = \[]

    for c\_idx in range(len(current\_labels), len(comments\_list)):
        comment = str(comments\_list\[c\_idx]).strip()
        label = predict\_stance(image, title, comment)
        current\_labels.append(label)
        session\_comments\_processed += 1

        df.at\[idx, 'llama\_3\_2\_vision\_stance'] = str(current\_labels)
        df.at\[idx, 'stance\_status'] = "COMPLETED" if len(current\_labels) == len(comments\_list) else f"IN\_PROGRESS\_{len(current\_labels)}/{len(comments\_list)}"
        df.to\_csv(output\_csv, index=False)
```

### 7.4 Script 4: 3D Stance Matrix ($V\_{\\text{stance}}$) \& Media Trial Detection Engine

```python
import pandas as pd
import ast
import time

input\_csv = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_25\_comments\_labeled.csv'
output\_csv = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_final\_results.csv'

FAKE\_LABEL\_VALUE = 1  # Official Fakeddit 2\_way\_label: 1 = Fake, 0 = Real

df = pd.read\_csv(input\_csv, lineterminator='\\n', on\_bad\_lines='skip')

def calculate\_stance\_metrics(row):
    try:
        labels = ast.literal\_eval(str(row\['llama\_3\_2\_vision\_stance']))
        if not isinstance(labels, list):
            labels = \[]
    except Exception:
        labels = \[]

    s\_count = labels.count("SUPPORT")
    d\_count = labels.count("DENY")
    q\_count = labels.count("QUERY")
    total\_valid = s\_count + d\_count + q\_count

    # Isotropic Uniform Prior Fallback for 100% OOC threads
    if total\_valid == 0:
        v\_stance = \[0.3333, 0.3333, 0.3333]
        s\_pct, d\_pct, q\_pct = 33.33, 33.33, 33.33
    else:
        v\_stance = \[round(s\_count / total\_valid, 4), round(d\_count / total\_valid, 4), round(q\_count / total\_valid, 4)]
        s\_pct = round((s\_count / total\_valid) \* 100, 2)
        d\_pct = round((d\_count / total\_valid) \* 100, 2)
        q\_pct = round((q\_count / total\_valid) \* 100, 2)

    # Strict Media Trial Detection
    is\_media\_trial = 0
    if row\['2\_way\_label'] == FAKE\_LABEL\_VALUE:
        if s\_pct > d\_pct and s\_pct > q\_pct:
            is\_media\_trial = 1

    return pd.Series({
        'v\_stance\_matrix': str(v\_stance),
        'support\_pct': s\_pct,
        'deny\_pct': d\_pct,
        'query\_pct': q\_pct,
        'valid\_signal\_count': total\_valid,
        'media\_trial': is\_media\_trial
    })

metrics\_df = df.apply(calculate\_stance\_metrics, axis=1)
df\_final = pd.concat(\[df, metrics\_df], axis=1)
df\_final.to\_csv(output\_csv, index=False)
```

### 7.5 Script 5: Row-Wise Exploded Human Validation Sheet Generator

```python
import pandas as pd
import ast

input\_csv = '/content/drive/MyDrive/FYDP Testing/100\_sampled\_posts\_final\_results.csv'
output\_csv = '/content/drive/MyDrive/FYDP Testing/human\_validation\_sheet.csv'
FAKE\_LABEL\_VALUE = 1

df = pd.read\_csv(input\_csv, lineterminator='\\n', on\_bad\_lines='skip')

df\_fake = df\[df\['2\_way\_label'] == FAKE\_LABEL\_VALUE].sample(n=25, random\_state=42)
df\_real = df\[df\['2\_way\_label'] != FAKE\_LABEL\_VALUE].sample(n=25, random\_state=42)
df\_validation\_sample = pd.concat(\[df\_fake, df\_real]).sample(frac=1, random\_state=42).reset\_index(drop=True)

expanded\_rows = \[]
for idx, row in df\_validation\_sample.iterrows():
    comments\_list = ast.literal\_eval(str(row\['scraped\_comments']))
    labels\_list = ast.literal\_eval(str(row\['llama\_3\_2\_vision\_stance']))

    for comment, llm\_label in zip(comments\_list, labels\_list):
        expanded\_rows.append({
            'submission\_id': row\['submission\_id'],
            '2\_way\_label': 'Fake' if row\['2\_way\_label'] == FAKE\_LABEL\_VALUE else 'Real',
            'clean\_title': row\['clean\_title'],
            'image\_url': row\['image\_url'],
            'comment\_text': str(comment).strip(),
            'llm\_prediction': llm\_label,
            'human\_label': ''
        })

df\_expanded = pd.DataFrame(expanded\_rows)
df\_expanded.to\_csv(output\_csv, index=False)
```

\---

## 8\. Presentation Master Knowledge Bank \& Defensive Q\&A

### 8.1 Slide 5: Proposed Methodology — Overall Pipeline

* **Key Narrative:** Traditional systems stop at checking whether news is fake or real. Because misinformation only causes real-world harm when believed by the public, our pipeline flows from verifying news authenticity (`Fake`/`Real`), into `Public Stance Detection`, and finally into `Detecting Media Trial (Successful/Not)`.
* **Defense Q\&A:** *Why add stance detection if we already know the news is fake?* Because fact-checking alone does not measure societal impact. If an article is fake but $90%$ of the comment section debunks it (`DENY`), there is no media trial. We quantify whether the crowd was actively fooled.

### 8.2 Slide 6: Proposed Methodology — Input to a Crowd Stance

* **Key Narrative:** Demonstrates the 5-stage micro-engineering flow (`Raw Input` $\\rightarrow$ `Text Parsing` $\\rightarrow$ `LLM Inference` $\\rightarrow$ `Stance Classify` $\\rightarrow$ `Aggregate Vector`).
* **Data Engineering Flex:** We do not feed raw, unescaped Reddit chaos directly into the LLM. When loading $10,000,177$ raw comments, the Pandas C-engine crashed due to unescaped quotes, carriage returns (`\\r`), and ASCII art. We engineered a memory-efficient stream using column pruning (`usecols`), `lineterminator='\\n'`, `QUOTE\_NONE`, and `on\_bad\_lines='skip'` to filter corrupt data before LLM inference, keeping RAM flat and saving GPU compute tokens.

### 8.3 Slide 7: LLM-Based Stance Detection

* **Key Narrative:** Pairs each individual user comment with the post headline (and image in Phase II). Uses 4-bit quantized `Meta-Llama-3.1-8B-Instruct` ($83.67%$ accuracy, $0.84$ Weighted F1) and `Llama-3.2-11B-Vision` to classify into `SUPPORT`, `DENY`, `QUERY`, or `OOC`, stripping `OOC` spam to output $V\_{\\text{stance}} = \[\\text{Support}%, \\text{Deny}%, \\text{Query}%]$.

