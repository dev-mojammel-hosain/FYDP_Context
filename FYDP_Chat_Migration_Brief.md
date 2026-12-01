# FYDP Chat Migration Brief: Online Media Trial Detection

**Consolidated from:** Part 1 (Sections 1–3) and Part 2 (Sections 4–5) of the handoff you pasted.
**Handoff snapshot:** 29 Nov 2026. **Written report due 1 Dec 2026. Pre-defense 6 Dec 2026.**
**Team:** Mojammel Hosain Jesan and Rakib Chowdhury, Dept. of CSE, Daffodil International University.

> Items marked **[R]** in the original handoff rely on earlier summaries whose raw output was lost. Re-verify them against the GitHub repo (`dev-mojammel-hosain/FYDP_Context`) before they go into the report.
> Voice-dictation decoder: "OC" = OOC, "Reamer Evil" = RumourEval, "future one" = Fakeddit, "media trail" = media trial, "collapse cell" = Colab cell, "micro F1" = macro F1.

---

## 1. Core research idea

Whether a post is fake and whether the crowd accepts it are two separate questions.

1. Take Reddit posts from **Fakeddit** with an inherited Fake/Real label (distant supervision by subreddit, not fact-checked).
2. A **zero-shot VLM** (`meta-llama/Llama-3.2-11B-Vision-Instruct`, 4-bit NF4, no training) reads image + headline + each comment and labels it **SUPPORT / DENY / QUERY / OOC**.
3. Drop OOC and compute the post's stance shares.
4. A **Fake** post whose SUPPORT count **strictly exceeds both DENY and QUERY** is flagged a potential **Successful Media Trial**.

### Operational rules
```text
N_valid = N_S + N_D + N_Q
V_stance = [N_S/N_valid, N_D/N_valid, N_Q/N_valid]   (N_valid = 0 -> prune post and log it)
MediaTrial = 1[Fake] * 1[N_S > max(N_D, N_Q)]        (strict plurality; ties = 0; no S > 50% rule)
```
The old uniform fallback [1/3, 1/3, 1/3] is deprecated.

| Veracity | Dominant stance | Outcome |
|---|---|---|
| Real | any | Standard Public Discourse |
| Fake | SUPPORT | Successful Media Trial (suggested wording: "Support-dominant false claim") |
| Fake | DENY | Mitigated Misinformation |
| Fake | QUERY | Suspicious Claim |

### Interpretation limits
Expressed stance is not private belief. Comment counts are not people. Fake labels are inherited, not fact-checked. No real-world harm is measured. The rule measures support **share**, not **volume**.

### Constraints and preferences
- Zero-shot / inference-only. No fine-tuning, LoRA, or regression models.
- Free Colab T4 (16 GB), Google Drive, bitsandbytes 4-bit. Working folder: `/content/drive/MyDrive/FYDP Testing/`.
- Headline metric: **macro F1**, with per-class F1 and Cohen's kappa. Accuracy is secondary.
- Seed 42, fixed splits, signature-checked resume, raw outputs saved.
- Style: English or Bangla with English technical terms. Short answers when asked. Analogies when confused. For code, give the **whole updated cell** and keep file names.

### Title
- Registered: *Multimodal Deep Learning for Media Trial Detection: Aligning News Authenticity with Public Stance*.
- Problem: "deep learning" implies training, but nothing was trained.
- Recommended (needs supervisor approval): ***Detecting Online Media Trials: Aligning News Authenticity with Crowd Stance Using Large Vision-Language Models***.
- Use "potential Media Trial" in the abstract.

---

## 2. Project history

### Original plan (retired)
BanglaBERT + ViT + stance vector + co-attention classifier, 80/10/10 training, Bengali translation (NLLB). Dropped in a pivot (by ~16 Nov 2026) to a unified zero-shot VLM. Reason: text-only models cannot see visual referents such as memes and "bad photoshop".

### Data engineering
- Fakeddit (LREC 2020): ~564k posts, 4,420,374 matched comments. Posts with ≥10 comments: 67,886, then 67,739 after cleaning (Fake-side 27,053 / other 40,686, as filtered).
- Sample: 5,000 per class, seed 42, giving **10,000** posts. Images downloaded at 224×224, with same-class replacement for dead links.
- Parser fix: `usecols`, `lineterminator`, `QUOTE_NONE`, `on_bad_lines='skip'`. The number of skipped lines was never recorded.

### Phase I model selection (245-comment set, labels S41 / D90 / Q6 / OOC108)
| Model | Acc % | Macro F1 |
|---|---:|---:|
| RoBERTa-large-MNLI | 18.37 | .18 |
| DeBERTa-v3-large | 24.90 | .26 |
| Twitter-RoBERTa | 29.80 | .26 |
| Llama 3.1 8B prompt V1 | 58.37 | .44 |
| **Llama 3.1 8B prompt V2** | **83.67** | **.76** |

Caveat: the encoders saw the comment only, while Llama saw headline + comment, so the comparison is not like-for-like. NLI models collapsed to QUERY, which is why a generative LLM was chosen.

### Working sample
100 posts (50 Fake / 50 Real), first ≤25 comments each, giving 1,900 comments. **Human-labelled subset: 50 posts / 934 comments.** Human labels were made blind, before any model run (user statement).

---

## 3. Results

### 3.1 Fakeddit, 934 comments (production prompt, with image)
Old labels (89.83%, macro F1 .6165) are **superseded**. Use the corrected-label results:

| Run | Acc | Macro F1 | Weighted F1 | κ | OOC predicted |
|---|---|---|---|---|---|
| **Current (use this)** | **84.58% (790/934)** | **.5588** | .7948 | **.7266** | **0 of 95** |
| + rule-based artifact filter | **90.58%** | **.7675** | n/a | **.8387** | OOC F1 .752 |

Per-class F1: SUPPORT .920, DENY .889, QUERY .426, OOC 0.
Confusion matrix (rows = human, cols = S, D, Q, OOC): S 473, 9, 0, 0 · D 11, 304, 2, 0 · Q 19, 8, 13, 0 · OOC 43, 46, 6, 0.

| Slice | Posts | Comments | Acc % | Macro F1 | κ |
|---|---:|---:|---:|---:|---:|
| Fake | 25 | 484 | 87.81 | .5572 | .7808 |
| Real | 25 | 450 | 81.11 | .5520 | .6588 |

**Media Trial (post level):** 49/50 overall (98%, κ .9467). **Fake-only: 24/25 (96%, κ ≈ .92).** Humans found 12 Media Trials, the model caught all 12 with 1 false alarm. Lead with the fake-only figure, because Real posts match by construction.

The visual-keyword split (65 flagged vs 869 others) is **descriptive only**, since the regex has false hits and the model saw the image for every comment.

### 3.2 Controlled image ablation (shared neutral prompt, same parser and decoding)
| Metric | Without image | With image | Gain |
|---|---|---|---|
| Accuracy | 30.41% (284/934) | **49.46% (462/934)** | +19.06 pts |
| Macro F1 | .2834 | .3340 | +.0506 |
| κ | .1502 | .2569 | +.1067 |
| SUPPORT F1 | .4363 | .6119 | +.1757 |
| DENY F1 | .2607 | .5740 | +.3133 |

- Paired: image helped 263, hurt 85, **net +178**. McNemar χ² = 90.03, p < 1e-6.
- Fake-only Media Trial: with image 19/25 (caught 6/12, 0 false alarms) vs without image 14/25 (caught 1/12).
- With the image attached, the model **never predicts OOC**. Without it, OOC was predicted 306 times.
- Suggested wording: *"Under an identical text prompt, adding the post image improved stance classification (net +178 comments, p < 0.001), mainly for SUPPORT and DENY."*

### 3.3 Prompt sensitivity
The old production prompt scored **84.58%**. The neutral prompt scored **49.46%** on the same data, with the image. The prompts differ in two places: the task sentence mentions "headline and the accompanying image", and the definitions say "the headline/image" instead of "the post's claim".
Hypothesis (**untested**): "the post's claim" pushes the model to judge truth, so it answers QUERY when unsure.
Decision: keep 84.58% as the main result and report 49.46% as the controlled ablation plus a prompt-sensitivity finding.

### 3.4 OOC failure and the rule filter
Most human-OOC comments are platform artifacts: ~32 `[deleted]`/`[removed]`, ~16 bare links, and several `r/…` or `u/…` mentions [R].
```python
import re
pat = re.compile(r'^(\[(deleted|removed)\]|https?://\S+|/?(r|u)/\w+)$', re.I)
rule = d.comment_text.astype(str).str.strip().apply(lambda x: bool(pat.match(x)))
d['new'] = d.llm_prediction.where(~rule, 'OOC')
```
The rule fired on 62 comments, 59 of them true OOC. Three false hits (rows 138, 927, 336) are probably labelling errors. **The filter was designed after viewing these 50 posts, so validate it on the other 50.** The remaining 36 OOC misses are mostly captioned imgur replies, and labelling is inconsistent there, so one consistent rule is needed.

### 3.5 RumourEval 2019 external benchmark
Source: HF `strombergnlp/rumoureval_2019`. COMMENT is not the same as OOC. Validation was balanced to 292 rows (73 per class). The test set (1,675, 83.88% COMMENT) is untouched and imbalanced. The always-COMMENT baseline scores macro F1 .2281.

| Model (validation, n = 292) | Acc % | Macro F1 | κ |
|---|---:|---:|---:|
| Llama 3.1 8B | 54.79 | .5540 | .3973 |
| Llama 3.2 Vision RE-V1 (text-only) | 54.11 | .5452 | .3881 |
| DeBERTa-v3-large | 50.00 | .4327 | .3333 |
| RoBERTa-large-MNLI | 31.16 | .2090 | .0822 |
| Twitter-RoBERTa | 24.66 | .0989 | −.0046 |

| Llama 3.2 prompt | Val macro F1 | Test macro F1 | Note |
|---|---:|---:|---|
| RE-V1 (definitions) | .5452 | **.4662** | Test SUPPORT precision ~15% |
| RE-V2 (nine rules) | .5210 | .2255 | Rejected: below the constant baseline |
| RE-V3 (synthetic few-shot) | .4257 | not run | Rejected: QUERY bias |
| RE-V4 (V1 + one instruction) | **.5517** | .4563 | V1 vs V4 McNemar p = .5571 |

No final production RumourEval prompt has been chosen. The test set has been inspected, so it is no longer pristine. Of the 134 RE-V1 errors, 64% were true S/D/Q predicted COMMENT.
**Qwen3-VL-8B [R]:** RumourEval validation macro F1 .580 (best seen), test .317, Fakeddit ~29%. Not analysed yet, so it could be a finding or a setup bug.

---

## 4. Key prompts (exact text)

**FD-NEUTRAL (controlled ablation, identical for both arms; the image is only attached, never mentioned):**
```text
You are an NLP misinformation researcher evaluating crowd discourse on news media.
Post Headline: {title}
User Comment: {comment}

Classify the comment's stance toward the post's claim into EXACTLY ONE label:
- SUPPORT: Validates, agrees with, or defends the post's claim.
- DENY: Refutes, contradicts, disputes, or disproves the post's claim.
- QUERY: Expresses doubt, asks questions, or demands verification/evidence.
- OOC: Out of context, spam, bot reply, or irrelevant chatter.

Output ONLY the category name:
```
**FD-P1 (old production prompt, 84.58%):** not recoverable verbatim. Re-extract it from `Stance.ipynb` cell 19 [R].

**RE-V1 (RumourEval baseline):**
```text
You are an expert social media stance classifier for rumor verification.
Classify the stance of the Reply toward the Source Post into exactly ONE of these four labels:
- SUPPORT: The reply agrees with, confirms, validates, or reinforces the claim in the source post.
- DENY: The reply disagrees with, refutes, debunks, or states that the source post is false.
- QUERY: The reply asks for evidence, questions the truth, or expresses uncertainty/doubt about the claim.
- COMMENT: The reply is general discussion, humor, emotional reaction, insult, or tangential remark that neither confirms, refutes, nor questions the truth of the source claim.

Source Post: {source_text}
Reply: {reply_text}

Respond with ONLY one word from this exact list: SUPPORT, DENY, QUERY, COMMENT.
```
**RE-V4:** RE-V1 plus this paragraph inserted before `Source Post:`:
```text
A reply that corrects the claim is DENY. A reply that asks how the author knows the claim is true is QUERY, even without a question mark.
```
RE-V2 (nine rules) and the Fakeddit FD-P2 (OOC rules for links, spam, bots and deleted placeholders) are in the original Part 2 file. RE-V3 is not recoverable.

**Inference settings:** NF4 4-bit, double quantization, FP16 compute, greedy decoding, `max_new_tokens=10`. Checkpoint every row (Fakeddit) or every 50 rows (RumourEval).

**Final ablation Colab cell:** `llama32_fakeddit_image_ablation_cell.py` (full code in the original Part 2, Section 4.5). Do not change `PROMPT_TEMPLATE` or `MAX_NEW_TOKENS`, or the signature changes and resume breaks. Log line `[RESUME]` means healthy. `[STALE]` means stop and investigate.

---

## 5. Decision log

**Adopted:** Fakeddit with inherited labels; same-class image replacement; English comments; generative LLM over NLI; Llama 3.2 11B Vision zero-shot with joint input; four classes with OOC excluded, strict plurality and pruning; macro F1 as the headline; validation/test isolation; 84.58% as the main result; fake-only Media Trial reported beside 49/50; controlled ablation with a shared neutral prompt; prompts renamed FD-P1/P2 and RE-V1–V4.

**Rejected or retired (do not repeat):** BanglaBERT + ViT + co-attention and Bengali translation; uniform fallback; NLI or sentiment models as the stance engine; combined balanced validation+test set; RE-V2 and RE-V3; using the keyword split as proof of image benefit; reconstructing predictions from the errors file; using 49.46% as the main result; hybrid LLM-filter + DeBERTa cascade; asking the model whether it used the image; "micro F1"; 89.83% as a headline.

---

## 6. Literature (corrected nine-paper list)
1. Cruickshank & Ng, *Prompting and Fine-Tuning Open-Sourced LLMs for Stance Classification* (arXiv 2309.13734)
2. Ng, Cruickshank & Lee, *Political Bias in LLM Stance Classification* (ICWSM 2025)
3. Lan et al., COLA: *Collaborative Role-Infused LLM-Based Agents* (ICWSM 2024)
4. Ma et al., *Chain of Stance* (arXiv 2408.04649). Author attribution needs re-verification.
5. Mahmoudi et al., DyMoAdapt (arXiv 2405.11637)
6. Pangtey et al., *LLMs Meet Stance Detection* survey (arXiv 2505.08464)
7. Su, Cardie & Nakov, *Adapting Fake News Detection to the Era of LLMs* (NAACL 2024 Findings)
8. MuMiN (Nielsen & McConville, SIGIR 2022)
9. FakeNewsNet (Shu et al., *Big Data* 2020)

Add: the Fakeddit paper (LREC 2020) and the RumourEval 2019 overview (S19-2147). Remove unverified Q1/CORE ranking claims.
**Synthesized gap:** almost all of these are text-only. Stance papers never link stance to veracity, and fake-news papers use comments only as a detection signal. None combines a VLM reading image + headline + each comment, per-post aggregation, and authenticity-conditioned Media Trial flagging.

---

## 7. Open questions
1. **~2,000-comment claim:** only the 934-row (50-post) human sheet is in the repo. Are the other 50 posts human-labelled? If so, they would give an untouched test set for the filter.
2. Did both researchers label every comment independently? If so, compute human–human κ.
3. Provenance of the 245 set: the methodology draft says "AI draft, corrected", but the 934 set was fully human and blind.
4. The `llm_prediction` column sits beside `human_label` in the sheet. Prepare a one-line answer on how the sheet looked at labelling time.
5. Rows 138, 927 and 336 need checking, and one consistent rule for captioned imgur replies is needed.
6. Be ready to defend photoshopbattles on the Real side, using Fakeddit's category definitions (not re-verified).
7. Reserve pool mismatch: 57,739 vs 57,886.
8. Number of skipped malformed comment lines (never counted).
9. Should the artifact filter go into the production pipeline and the architecture diagram?
10. Rerun the old FD-P1 prompt in the controlled script (~80 min with image, ~10 min text-only) to test whether the 84.58% vs 49.46% gap is wording alone.
11. Wrong-image test: not run.
12. Qwen3-VL-8B results: unanalysed.
13. Final RumourEval prompt (RE-V1 vs RE-V4), and test results for the other four models.
14. Support-volume metric: undecided, future work.
15. Supervisor confirmation of the title and supervisor names.
16. **Security:** an earlier script exposed a hard-coded Hugging Face token. Confirm it was revoked.

---

## 8. Next steps

**Before 1 Dec (report):**
1. Lock the numbers, noting which prompt produced which result.
2. Report the OOC failure honestly: the VLM never emits OOC with an image, and a deterministic filter lifts macro F1 from .5588 to .7675 (show both rows).
3. Fix the architecture diagram: no truncated labels; Fake/Real shown as a dataset label input; Llama collapsed to one "pretrained, frozen, 4-bit" box; the filter, stance vector, strict rule and pruning steps made visible.
4. Rename prompts consistently.
5. Write the limitations: OOC failure; 50-post pilot and first-25-comment cap; low-resolution images; inherited labels; share vs volume; prompt sensitivity; RumourEval weakness (test macro F1 .466); keyword split is descriptive; filter designed on the evaluation posts.
6. Draft methodology, setup, results, error analysis and related work, and add the "potential Media Trial" caveat to the abstract.

**If GPU time remains:** old-prompt rerun, wrong-image test, add the filter to the Colab code, analyse the Qwen reports.

**Pre-defense (6 Dec) Q&A to prepare:** why OOC fails and how the filter fixes it; what the image adds (net +178, p < 1e-6); inherited labels, not fact-checking; why macro F1; the 84.58% vs 49.46% gap; what fake-only 24/25 means; why nothing was trained.
