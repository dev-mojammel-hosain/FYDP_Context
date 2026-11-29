Okay, Claude. So I have been working on my research paper, on my research project for last 7 or 9 months, and I have already gone through a long way on my research. But I want to give you all the context on my of my research and everything, the progress and the everything, the progress, the findings, and the report or models, results, reports, A to Z. So, but I have been using multiple AI chats like Gemini, ChatGPT, and all. So I have multiple chats and multiple research topic, multiple research history. So that, but that's why I have confused that how could I send you all the information on, because my research informations and findings and discussions are distributed in multiple AI chats and AI research chats. So that that's why I want to ask you that how could I send you all the informations and of my research, all the findings, all the resource, and all the model results and reports, so that you could easily understand the uh, research topic, my research motivation and objective and all everything. And I want to discuss with you about my research, that is my research is capable enough to face my pre-defense and all. So that's why and my pre-defense date is December 1, sorry, December 6, and report deadline is December 1. So I have not enough time to discuss, but I just want to clear something, some way that on for my research, that my research is capable enough, and I have worked clear, and I want to clear my research works and ending results. So that's why I want to discuss about my research and all. And end of the discussion, I want you to create me a report. So that's the first thing. But first of all, I want to know from you that how could I give you all the context, all the resource, all the findings, all the chats from of my all the discussion of my research from multiple chats, and that could help you, and the easiest way or the finest way to understand you. So please tell me that how could I send you all the research information to you.

With your report due December 1, the quickest way is **don’t send me the raw chats. Send me summaries of them, plus your actual research files.** Raw chat logs are long and repeat themselves, and they’re full of ideas you later dropped. A clean summary from each chat, combined with your real files, will get me up to speed much faster.

### Step 1: Ask each AI chat to summarize itself

Open each important Gemini or ChatGPT conversation and paste this prompt at the end:

```
I'm handing this research over to another assistant. Write a complete, structured summary of everything we discussed in this chat. Include:
1. Research topic, problem statement, and motivation
2. Objectives / research questions
3. Dataset(s): source, size, preprocessing
4. Methods and models tried (with settings/hyperparameters if discussed)
5. Results: exact numbers, metrics, tables — mark which are final vs. abandoned
6. Key decisions we made and why
7. Problems, limitations, and open questions still unresolved
8. Any references/papers mentioned
Be factual, keep all numbers exact, and don't invent anything that wasn't discussed.
```

Copy each answer into a text or Word file, and name it after where it came from, like `ChatGPT_model_tuning.txt` or `Gemini_literature_review.txt`.

### Step 2: Gather your real files

The chat summaries matter less than these, roughly in order of importance:

1.  Your current report or thesis draft, even if it’s incomplete
2.  Final results: accuracy and metrics tables, confusion matrices, graphs and figures
3.  Your code or notebooks (.ipynb, .py), or at least the final version
4.  A description of your dataset, or a sample of it
5.  Your proposal or any earlier presentation slides
6.  Your supervisor’s comments and your university’s report or pre-defense format, if you have them

### Step 3: Get them to me

Any of these works:

-   **Upload them to this Project** (“Rakib’s Mojammel FYDP”). This is the best option. The files stay there, so I can refer back to them in every chat we have before your defense.
-   **Attach them directly in this chat.** A single .zip file works too.
-   **Put them in a Google Drive folder** and tell me the folder name. Google Drive is connected here, so I can read it.

### After that

Once I have everything, I’ll:

-   check whether your objectives, methods and results actually line up
-   point out weak spots a pre-defense panel is likely to question
-   write the report

Since you’re short on time, send the draft and results first and the rest as you find them. I can start reviewing as soon as the first files arrive.

#### Files hidden when shared

Okay, so these all the MD files are from my from my ChatGPT's and Gemini's chats. I have scrapped all the chat history and everything. So you have to analyze these MD files, and alongside you have to analyze another three or four files that I have already connected or added in the project context from the GitHub link. One is you can access those file. The file name is research history progress.md. Another is research history timeline.md, and other two architecture image is arc version 1.jpg, and another is arg version 2 final.png. So this version 1 was my phase 1's architecture or diagram, and version 2 is my final architecture diagram that I have continue running currently. Okay, so you have to scrap, you have to analyze those files also. um, So analyze all those files and just try to understand my research and all, and let us discuss about my research. What's the stage right now on in my research, and pros and cons of my research, and try to understand my future works. And I have already I will send you some other resources to understand my more deep work I have done in my stance detection process. So in my stance detection process, I have already ran multiple models, LLM models, to finding my research. So I will send you the code, collab code and link for to understand the models and all. So I will also send you some report of my models results, and you have to analyze those reports. And so for right now, you just analyze these all the files I have already sent you.

I’ll start by pulling the GitHub files from your project: the two history files and the two architecture diagrams.

Used 6 tools

The project search returns those files mostly as embedded image data, so I’ll attach the repository and read the files directly.

Ran a command, used a tool

Here are the four files you named, plus the methodology file in the same folder.

Ran 6 commands, read 2 files

I’ve gone through all five handoff files and the four GitHub files: both history files and both architecture diagrams. I also looked at some of the result files in your repository, because a few of the numbers in the handoffs don’t match what’s in the repo now.

### What your research is

You start from a dataset where each post is already labelled Fake or Real (Fakeddit). You use a vision-language model (Llama 3.2 11B Vision, used as-is, no training) to read the image, the headline and each comment together. It labels every comment SUPPORT, DENY, QUERY or OOC (off-topic). You then drop the OOC comments and work out what share of the remaining comments support, deny or question the post.

If a Fake post has strictly more SUPPORT comments than DENY or QUERY comments, you call it a **“successful Media Trial”**: the crowd went along with a false claim. Posts where every comment is OOC are removed rather than guessed. RumourEval 2019 is your second, text-only dataset, used to check whether the stance labelling works outside Fakeddit.

The key idea is that whether a post is fake and how the crowd reacts to it are two separate questions. That’s a real, defensible contribution.

### Where you are now

The pipeline is built and has been run end to end on a 50-post sample. The external RumourEval benchmark has been run with prompt experiments and a full test-set evaluation. Qwen3-VL has been run as a second vision model.

What’s left for the report is mainly reconciling numbers, writing honest limitations, and fixing the diagram.

### Four problems I found in the handoffs

**1\. Your main Fakeddit numbers have changed.** Every ChatGPT handoff quotes 89.83% accuracy, macro F1 0.6165 and kappa 0.8121. Those were measured against your *old* human labels (OOC = 63). The `human_validation_sheet.csv` in your repo now has the *corrected* labels (SUPPORT 482 / DENY 317 / QUERY 40 / OOC 95). I recomputed the scores against them, and they match your current `llama_3_2_vision_detailed_report.txt`:

|  | Old labels (in handoffs) | **Current labels (use these)** |
| --- | --- | --- |
| Accuracy | 89.83% | **84.58%** (790/934) |
| Macro F1 | 0.6165 | **0.5588** |
| Kappa | 0.8121 | **0.7266** |
| Media Trial agreement | 48/50 | **49/50**, kappa 0.9467 |
| OOC recognised | 0/63 | **0/95** |

If the report uses 89.83% and an examiner opens your sheet, the numbers won’t match. Use the current ones, and you can present the label correction as part of your method.

**2\. The “critical label-mapping problem” is probably already solved.** The handoffs flag a 0/1 Fake/Real mix-up between old notebooks as the biggest risk. But in your report, every subreddit sits on the side the Fakeddit paper puts it:

-   On the Real side: mildlyinteresting, photoshopbattles, upliftingnews, nottheonion and neutralnews. These are “true content” sources in Fakeddit.
-   On the Fake side: subredditsimulator, pareidolia, fakehistoryporn and the rest.

So the Fake/Real labels your current results use look correct. The older notebook naming was a naming bug in history, not in your results. One sentence in the report covers it.

**3\. “V2” means two different things.** In Gemini, V2 is a Fakeddit prompt that clarifies what counts as OOC. In ChatGPT, V2 is the RumourEval prompt with nine extra rules. Give them distinct names in the thesis, for example FD-P1/FD-P2 for Fakeddit and RE-V1 to V4 for RumourEval. Otherwise the panel will get confused.

**4\. One handoff is out of date on two points.**

-   It says the RumourEval test results were never supplied, but the V1, V2 and V4 test reports are in your repo.
-   It says the exact V4 prompt is unavailable, but the other handoff gives it: V1 plus one two-sentence rule about corrections and “how do you know” questions.

### The architecture diagrams

**Version 1 (Phase I):**

-   Llama 3.1 does the stance labelling from text only.
-   ViT is drawn as a separate image branch, but it only connects through a dotted “Contextual Validation” line, so it never actually affected the result.
-   That gap is a good, honest reason for moving to version 2.

**Version 2 (final)** has the right structure, but fix these before December 1:

-   **Many boxes have cut-off text**, such as “Successful Med”, “Standard Public” and “Vision Adapter: Ima”. Examiners notice this immediately.
-   **The headline feeds the Authenticity stream.** That suggests you predict Fake/Real from the headline. You don’t: it’s the dataset’s label. Draw it as a label input instead.
-   **Your own contribution isn’t shown.** The OOC filtering, removing all-OOC posts and the strict-plurality rule are what’s new. Right now they’re hidden inside one diamond, while Meta’s internal blocks (cross-attention, feed-forward) get most of the space. Shrink Llama to one box marked “pretrained, frozen, 4-bit” and add explicit OOC-filter → stance-share vector → rule boxes.
-   **“Public Deception & Conviction” claims more than you can prove.** You measure the stance people express in comments, not what they believe or whether anyone was harmed. Something like “Support-dominant false claim” is safer.

### Strengths

-   **A clear idea with a precise rule.** You don’t just say “fake news is dangerous”. You define exactly when a Media Trial happens, handle ties strictly, and remove posts with no usable comments instead of inventing an even split.
-   **You compared against real alternatives.** Two NLI models, a sentiment model, two Llamas, and now Qwen. The 245-comment Phase I comparison (18% to 84% accuracy) shows why you moved to a generative model.
-   **You test outside your own dataset.** RumourEval, with the validation and test splits kept separate and the test set left in its natural imbalance, shows care about evaluation.
-   **You report your failures honestly.** The V2 and V3 prompt failures and the zero-OOC result count in your favour if you present them as findings rather than hide them.
-   **The data engineering is solid and well documented.** That includes the parser fixes, swapping in replacement posts for dead image links while keeping the 50/50 balance, and checkpointing so Colab disconnects don’t lose work.

### Weaknesses the panel is likely to raise, most serious first

1.  **The model never predicts OOC (0/95), even though your method depends on filtering OOC out.** Fixing that, or showing a fix on a separate sample of posts, is the most valuable thing you could still do.
2.  **Accuracy is flattered by imbalance.** SUPPORT and DENY are 86% of the labels. QUERY recall is only 0.33. Lead with macro F1 and per-class scores.
3.  **The Media Trial agreement is weaker than it looks.** Real posts are automatically “not a Media Trial”, so 25 of the 50 matches are guaranteed. Report the 25 fake posts on their own (24/25 matched).
4.  **You can’t yet say the image helps.** There’s no run with the image removed. The “visually grounded” group is a different set of comments, not the same comments with and without images.
5.  **The human labels may be biased.** Labels were drafted by AI and then corrected by the two of you, with no independent double labelling, and it’s unclear whether you could see the model’s prediction while labelling.
6.  **The sample is small.** 50 posts, the first 25 comments of each, all images low-resolution. Present it as a pilot validation, not as a general result.
7.  **RumourEval is only moderately strong.** Test macro F1 is about 0.47, and SUPPORT precision is around 15%, which matters because your rule is built on SUPPORT.
8.  **Two dimensions of risk are missing.** The rule measures whether support dominates, not how much support there is (your own 20-versus-5,000 example). Put this under future work.

### Future work for the report

-   Fix the OOC boundary, test it on fresh posts, and finish labelling all 1,900 comments.
-   Run the same comments with and without the image to measure what the image contributes.
-   Report post-level results for fake posts only, plus how far off each post’s predicted stance shares are.
-   Add a measure of support volume alongside support dominance.
-   Extend to Bengali or Facebook data, which was your original motivation.

### One thing I noticed in the repo

Qwen3-VL-8B has results there, but I’ve only read their summary lines:

-   On RumourEval validation it scores 0.580 macro F1, the best of any model you’ve run.
-   On the RumourEval test it falls to 0.317.
-   On Fakeddit it gets only 29% accuracy.

That pattern is odd enough that it’s either an interesting finding or a setup or parsing problem. I’ll look at it properly when you send the model code and reports.

With the report due December 1, I’d suggest doing things in this order: agree on the final numbers (table above), fix the diagram, and then I’ll draft the results and limitations sections. Send the Colab code and reports next, especially the Fakeddit inference notebook with the exact prompt, since that’s where the zero-OOC problem probably comes from. Want me to save the corrected numbers and these findings as a doc in your Project, so any new chat starts from the right figures?

Okay, so I'm going to confirm you on your findings that which are correct and which are not. So I'm going to one by one, and some of your findings is not understandable to me. So I will ask you further. But first of all, I will tell you that which are the correct you correctly you have understand or you have selected. Okay, so first one is the four problem you have found that in the handle. One is your main fake date number have changed. Okay, so yes, the number is changed because I have manually checked the CSB human level of the OOC, and I have changed some human levels. Then I ran the model on human validation dataset again, and then I found that my current table is 84.58%, not 89, and the future one is a future one was 89.83. So my current level is 84.58%, and I will use this. So this you got this very cleverly. Thank you. And another is the critical level mapping. The one real side is okay, so this is also that critical mapping is also correct, that you correctly labeled the okay, version 2 means of that OC. Okay, this is also the 3 is also the correct, but ignore. I will edit the number of PD1 or FD2. Okay, then another is hand off is out date 2 points. Okay, uh, uh it is says the remote. The architecture diagram version 1 you have understand very clearly. This is good. The version 2, the final right now, my current more architecture is that you have told that is also correct. I am using the version 2 final. Okay, so these all the correct, and in the next chat I will tell you my confusion about your findings.

Thanks for checking those. Here’s what we’ve now agreed on, so we both work from the same baseline:

-   **Fakeddit results use the corrected human labels:** 84.58% accuracy (790/934), macro F1 0.5588, kappa 0.7266. Media Trial agreement is 49/50 (kappa 0.9467), and the model still recognises 0 of 95 OOC comments. The 89.83% figure was from the older labels and will be described as superseded.
-   **The Fake/Real mapping is correct.** The subreddits fall on the side Fakeddit assigns them, so the old notebook inconsistency is only a historical note.
-   **The prompts will get separate names** (FD-P1/FD-P2 for Fakeddit, RE-V1 to V4 for RumourEval). You’ll handle the renaming.
-   **Two points in the older handoff are out of date:** the RumourEval V1, V2 and V4 test results exist, and V4 is V1 plus the one-sentence rule about corrections and “how do you know” questions.
-   **Architecture:** version 1 was the Phase I design, and version 2 final is what you’re running now. The suggested diagram fixes still apply.

Send your questions about the parts that weren’t clear. Ask in English or Bangla, whichever is easier, and I’ll explain each one with an example from your own data.

Okay, so my confusion is that you have sent me 8 weakness. The panel is likely to rise almost serious first. Okay, so my confusion is that in the four number, number 4, you say that you can't yet say the image helps. There is no run with the image removed. The visually grounded group is a different set of comment, not the same comments with and without image. So I don't understand this. And another one is the uh, the media trial agreement is the number 3 is the media trial agreement is weaker than it looks. So please clear that report the 25 fake post on their own. So I don't understand this sentence. What are you talking about? Please explain me this. And also okay, so the number 1 weakness that you have told me that the model never predicts OOC. So I will try to fix the problem with you. I will discuss later on this problem, but first of all, you need to clear my confusion on those 3, 4. And another is the accuracy is fluttered by imbalances support, and I will defend you that. Um, I know that my data set is imbalanced, and I will defend this with some information. That's why I use micro F1 score as my judgment class, as my result or result analysis. So that's why I don't depend on the accuracy. I will only depend on the micro F1 score. Okay, so I want to clear you one thing that in the number 5 you have told me that the human label may be biased. In this, you said that label were drafted by AI and then corrected by the two of you. I want to clear that. Uh, First of all, I was already uh, labeled labeled the data set. We human labeled the data set before AI drafted the his label. So on this data set, there was a confusion on you that first AI drafted the data set labels, and then I corrected the labels. That is not true. Uh, Me and my teammates are both are human, and both are manually labeled the data set. Then we run the AI model without seeing the label. And we also that when we were labeling the manually the labels, we didn't see the AI label. So this is I want to clear. Then after human labeling, we ran the model, and then AI drafted his label on the data set. So I want to clear this. Okay, the sample is 50 post, but I have already run a 100 post, and uh, with the comment of 2000 comments, and I already labeled those data set of 2000 data set. uh, AI already labeled of 2000 data set. So but I the those 50 post was for test purpose, for validation purpose, but I have already run AI model on my 2000 data sets. Okay, please explain me in the number 7 that you told me that Reamer Evil is only moderately strong. Taste macro F1 is 0.47. Okay, so could you explain me in detail that what is the weakness in this? Uh, What is the weakness of this part? Y- You you mean to me? Okay, my another confusion is the number 8 that you said 2 dimension of risk are missing. The rule measure whether support dominates, not how much support there is. Your own 220 versus 5,000 example. Put this under future work. So, could you please explain me that do you mean by this 2 dimension of risk are missing? So, please explain.

Ran a command

I’ll take your points in order, starting with the four you asked me to explain.

### #4: “You can’t yet say the image helps”

Your report splits the 934 comments into two groups:

-   **65 “visually grounded” comments**, which mention the picture (“this is photoshopped”, “look at the shadow”). Accuracy: 93.85%.
-   **869 “purely textual” comments**, which don’t. Accuracy: 83.89%.

It’s tempting to read that as “the image helps by 10 points”, but it doesn’t show that. These are **different comments**, and the image was given to the model for **both** groups.

The 65 visual comments might simply be easier. “That’s clearly photoshopped” is an obvious DENY even without seeing the picture. It’s like two classes taking different exams: if one scores higher, you can’t tell whether the students were better or the exam was easier.

**To show what the image adds, run the same 934 comments twice:**

1.  Image + headline + comment (you already have this).
2.  Headline + comment only, with no image. Keep the same prompt and model.

Then count how many comments the image turned from wrong to right, and from right to wrong. That’s called an ablation.

Llama 3.2 Vision can already run text-only (you did that for RumourEval), and 934 rows took about 13 minutes for Qwen. **I’d do this before December 6.** It’s the first question a panel asks about a multimodal thesis: “what does the image actually add?”

### #3: “Media Trial agreement is weaker than it looks”

Your rule says a **Real post can never be a Media Trial**, whatever the comments say. So for all 25 Real posts, both the humans and the model automatically say “No”. Those 25 matches are guaranteed, not earned. Half of your 49/50 is free.

The meaningful test is the **25 Fake posts**, where the comments actually decide the answer. I counted them from your `human_validation_sheet.csv`:

|  | Model: Media Trial | Model: not |
| --- | --- | --- |
| **Humans: Media Trial** | 12 | 0 |
| **Humans: not** | 1 | 12 |

This is good news for you:

-   Agreement on fake posts is **24/25 (96%)**, and kappa on fake posts only is about **0.92**.
-   The model found **all 12** Media Trials the humans found, with **1** false alarm.

So the weakness was only in how the number is presented, not in the result. Report the fake-only table alongside 49/50, and that panel question becomes one of your strengths.

### #7: “RumourEval is only moderately strong”

Test macro F1 is **0.466** (RE-V1). In context:

| Reference point | Macro F1 |
| --- | --- |
| Always answering COMMENT | 0.228 |
| **Your Llama 3.2 RE-V1 (zero-shot)** | **0.466** |
| Best 2019 competition systems (trained, with full threads) | about 0.62 |

You’re about **twice the trivial baseline**, but below published systems. That gap is defensible: they trained on the data and saw whole conversations, while you use no training and see only source + reply pairs. Say that explicitly.

**The real concern is SUPPORT precision.** On the test set, the model said SUPPORT 293 times, but only 45 were truly SUPPORT, and **243 were actually COMMENT**. That’s roughly 15% precision. Your Media Trial rule counts SUPPORT comments, so if the model calls neutral comments SUPPORT, it can **invent Media Trials that aren’t there**.

The fair defence is that on Fakeddit, your actual target data, SUPPORT precision is 0.87, so the problem is much smaller there. RumourEval shows the model gets less reliable when most replies take no stance at all, as in real Twitter threads. Present it as a measured limitation, not something to hide.

### #8: “Two dimensions of risk”

Your rule answers one question: **did supporters outnumber deniers and questioners?** That’s about the *share* of support. It doesn’t answer a second question: **how many people supported the false claim?** That’s the *volume* of support.

Your own example:

|  | Post A | Post B |
| --- | --- | --- |
| Valid comments | 40 | 25,000 |
| SUPPORT | 20 (50%) | 5,000 (20%) |
| Your rule says | **Media Trial** | **Not a Media Trial** |

Post B has 250 times more supporters, so arguably more people were misled, yet your rule ignores it because deniers were the majority. Neither measure is wrong; they measure different things. You only read the first 25 comments per post, so you can’t measure volume anyway. Name it in the limitations and put “add a support-volume measure” under future work. If the panel raises it, you can say you identified this yourselves.

### Your clarifications

**#2, accuracy and imbalance:** I agree. One small but important wording fix: you said **micro** F1, but I think you mean **macro** F1. They’re different:

-   **Macro F1** averages the four classes equally, so weak QUERY and OOC pull it down. That’s the honest one, and it’s what all your reports use (0.5588).
-   **Micro F1** is exactly the same as accuracy for this kind of task, so it would be just as inflated by imbalance as accuracy.

Make sure the report says “macro”. If an examiner reads “micro F1”, they’ll argue you used the misleading metric. With macro F1 as your headline number, I’ll drop #2 as a weakness.

**#5, human labels:** Thank you, that’s an important correction, and it makes the labels much stronger:

-   You both labelled by hand first.
-   You never saw the AI labels while doing it.
-   The model ran afterwards.

So the human labels are independent of the AI. One follow-up question: **did you and your teammate each label every comment separately and then compare, or did you split the comments between you?** If you each labelled all of them and still have both sheets, compute the agreement between the two of you (Cohen’s kappa). That’s strong evidence that the labels are reliable.

Also check the 245-comment Phase I set. The old notes say AI drafted those labels and you corrected them. If that’s also wrong, we’ll correct it in the report too.

**#6, sample size:** I can see the model’s predictions for all 100 posts in `100_sampled_posts_final_results.csv`. But the only **human** labels in the repo are the 934 rows for 50 posts. So:

-   **If you have human labels for the other 50 posts** (about 966 comments), send that file. Your evaluation nearly doubles. Even better, those 50 posts can be an **untouched test set** for the OOC fix: tune the prompt on the first 50 posts, then test once on the other 50. That’s exactly what examiners want to see.
-   **If the other 50 posts have only model labels**, we report them as model-only results (how many Media Trials the model flags), not as accuracy.

Which one is it? Once you tell me, we can move on to the OOC problem.

One question is that what do you mean by 65 visual grounded comments which mention the picture and 869 purely textual comments? How did you find that? And I don't understand what do you mean?

Ran 3 commands

I didn’t create that split myself. It comes from **your own report** (`llama_3_2_vision_detailed_report.txt`, section 5A), which your evaluation code in `Stance.ipynb` (cell 26) produced. I found the exact code that does it.

### How the code splits the comments

It uses a **keyword search**. If a comment contains any word from this list, the code marks it “Visually Grounded”:

> photo, pic, picture, image, photoshop, shopped, looks like, look at, background, shadow, crop, edit, zoom, color, face, hand, reflection, pixel, blurry, see the, visible, drawing, painting, artwork, ai, cgi …

A comment with **none** of these words is marked “Purely Textual”. That’s the whole method.

On your 934 comments:

-   **65** contain at least one of those words → “Visually Grounded”
-   **869** contain none → “Purely Textual”

Then the code reports accuracy separately for each group: 93.85% versus 83.89%.

### The idea behind it

Some comments only make sense if you look at the picture. “Is this photoshopped?” or “Look at the shadow” refer to the image. The split tries to find those comments and check whether the model handles them well.

### Why it can’t show that the image helps

**1\. Keyword matching catches many comments that have nothing to do with the image.** These are real comments from your data that were counted as “visual”:

| Comment | Matched word | About the image? |
| --- | --- | --- |
| “Popeye’s **hands** down in my book” | hands | No, it’s an idiom |
| “**Edit**: fo4 dlc, I don’t want in it…” | edit | No, a Reddit “Edit:” note |
| “…in your opening **hand**…” | hand | No, a card game |
| “…couldn’t **see the** board…” | see the | No, a school story |
| “I need context for original **pic**. Is this photoshopped?” | pic | Yes |

So the 65 are a mix of real image references and coincidental word matches.

**2\. The model saw the image for all 934 comments.** Both groups got image + headline + comment. Comparing the two groups is comparing two *types of comment*, not *image versus no image*.

**3\. The 65 might just be easier.** “Is this photoshopped?” is clearly QUERY from the words alone. A higher score on that group doesn’t prove the pixels helped.

### What to do with it

-   **In the report:** keep the split, but describe it honestly. For example: *“A keyword rule flagged 65 comments that mention visual elements; the model’s accuracy on them was 93.85%. This is a descriptive breakdown, not evidence of the image’s contribution.”*
-   **To actually measure the image’s effect:** run the ablation I described earlier. Same 934 comments, once with the image and once without, then compare which comments changed.

Does this make sense now? If so, we can go back to the questions I asked you (independent labelling, and whether the other 50 posts have human labels), or move on to the OOC problem.

Does it mean that the 65 contains that at least word of those word visually grounded mm, are refers to the image? Is that mean that only 65 comments are checked for image and the rest other 869 comment are not judged by the image, are not referred by the image? So I'm little bit confused that which part is used in vision, or both is used in vision. So I'm confused little bit. Actually, the model is the model check all the image links, or only the 65 contents that visually grounded? Tell me about this.

**The model looked at the image for all 934 comments.** The 65/869 split has nothing to do with what the model saw.

### Two separate steps

**Step 1: Running the model (the prediction step).** For every comment, the model received three things together:

-   the post’s image
-   the headline
-   that one comment

All 934 comments went through this the same way. The image was always included. Every comment on the same post got the same image.

**Step 2: Writing the report (after the model finished).** Once all 934 predictions were saved, the report code went back through the comments and sorted them into two groups for analysis:

-   comments that **mention** something visual in their words (“pic”, “photoshop”, “looks like”…) → 65
-   comments that don’t → 869

This sorting is just counting words in the comment text. It doesn’t change the predictions and doesn’t send anything to the model again.

### An analogy

Imagine 934 students all take the same exam, and **everyone gets the same picture on their question paper**. After grading, a teacher separates the answer sheets: “students who wrote the word ‘picture’ in their answer” (65) versus “students who didn’t” (869).

The 869 students still had the picture. They just didn’t *write* about it. The split is about **what the comment talks about**, not about **what the model was shown**.

### So what does “visually grounded” mean?

It means **the commenter is talking about the image**, for example “Is this photoshopped?”. It does *not* mean “the model used the image for this comment”. The model had the image every time.

That’s also why the split can’t tell us whether the image helped: the model had the image in both groups, so there’s nothing to compare against. To measure the image’s contribution, you need one run **with** the image and one run **without** it, on the same comments.

One note: I’m basing this on your report and your pipeline design. I haven’t seen the inference notebook itself yet. When you send the code, I’ll confirm that the image is passed for every comment.

Okay, so that's the visually grounded and the two sorting way is just only for the report and report generation. So I think that's not that's not the thing about concern. So that's an ignorable thing. uh, We don't those reports, how the reports is measure the result is not our concerning thing. Those report is only describe that how our model is performing. So so that is not our thing. That's not the serious thing. So I just want to ask you that how the model Llama 3.2 uh, process the image, and does this model accept the or contain the image context, the headline context, and the comment context at the same time, and how it's uh, cross cross match or cross attention uh, to judge the stance. So I just want to know the process behind the model, that how image context help the model, and how, to justify the stance, uh, to to declare the stance, and when the model judging a comment, does the model has the context of image and also the headline. So could you please clear in easiest and shortest way?

Yes. For every comment, the model gets the **image, the headline and the comment together, at the same time**. Here’s how, in four steps.

### How Llama 3.2 Vision reads one comment

**1\. Image → numbers (vision encoder).** The image is resized and cut into small square patches. A vision encoder, a ViT-style network built into the model, turns each patch into a list of numbers describing what’s there (a face, text, a shadow, a building…). The result is a set of “image features”.

**2\. Text → numbers (tokenizer).** Your prompt text contains the instructions, the **headline** and the **comment**. It’s split into tokens (word pieces), and each token becomes a vector of numbers.

**3\. Text and image meet (cross-attention).** The language part of the model (the Llama 3.1 text model) processes the text layer by layer, and it can attend to all of it at once:

-   **Self-attention** links words to each other. For example, “it” in the comment can connect to the subject of the headline.
-   **Cross-attention layers**, inserted between the language layers, let the text “look at” the image features. When the comment says “this is photoshopped”, those words can pull information from the image patches.

So while reading the comment, the model has the headline and the image available together.

**4\. Output.** After all layers, the model generates the next token, which is the label: SUPPORT, DENY, QUERY or OOC.

### In one line

> **Image → visual features → (cross-attention) ← headline + comment text → one stance label**

### Two points for your defense

-   **The model has access to the image for every comment, but that doesn’t guarantee it uses it.** For “lol nice”, it probably relies on the text alone. That’s why the with-image versus without-image run is the only way to *prove* how much the image helped.
-   **You don’t train any of this.** You use Meta’s pretrained weights in 4-bit, as they are. Your contribution is the prompt, the stance taxonomy, the OOC filtering and the Media Trial rule, not the model’s internals. In the architecture diagram, this whole process can be one box: *“Llama 3.2 11B Vision (pretrained, frozen)”*.

Do you think that there is any other way to identify that is the image uh, is used for identify the stance? I'm running the code. I'm running the dataset without image, and the result will coming soon. But before coming the result, I just want to ask you that is there any other way to prove that how much image is helped or to our stance?

Yes, there are several. The **with/without run you’re doing now is the main one**, and the others below add evidence on top of it, roughly from strongest to weakest.

### 1\. With image vs. without image (running now)

Don’t just compare the two accuracy numbers. Compare **comment by comment**:

-   how many went **wrong → right** when the image was added (the image helped)
-   how many went **right → wrong** (the image hurt)

If “helped” is clearly bigger than “hurt”, that’s your evidence. A McNemar test on those two counts tells you whether the difference is statistically meaningful; I can compute it when your results arrive.

Also make sure the two runs differ **only** in the image: same prompt, same model, same settings.

### 2\. Wrong-image test (strongest extra check)

Run the same 934 comments, but give each post the **image from a different post**.

-   If accuracy with the wrong image **drops** below the correct-image run, the model is really reading the image *content*.
-   If it stays the same, the model is ignoring what’s in the picture.

It’s cheap (about another 13 minutes) and very convincing to examiners.

### 3\. Blank-image test (optional)

Give a plain grey image instead. This separates two effects: “the model behaves differently just because an image slot exists” versus “the model uses what’s in the image”. It’s useful only if the with/without results look strange.

### 4\. Focus on comments that really need the image

From the flip results, pick out the comments that changed and **check by hand** whether understanding them requires the picture (“that’s not even the same guy”, “look at the hands”). A small table of real examples where the image fixed the answer is very persuasive in a defense.

### 5\. Attention maps (not recommended now)

You can visualise which image patches the model attended to. It’s complex with a 4-bit model and only gives pictures, not proof. Mention it as future work.

### What not to use as proof

**Asking the model “did you use the image?”** Its explanation isn’t reliable evidence of what it actually did internally.

### What I’d do before December 6

Run #1 (in progress), #2 (one more run) and #4 (examples from the flips). Together they answer “does the image help, and does the model really use it?”

Be prepared for the image to help only a little. Most comments are pure text reactions, so a small gain, or a gain only on image-related comments, is a normal and honest finding.

Send the text-only results when they’re done and I’ll do the comparison and flip analysis.

#### Files hidden when shared

So this is the report of Llama 3.2 run without image dataset. Same dataset, just without image. Just only this model only run on headline and comments. So this is the result. Analyze the report and find the and define that how much vision model helps us. In this report, you can find both result with image and without image. So compare the result and give me the analyze the report.

The headline numbers are dramatic, but **I don’t think this result can go into the report as-is yet**. A drop this large points to the two runs differing in more than just the image. Here’s the comparison first.

### The comparison

| Metric | With image | Without image | Change |
| --- | --- | --- | --- |
| Accuracy | 84.58% | 29.44% | −55.1 pts |
| Macro F1 | 0.5588 | 0.2770 | −0.28 |
| Kappa | 0.7266 | 0.1289 | −0.60 |

Per class (F1):

| Class | With image | Without image |
| --- | --- | --- |
| SUPPORT | 0.920 | 0.346 |
| DENY | 0.889 | 0.383 |
| QUERY | 0.426 | 0.159 |
| OOC | **0.000** | **0.221** |

How often each label was predicted:

| Predicted | With image | Without image |
| --- | --- | --- |
| SUPPORT | 546 | 120 |
| DENY | 367 | 237 |
| QUERY | 21 | **400** |
| OOC | **0** | **177** |

### Why I’m suspicious

**1\. The drop is far too big.** Taken at face value, it says the image is responsible for about two-thirds of the model’s correct answers. But in your data, 93% of comments don’t even mention the image (“lol”, “this is so true”, “fake news”). Text-only models do much better than 29% elsewhere in your own project:

-   Llama 3.1, text only, Phase I 245-comment set: 83.67%
-   The same Llama 3.2, text only, on RumourEval: 54%

A 29% score is close to random guessing for a 4-class problem with this distribution.

**2\. Without the image, the model calls 43% of all comments QUERY.** That includes 213 comments the humans labelled SUPPORT. A model that “doesn’t know” answers QUERY, as if it’s confused.

The most likely cause: the text-only prompt still mentions an image (“look at the image and the headline…”), but no image is given. The model then reasonably decides it can’t judge and says “uncertain”. That would be a prompt artifact, not evidence about the image.

**3\. The two runs behave as if they’re two different pipelines.** The with-image run **never** predicts OOC (0 of 934). The text-only run predicts it 177 times. If only the image were removed, I’d expect a similar label pattern with somewhat lower accuracy, not a completely different one. This suggests the prompt, the parser or the settings differ between the runs.

It also gives us a clue for the OOC problem: the text-only run *can* output OOC, so something in the with-image run is blocking it.

**4\. The pattern matches your Qwen run almost exactly.** Qwen on Fakeddit: 29.23% accuracy, macro F1 0.29, also heavy on QUERY and OOC. Two different setups landing on the same unusual pattern suggests something shared with the newer code, such as the same prompt template or evaluation code. The with-image Llama predictions may have come from your earlier pipeline.

### What I need to check

1.  **Both notebooks:** the with-image run that produced `llm_prediction`, and this text-only run. I’ll compare the exact prompts, parser, decoding settings and `max_new_tokens`.
2.  **Both prediction CSVs** with the raw model outputs, so I can do the comment-by-comment comparison (how many went wrong → right with the image).
3.  **One quick question:** were the with-image predictions generated **fresh** on the corrected human-label sheet, or are they from the original 100-post run that was then matched to the new labels?

### If the difference turns out to be real

If the prompts are truly identical apart from the image, this becomes a strong finding. But it needs explaining (“without the image, the model can’t resolve what comments refer to and defaults to uncertainty”), and it should be backed by the per-comment flip table and the wrong-image test.

At the moment, the honest statement is: *“Removing the image changed predictions substantially, but the comparison is not yet confirmed to be controlled.”*

Send the two notebooks and CSVs when you can. This also connects directly to fixing the OOC problem, so it’s worth doing first.

#### Files hidden when shared

Okay. After you said that, I have looked into the collab code and I have found some alarming things, and I have fixed some of them. And you need to review the without image code so that we can make sure that everything is fine before we give it another test. So as you had said that the text only prompt still mentions an image, so I have fixed it. Now look closed into it if there is any other problem in this code, so that after you give me the review, I will give it a run, and then after that I will give you the without image performance report.

I reviewed the whole cell. Six things need attention before you run it again. The first three would make the new result wrong or meaningless.

### Must fix before running

**1\. The prompt still mentions the image.** These lines are unchanged:

```
"- SUPPORT: Validates, agrees with, or defends the headline/image.\n"
"- DENY: Refutes, contradicts, disputes, or disproves the headline/image.\n"
```

Maybe you fixed it in Colab and attached an older copy, but check. Lines 214–215 also repeat the same instruction twice, and the first one has a typo (`labels:.`).

**2\. The script will not run the model again.** This is the most important one. Section 5 resumes from `llama_3_2_without_image_fakeddit_validation.csv`. That file already exists on Drive with 934 rows from your first run. So the script will print `[COMPLETE] All 934 rows already exist`, skip inference completely, and rebuild the report from the **old predictions**, which used the old prompt. You’d get the same 29.44% again.

Fix: use new output filenames (for example add `_v2`), or move or delete the old CSV first.

**3\. The two runs must use the same prompt.** A fair ablation changes only one thing: the image. I haven’t seen your with-image code yet. Its zero-OOC pattern makes me suspect its prompt or parser differs from this one. If the prompts differ, the comparison measures “prompt A + image vs. prompt B”, not the image.

The cleanest solution is to **run both conditions in this same script, with one shared prompt and one parser**, switching only whether the image is passed. Then you don’t depend on old files at all.

### Should fix

**4\. The with-image predictions are loaded in a fragile way.** Section 9 looks for a full CSV. If it doesn’t find one, it *reconstructs* the with-image predictions by copying the **human label** onto every row that isn’t in the misclassifications file. If that misclassifications file was made with your **old** human labels, the reconstructed “with-image” column is wrong.

Your `human_validation_sheet.csv` already contains the with-image predictions in its `llm_prediction` column, but the script never looks there. Fix #3 solves this completely.

**5\. Unparseable answers are silently counted as OOC.** `parse_stance` returns OOC when it can’t find a label. Some of your 177 OOC predictions in the text-only run may have been odd answers, not real OOC judgements. Record whether each answer was parsed or fell back to OOC, and count the fallbacks in the report.

**6\. Raw model output is lost.** It’s only kept in the errors file. On resume, the code even overwrites it with the parsed labels (`raw_outputs = predictions.copy()`). Save the raw text as a column in the main CSV, or in a separate file if you want to keep the 7-column format. Without it, we can’t see what the model actually said.

### Suggested replacement for the prompt and parser

The **same** prompt for both conditions. With the image, the image is simply attached; the wording doesn’t depend on it.

python

```
def build_prompt(title, comment):
    return (
        "You are an NLP misinformation researcher evaluating crowd discourse on news media.\n"
        f"Post Headline: {str(title).strip()}\n"
        f"User Comment: {str(comment).strip()}\n\n"
        "Classify the comment's stance toward the post's claim into EXACTLY ONE label:\n"
        "- SUPPORT: Validates, agrees with, or defends the post's claim.\n"
        "- DENY: Refutes, contradicts, disputes, or disproves the post's claim.\n"
        "- QUERY: Expresses doubt, asks questions, or demands verification/evidence.\n"
        "- OOC: Out of context, spam, bot reply, or irrelevant chatter.\n\n"
        "Output ONLY the category name:"
    )

def parse_stance(raw_output):
    cleaned = raw_output.strip().upper()
    if cleaned in CLASSES:
        return cleaned, "exact"
    m = re.search(r"\b(SUPPORT|DENY|QUERY|OOC|COMMENT)\b", cleaned)
    if m:
        return ("OOC" if m.group(1) == "COMMENT" else m.group(1)), "matched"
    if "OUT OF CONTEXT" in cleaned:
        return "OOC", "matched"
    return "OOC", "fallback"   # count these separately in the report
```

For the with-image condition in the same loop:

python

```
content = ([{"type": "image"}] if USE_IMAGE else []) + [{"type": "text", "text": prompt_text}]
messages = [{"role": "user", "content": content}]
formatted = processor.apply_chat_template(messages, add_generation_prompt=True)
inputs = (processor(images=img, text=formatted, add_special_tokens=False, return_tensors="pt")
          if USE_IMAGE else
          processor(text=formatted, add_special_tokens=False, return_tensors="pt")).to(model.device)
```

Run once with `USE_IMAGE = True` and once with `False`, each writing to its own new CSV. Keep everything else the same: `max_new_tokens=10`, greedy decoding, and the same 934 rows.

### What’s fine

-   4-bit NF4 loading and the GPU cache check
-   Greedy decoding and slicing off the prompt tokens before decoding
-   The text-only chat template: no image token, no pixel values
-   Saving to Drive after every row
-   The McNemar test and the post-level Media Trial comparison in section 10

### Expect a new with-image number too

If you rerun with-image using this shared prompt, its result will probably differ from 84.58%, because that number came from your earlier prompt. That’s fine: the thesis needs **one controlled pair** (with and without image, same prompt). This new prompt might even fix the zero-OOC problem.

Can you also send the with-image notebook that produced the 84.58%? Then I can tell you exactly how its prompt differs from this one. Do you want me to write the full corrected cell for both conditions, or will you apply these changes yourself?

Okay, so give me the updated code. Uh, uh, First of all, fix the issues that you suggest me. Then update the code, whole code, and then give me the updated code. You must remember that the file names and the other things must be same.

I’ll rewrite the full cell with all six fixes. All your existing file names stay the same, and old outputs get backed up instead of reused.

Created a file, ran a command

I’ll do a dry run with a fake model so it doesn’t waste your GPU time.

Ran 3 commands

The dry run works end to end. Next I’ll check that a second run resumes correctly instead of starting over.

Ran a command, shared files

I’ve updated the cell with all six fixes, and the file is `llama32_fakeddit_image_ablation_cell.py`. Your existing file names are unchanged. Paste the whole file into one Colab cell and run it. I couldn’t run it on your GPU from here; instead I ran it end to end with a fake model standing in for Llama 3.2. That confirmed the full run, the resume after an interruption, and the backup of your old file all work.

**What’s fixed:**

1.  **The prompt no longer mentions the image.** “headline/image” now reads “the post’s claim”, and the repeated instruction line with the typo is removed. The full prompt is printed at the top of the report, so you can show it in the thesis.
2.  **Old results can’t be reused by accident.** Every row is saved with a fingerprint of the prompt and settings. The cell only resumes from your Drive files if that fingerprint matches. Your first text-only file (the 29.44% run) will be renamed with a `_backup_` timestamp and kept, then a fresh run starts.
3.  **Both versions run in this cell with the same prompt and parser.** The text-only run goes first (about 8 minutes). Then the with-image run, which should take somewhat longer, saves to `llama_3_2_with_image_fakeddit_validation.csv`, a name your old cell already referred to. If an image is missing, the cell stops instead of quietly using a blank image.
4.  **No more rebuilding with-image predictions from the errors file.** The old 84.58% predictions are read straight from the `llm_prediction` column of your sheet. They appear only as a labelled reference, not in the comparison.
5.  **Answers the parser couldn’t read are counted.** A “parser audit” line in the report shows how many answers had to be defaulted to OOC.
6.  **The model’s raw answer is saved for every row**, in two new files: `llama_3_2_without_image_raw_outputs.csv` and `llama_3_2_with_image_raw_outputs.csv`.

**What’s new in the report:** a fake-posts-only Media Trial table, the predicted-label counts next to the human counts, and an exact McNemar p-value. The keyword split is now labelled “descriptive only”.

If you only want the text-only run, set `RUN_WITH_IMAGE_ARM = False` at the top.

The new with-image score will probably not be 84.58%, because the prompt is different now. That’s expected. The thesis comparison uses the two new runs, which differ only in the image. Send me the report when it finishes.

Currently, the inference is running the without image and with image inference. It's still running. It didn't end, so it's running currently right now. But I want to ask you a question that you have gave me a prompt where you didn't mention any image, which is good for the without image run, but for the with image, why you didn't mention the image in the prompt?

I left the image out of the prompt on purpose, so the experiment changes only one thing.

**The goal is a fair test.** The question we’re answering is: *does the image itself help?* To answer it, the two runs must be identical except for the image. If the with-image prompt also said something like “look at the image”, two things would change at once: the image and the wording. If the score then went up, you couldn’t tell which one caused it. You’ve already seen how much a single word can matter: the text-only prompt that mentioned a missing image pushed the model to answer QUERY much of the time.

**The model still sees the image.** In the with-image run, the image is attached with its own image token, and the model reads it through cross-attention whatever the text says. It doesn’t need to be told “there is an image” to use it. The definitions say “the post’s claim”, and that covers both the headline and the picture.

**How to say it in the thesis:** *“Both conditions used an identical text prompt; the only manipulated variable was the presence of the post image.”* That’s the standard way to run an ablation, and examiners will accept it.

**Could an image-aware prompt do better?** Possibly. A prompt like *“Consider the attached image and headline…”* might make the model rely on the picture more. That’s a different question (“what’s the best prompt for the multimodal model?”) and would be a separate experiment. If you have time later, you could run it as a third configuration and report it as a prompt variant, not as part of the image ablation. For now, the controlled pair is what the thesis needs.

Okay, so I'm running the without image and with image dataset model. So the model is still running. So what do you think that is this kind of report or result make difference my thesis report? So my research core method, core target goal was to impact on social media news through media trial, through identify the media trial. So I want to identify them the whether the news is media trial or not. So I will take a my model will take a social media post, its image and its headline, then its corresponding comments also. So then it will judge the comments stance by analyzing the context with uh, the image and the headline post. So after analyzing the stance, it will label the comment stance. Let's say a image post has, let's say a post has news post has 100 comments, and then it has 60% support comments and 30% deny comments and 1% query comments, 10% query comments. So total 100%. Uh, so thus and the news is fake. So if the news is fake, the fake and real is labeled pre-labeled already, and the stance predicted by the model. Then my architecture will go through the next stage is identify the media trial. Then the stance, the majority percentage of stance is going through the support, but the news is fake. So that means the media trial could be the news could be a media trial. So I just want to my more core research purpose was that. So do you think that it's a proper defensible research topic? And the work I have been done till now, is enough for face defense, pre-defense, and moving forward to the report generation, final report generation. Give me to the point answer, not don't give me the any detailed explanation.

**Is it a defensible topic?** Yes. Fake/real labels come from the dataset, the model predicts each comment’s stance from the image, headline and comment, and a fake post whose comments are mostly SUPPORT counts as a Media Trial. That’s a clear, original and measurable research design.

**Does the image ablation change your thesis?** It only affects one claim: “the image helps”. The core pipeline stays valid either way.

-   If the image helps, that justifies using a vision model.
-   If it doesn’t, report it honestly as a finding. The pipeline still works.

**Is your work enough for the pre-defense?** Yes. You have a working end-to-end pipeline, a human-validated evaluation, comparisons with other models, an external benchmark, and post-level Media Trial results.

**Must do before December 1:**

1.  Use the corrected numbers (84.58% / macro F1 0.5588), or the new controlled run if it turns out better.
2.  Report the fake-posts-only Media Trial result (24/25).
3.  Fix the architecture diagram (cut-off text, the authenticity input, show the OOC filter and the rule).
4.  Write the limitations: OOC not detected, 50-post sample, keyword split is descriptive only, rule measures share of support, not volume.

**Be ready to answer at the pre-defense:** why OOC fails, what the image adds (this ablation), and that Fake labels come from the dataset rather than your own fact-checking.

The Llama 3.2 without image is already run successfully, but the result doesn't came out because the Llama 3.2 with image is still running, and it will also run for next 2 hours. Okay, now in my drive I have already got the CSV for the without image files, but the Llama 3.2 with image is not still generated as it will take more 2 hours. But there is a thing that the runtime is already running for 40 minutes and I only have almost like an hour of runtime. So if it's run for an hour, it will not complete because it will need another extra 1 hour. So my question is, if it disconnect and if I run it again in a different account with the same settings and drive permission and the same collapse cell and root number of file paths, then how it will work? Is it still gonna resume the progress where the llama with image left? Like suppose I have 300 posts left which is need to be run, and the collab runtime is shut down. Then after that, if I run it again in a different account with limit, then is it gonna resume it from the with image 300 post, or is it gonna rerun the whole thing like without image then with image again?

Edited a file, ran a command, shared files

Yes, it will resume from where the with-image run stopped. It won’t repeat the text-only run:

-   **Text-only:** the cell sees all 934 rows are already saved with the same prompt, so it skips this run.
-   **With image:** the cell picks up from the last saved row. If 300 rows are done, it continues from row 300.

I found one small risk and fixed it in the updated `llama32_fakeddit_image_ablation_cell.py`. Each row is written to two files, the predictions file and the raw-output file. If Colab disconnected exactly between those two writes, the files would differ by one row, and the old version would treat that as a mismatch and restart the with-image run from row 0. The new version trims both files to the same length and continues. I tested this with a fake model: it repaired the files and resumed from the right row. **Paste this new version into the new account’s cell.** Don’t edit the one that’s running now.

**For the new account, check these before you run:**

1.  **Same Drive folder.** A different account has its own Drive. Share the `FYDP Testing` folder with the new account as **Editor**. Then, in the new account’s Drive, add a shortcut to it inside **My Drive**, still named `FYDP Testing`. The path `/content/drive/MyDrive/FYDP Testing/` must open the same files, including the `downloaded_image` folder.
2.  **HF_TOKEN secret** added in the new account’s Colab, with Notebook access turned on. You can reuse the same token.
3.  **GPU runtime** (T4) selected.
4.  **Don’t change the prompt or `MAX_NEW_TOKENS`.** The resume only works when they’re identical. If they change, the cell backs up the old files and starts again from row 0.

When it starts, you should see `[RESUME] 'llama3.2_with_image': N/934 rows done...` and `Running Llama 3.2 WITH IMAGE from row N`. If you see `[STALE]` instead, stop the cell and tell me.

The runtime shown in the report will only cover the final session, not the whole run. That’s fine, just don’t quote it as the total time.

So he gave me the updated fixed code, and if my current running code cell is disconnected, then I run the your updated code into another new cell. Then if it works from where the last one is breaks, last one is from the last row where the previous cell is disconnected. So is it works from there, or is it start from the row 0?

It continues from the last saved row, not from row 0.

My fix only changed how the cell reads the saved files. It didn’t change the prompt, `MAX_NEW_TOKENS` or the model. Those three determine the run’s fingerprint (the signature), so the new cell has exactly the same fingerprint as the cell running now. When it starts, it finds the rows the old cell saved, sees that the fingerprint matches, and carries on from the next row.

What you should see when it starts:

```
[RESUME] 'llama3.2_without_image': 934/934 rows done with the same prompt/settings.
[RESUME] 'llama3.2_with_image': N/934 rows done with the same prompt/settings.
[WITHOUT IMAGE] Already complete (934 rows).
Running Llama 3.2 WITH IMAGE from row N to 934...
```

If you see `[STALE]` or `from row 0` instead, stop the cell straight away and tell me.

#### Files hidden when shared

I think model load stuck in this stage, and it shows me that That automatic file saves is failed since 11:10 p.m. and this file was remotely changed in another tab. So uh, I give you a screenshot and what should I do now?

Nothing is stuck. Both things on your screen are normal.

**1\. The model is downloading, not frozen.** Your screenshot shows:

-   `[RESUME] 'llama3.2_with_image': 449/934 rows done`. The resume worked, so it will continue from row 449, not row 0.
-   `Reconstructing 69% … 14.7GB / 21.3GB` and `Fetching 5 files: 1/5`.

The new account has never downloaded Llama 3.2, so it has to fetch the full ~21 GB of weights before loading them in 4-bit. That takes a few minutes, so just wait. After that you’ll see `Model loaded successfully` and then `Running Llama 3.2 WITH IMAGE from row 449 to 934...`.

**2\. “Saving failed” happens because the notebook is open in two places.** `Stance.ipynb` is open in your old account’s tab and in this new one, and both are trying to save the same notebook file. This **doesn’t affect your results**. Predictions are written straight to the CSVs on Drive after every row, separately from the notebook file. The red “KeyboardInterrupt” in the review window is just the old tab’s output from when the previous run was stopped.

**What to do:**

1.  **Close the `Stance.ipynb` tab in the old account.** Don’t run anything there.
2.  In the “Review remote changes” window, click **Save your changes**. This keeps the current tab’s version, and the cell code in both is the same anyway.
3.  **Don’t refresh, stop or rerun the running tab.** Let it finish.

If the save warning keeps appearing, ignore it until the run finishes, then use **File → Save a copy in Drive** so you have a clean notebook. The results are safe either way.

This is not showing the old account. This is showing the current account. My old account was on another PC, on another device, laptop, and this device is not anymore my near.

That’s fine. You don’t need the old laptop.

The “remote changes” warning comes from the notebook version that was saved from the old laptop at 11:10 PM. That saved output ends with `KeyboardInterrupt`, which means **the old run has stopped**. This matters, because two runs writing to the same CSVs at once would be a problem, and that isn’t happening.

**What to do:**

1.  In the “Review remote changes” window, click **Save your changes**. This keeps your current device’s version of the notebook. The code is identical, so nothing is lost.
2.  If the warning appears again, ignore it. It only affects saving the notebook file, not your results. The predictions are saved to the Drive CSVs after every row.
3.  Don’t refresh or stop the running cell. Wait for the download to finish and for `Running Llama 3.2 WITH IMAGE from row 449 to 934...` to appear.

When it’s done, **File → Save a copy in Drive** gives you a clean copy of the notebook.

#### Files hidden when shared

So the second code is completed, run successfully completed, and the llama 2.0 without image report is done. So here is the report file, and analyze the report.

Ran 2 commands

Short version: **the image clearly helps, and the result is statistically solid.** But the run also revealed something more important: the prompt wording changes the score enormously.

### 1\. Does the image help? Yes

Same prompt, same 934 comments; the only difference is the image:

|  | Without image | With image | Gain |
| --- | --- | --- | --- |
| Accuracy | 30.41% | 49.46% | +19.1 pts |
| Macro F1 | 0.2834 | 0.3340 | +0.05 |
| Kappa | 0.150 | 0.257 | +0.11 |
| SUPPORT F1 | 0.436 | 0.612 | +0.18 |
| DENY F1 | 0.261 | 0.574 | +0.31 |

Comment by comment:

-   **Image fixed 263 comments** (wrong without it, right with it).
-   **Image broke 85 comments** (right without it, wrong with it).
-   **Net +178 comments, McNemar p < 0.000001.** This difference is not due to chance.

Media Trial detection on the 25 fake posts (humans found 12 Media Trials):

-   **With image:** 6 of the 12 found, 0 false alarms.
-   **Without image:** 1 of the 12 found, 0 false alarms.

You can write: *“Under an identical prompt, adding the image significantly improved stance classification (net +178 comments, p < 0.001), mainly for SUPPORT and DENY, and improved Media Trial detection on fake posts from 1/12 to 6/12.”*

### 2\. The parser was not the problem

Only 2 unreadable answers in 934 without the image, and 0 with it. The model answered with a clean label almost every time, so the results reflect its real decisions, not parsing errors.

### 3\. An important finding about OOC

| Predicted OOC | Without image | With image |
| --- | --- | --- |
| This run | 306 | **0** |
| Old 84.58% run | n/a | **0** |

Whenever the model sees the image, it **never** says OOC, in both runs and with both prompts. Without the image, it says OOC often. So the zero-OOC problem isn’t caused by the parser or one specific prompt. With an image present, the model treats every comment as related to the post. That’s a real, reportable finding, and it tells us where to focus the OOC fix.

### 4\. The prompt wording changed the score dramatically

I found your old with-image prompt in `Stance.ipynb` (cell 19). It’s almost the same as this one. The only differences:

-   **Old:** “Evaluate the comment’s stance with respect to both the headline and the accompanying image”, and the definitions say “the headline/image”.
-   **New:** “toward the post’s claim”.

Yet the old run scored **84.58%** and this run scored **49.46%**. The predictions show why: the new prompt makes the model say QUERY 253 times (humans: 40), while the old prompt said QUERY only 21 times. Asking about “the post’s claim” seems to make the model judge whether the claim is *true* and then answer QUERY when unsure. Asking about “the headline/image” makes it judge whether the comment agrees with the post.

**For the thesis:**

-   Keep **84.58% (old prompt)** as your main result. Don’t replace it with 49.46%.
-   Report this run as the **controlled image experiment**, and say it used a neutral version of the prompt.
-   Present the 49% vs 85% gap as a **prompt-sensitivity finding**, like your Llama 3.1 +25-point result in Phase I.

### 5\. A question the panel may ask

The two prompts are nearly identical, but one agrees with humans 85% of the time and the other 49%. A sharp examiner could ask whether the old pipeline was different in some other way, or whether the human labels were influenced by the old predictions. The `human_validation_sheet.csv` has `llm_prediction` right next to `human_label`.

You told me you labelled blind, so prepare a clear one-line answer for this, for example how the sheet looked when you labelled.

The strongest answer is evidence. If you have GPU time, run the **old prompt, unchanged, in the new script with the image** (about 80 minutes):

-   If it reproduces about 84%, your main result is confirmed in a clean, controlled pipeline, and the gap is explained by wording alone.
-   You could then also run text-only with the old prompt (minus its image sentence, about 10 minutes) to get the image ablation under your production prompt.

### What to do now

-   **If time is tight:** use the results as they are, with the framing above. That’s enough for December 1.
-   **If you have about 90 minutes of GPU:** tell me and I’ll set the cell up for the old prompt. Only the prompt line changes, and your current results are automatically backed up, not overwritten.

Okay, so please recall uh, my thesis journey from day one to till now. If you missing something, then I will send you the information, or I will tell you that you are missing. So uh, I think I what do you think that I think I need to explain uh, explain the whole journey in a short way that you could catch fast from my resources and all.

Here’s your journey as I understand it from your files and our discussion. Tell me anything I’ve missed or got wrong.

### Phase 0: The original idea (before August 2026)

-   **Goal:** a Bengali multimodal fake-news detector combining BanglaBERT (text), ViT (image), and crowd stance from comments, fused with co-attention.
-   **Problem:** no Bengali dataset with images and long comment threads, so you switched to **Fakeddit** (Reddit posts, images, comments, Fake/Real labels).

### Phase 1: Data engineering

-   Joined about 564k posts with about 10M comments (fixed the ID/column mismatches and the parser crash).
-   Kept posts with at least 10 comments, leaving **67,739 posts**, then sampled **10,000 (5,000 Fake / 5,000 Real)**, seed 42.
-   Downloaded **10,000 images**, replacing dead links in three batches.
-   Translated all 10k headlines to Bengali with **NLLB-200**. Later retired.

### Phase 2: Choosing a stance model

-   First tried **NLI models** (DeBERTa/BART) to label comments cheaply. They labelled almost everything QUERY.
-   Built a **245-comment human-reviewed set** and compared RoBERTa-MNLI 18%, DeBERTa 25%, Twitter sentiment 30%, Llama 3.1 V1 58% and Llama 3.1 V2 **83.67%**.
-   **Chose Llama 3.1.** Prompt wording alone gave +25 points.
-   **Phase I report** submitted 2 August, with the v1 architecture: Llama 3.1 + ViT + alignment matrix.

### Phase 3: The pivot (by mid-November)

-   **Dropped** BanglaBERT, ViT, co-attention and training.
-   **New design (v2 architecture):** Fakeddit labels give Fake/Real, and **Llama 3.2 11B Vision** reads image + headline + comment and labels each comment S/D/Q/OOC.
-   **Media Trial rule:** a Fake post where SUPPORT strictly outnumbers DENY and QUERY, after removing OOC. Posts with only OOC comments are removed rather than given an even split.
-   You raised the issue that **support volume is different from support dominance**. It’s open, for future work.

### Phase 4: Multimodal validation

-   100 posts / about 1,900 comments (up to 25 per post), images at 512 px, model run on all of them.
-   Human-labelled **50 posts / 934 comments**, independently and blind. Later you corrected the OOC labels, leaving **S482 / D317 / Q40 / OOC95**.
-   **Result: 84.58%, macro F1 0.5588, kappa 0.7266. OOC = 0/95.** Media Trial agreement 49/50, and 24/25 on fake posts.

### Phase 5: External benchmark (RumourEval 2019)

-   Five models on 292 balanced validation rows. The best were Llama 3.1 at 0.554 and Llama 3.2 at 0.545.
-   Llama 3.2 prompt experiments: V1 0.545 → V2 0.521 → V3 0.426 (few-shot failed) → **V4 0.552**.
-   Test set (1,675 rows): **V1 0.466**, V4 0.456, V2 0.226.
-   Qwen3-VL-8B also run: RumourEval validation 0.580, test 0.317, Fakeddit 29%. Not yet analysed.

### Phase 6: Today (28–29 November)

-   Consolidated the handoffs from all your earlier chats into one record and corrected the numbers.
-   **Image ablation:** the first text-only run was flawed, because its prompt still mentioned the image. We fixed the code and ran a controlled pair.
-   **Result:** image helps significantly (49.46% vs 30.41%, net +178 comments, p < 0.001). The image also **suppresses OOC completely**. Prompt wording strongly affects the score (old prompt 84.58% vs new prompt 49.46%).

### Coming up

-   **Report deadline December 1, pre-defense December 6.**
-   **Still open:** the OOC fix, fixing the architecture diagram, possibly rerunning the old prompt in the controlled script, Qwen analysis, and human labels for the other 50 posts.

**Gaps I’m unsure about:**

1.  When the project actually started.
2.  Whether the other 50 posts (about 966 comments) have human labels.
3.  Whether you both labelled every comment, or split the work.
4.  Who your supervisor is now: the notes name Ms. Samia Nawshin, with Umme Ayman as co-supervisor.
5.  Any work after August that isn’t in these files.

Okay, so the OC fixed issues is already tried to fix, but I didn't fix out the OC because I'm telling you that the way I have tried that the prompting, and I tried some prompting and throw the examples, but the OC couldn't fix, and I don't know why uh, OC issues is arising, because in another uh, in another comments is in another dataset from rumor evaluate. Here our OC or comment is perfectly works, and also the same dataset on the test dataset is also worked, but in these 50 post dataset is couldn't is not working on OC. So what do you think? Why OC is not working, and is there any another way to fix OC?

Ran 4 commands

I looked at the 95 comments you labelled OOC. That shows both why the model misses OOC and a fix that works.

### Why OOC works on RumourEval but not on Fakeddit

**1\. The image stops the model from choosing OOC.** RumourEval is text-only, and there COMMENT works. On Fakeddit, OOC drops to 0 whenever the image is attached. That happened in your old run and in the new controlled run. Without the image, the same model predicted OOC 306 times. When the model sees a picture, it seems to treat every comment as a reaction to it.

**2\. Most of your OOC comments aren’t really “out of context” in the language sense.** Of the 95:

-   **32 are `[deleted]` or `[removed]`**
-   **16 are bare links** (imgur and similar)
-   several are just `r/subreddit` or `u/bot` mentions

There’s nothing for the model to judge in these. Given a headline, an image and the text “[deleted]”, it guesses SUPPORT or DENY. Prompting can’t fix that reliably, and that’s why your prompt and example attempts failed.

### The fix: a rule-based filter before the model

Mark these as OOC automatically, before the model runs:

-   `[deleted]` or `[removed]`
-   a comment that is only a URL
-   a comment that is only `r/...` or `u/...`

I applied it to your existing 84.58% predictions:

|  | Model only | Model + rule filter |
| --- | --- | --- |
| Accuracy | 84.58% | **90.58%** |
| Macro F1 | 0.5588 | **0.7675** |
| Kappa | 0.7266 | **0.8387** |
| OOC F1 | 0.000 | **0.752** (precision 0.95, recall 0.62) |
| Fake-post Media Trial | 24/25 | 24/25 (unchanged) |

The rule caught 59 of the 95 OOC comments, and it wrongly caught only 3 comments the humans labelled otherwise. Two of those three are `[deleted]` comments labelled SUPPORT and DENY, which is probably a labelling mistake, since a deleted comment can’t express a stance. Please check rows 138 and 927.

It needs no extra GPU time and it’s easy to defend: *“Platform artifacts (deleted/removed placeholders, bare links, subreddit/user mentions) carry no stance and are filtered deterministically before VLM inference.”*

### Two things to be careful about

**1\. It was designed after looking at these 50 posts.** The rule is general (any Reddit data has `[deleted]`), so this is a small risk, but say it honestly. If the other 50 posts have human labels, test the rule there as an independent check.

**2\. The remaining 36 OOC misses show an inconsistency in the labels.** Many are photoshopbattles replies like `[Latte Art](imgur link)`. Very similar replies were labelled differently:

-   `[Harry Potter patronus!](imgur)` → **SUPPORT**
-   `[Latte Art](imgur)` → **OOC**

You need **one consistent rule for “captioned photoshop-link replies”**, then relabel those comments. Pick either SUPPORT (it plays along with the image) or OOC (it’s someone’s own creative edit). After that, decide whether the rule filter should cover these too.

### For the thesis

-   Put the rule filter in the architecture as step 1 of the crowd-stance stage: **artifact filter → VLM stance → stance-share vector → Media Trial rule**.
-   Report both rows: model only (84.58%) and model + filter (90.58%).
-   Explain the OOC finding: the VLM doesn’t choose OOC when an image is present, so a deterministic filter handles platform artifacts.

Do you want me to add this filter to your Colab evaluation code, so the report calculates both versions automatically?

So, what do you think the title of my thesis paper or thesis research is? Right now, the title is uh, the multimodal deep learning for media trail detection, aligning news authenticity with public stance. But I think we need to refine or rethink about the title, project title, because multimodal deep learning is not directly aligned, but also because but multimodal is okay, but because LLM is the part of the multimodal. So could you think that is it a good title, project title for my thesis research, or you could suggest me some another or name that contain like LLMs, large language models, because I am working with large language models. I didn't train any normal machine learning model. So could you please suggest me some another name that could, or do you think that should I change the name, project title, or use some LLM to think that my core I you already know that I already work on findings, different LLMs models on different very data set. So could you think that I should change the title, and what should it be? It would be.

Yes, I’d change it. “Multimodal deep learning” suggests you designed and trained a neural network. You didn’t: you used pretrained LLMs and vision-language models zero-shot, with no training. A panel could challenge that wording. “Multimodal” is fine to keep.

**What the title should say:**

-   **Method:** zero-shot, large vision-language model, or LLM. Your main model, Llama 3.2 Vision, is technically a *vision-language model*. That’s more precise than “LLM” and still signals large models.
-   **Task:** stance detection from comments.
-   **Goal:** identifying potential Media Trials, i.e. fake posts the crowd supports.

**Options:**

1.  **Zero-Shot Multimodal Stance Detection with Large Vision-Language Models for Online Media Trial Identification**
2.  **Detecting Online Media Trials: Aligning News Authenticity with Crowd Stance Using Large Vision-Language Models**
3.  **When the Crowd Believes the Fake: LLM-Based Multimodal Stance Analysis for Online Media Trial Detection**
4.  **Quantifying Public Stance toward Fake News: A Zero-Shot Vision-Language Model Approach to Media Trial Detection**
5.  **Multimodal LLM-Based Crowd Stance Analysis for Detecting Online Media Trials on Social Media**

**My recommendation is option 2.** It keeps your original “aligning authenticity with stance” idea, which examiners already know from Phase I, and replaces “deep learning” with the accurate “large vision-language models”. If your department prefers simpler wording, option 5 is the safest.

Two practical points:

-   **Ask your supervisor before changing it.** Since the title was registered in Phase I, some departments need approval for a change.
-   **“Detection” is acceptable**, but say clearly in the abstract that you identify **potential** Media Trials from the stance expressed in comments, not proven public belief or harm. That heads off the most likely objection to the title.

#### Files hidden when shared

These are the LLM multimodal stance classifications related papers, which is also related to my research theory or research paper. So please analyze these all these papers and all the data sets, and try to and remember all these papers, and give me a overview of all these papers, like what is paper about, what paper has done, what is paper gaps analysis. So in short, you have to give this all the information in short way. Don't give me details about this paper.

I’ll check each paper against its actual source and put together a short overview with the gaps your work addresses.

The deep research run didn’t start because your account doesn’t have enough usage left right now; it should be available again in under an hour. In the meantime, I’ll check these papers directly.

Searched the web

The deep research run didn’t start because your account was out of usage at that moment. It should be available again in under an hour, if you want a fuller version later. I checked each paper with regular web searches instead. Short overview below, then the corrections your table needs.

### Stance detection with LLMs

**1\. Cruickshank & Ng: Prompting and Fine-Tuning Open-Sourced LLMs for Stance Classification**

-   **About:** using open-source LLMs instead of manually labelled training data for stance. They tested 10 open-source models and 7 prompting schemes; LLMs were competitive with in-domain supervised models but not consistent, and fine-tuning did not necessarily improve performance. [aminer](https://aminer.cn/pub/65123f453fda6d7f06e54ab9/prompting-and-fine-tuning-open-sourced-large-language-models-for-stance-classification)
-   **Gap:** text only, no images, no reply threads, no link to fake/real news.
-   **Use it for:** justifying your zero-shot, no-training choice, and your finding that prompt wording changes results.

**2\. Ng, Cruickshank & Lee: Political Bias in LLM Stance Classification (ICWSM 2025)**

-   **About:** three datasets, seven LLMs and four prompting schemes, finding statistically significant performance differences across politically oriented stance tasks. LLMs also performed worse when the target of a statement was more ambiguous. [aaai](https://ojs.aaai.org/index.php/ICWSM/article/view/35874)[arxiv](https://arxiv.org/abs/2407.17688v2)
-   **Gap:** text only; looks at bias, not misinformation.
-   **Use it for:** explaining why your model struggles when what the comment refers to is unclear (sarcasm, “this”, images).

**3\. Lan et al.: COLA, Collaborative Role-Infused LLM Agents (ICWSM 2024)**

-   **About:** three expert agents (linguistic expert, domain specialist, social media veteran) analyse the text from different angles, then debate and decide. It needs no extra annotated data or training and reached state-of-the-art results on several datasets. [arxiv](https://arxiv.org/pdf/2409.13594)[arxiv](https://arxiv.org/html/2310.10467v2)
-   **Gap:** text only, built on GPT-3.5 (paid API), several LLM calls per comment, so expensive at scale.
-   **Use it for:** a zero-shot LLM stance baseline and future work (multi-step reasoning).

**4\. Ma et al.: Chain of Stance (2024).** Note: the first author is **Ma**, not Li.

-   **About:** models stance detection as a chain of stance-related intermediate assertions. It reached an F1 of 79.84 in the few-shot setting. [arxiv](https://arxiv.org/html/2408.04649v1)[arxiv](https://arxiv.org/abs/2408.04649v1)
-   **Gap:** text only, few-shot, uses target-based stance datasets rather than reply threads.
-   **Use it for:** contrast with your few-shot attempt (RE-V3), which failed.

**5\. Mahmoudi et al.: DyMoAdapt (AAAI-2024 workshop)**

-   **About:** generates topic-specific data with GPT-3 to adapt a model to new topics, but the results did not improve as expected; it also introduces the MGT-VAST dataset. It still fine-tunes an existing model at test time. [arxiv](https://arxiv.org/abs/2405.11637v1)[aitopics](https://aitopics.org/doc/arxivorg:B7EBFA8E)
-   **Gap:** needs fine-tuning, text only, weak results.
-   **Use it for:** an example that synthetic LLM-generated data doesn’t reliably help. It matches your V3 finding.

**6\. Pangtey et al.: LLMs Meet Stance Detection, A Survey (2025)**

-   **About:** a taxonomy of LLM stance methods by learning method (supervised, unsupervised, few-shot, zero-shot) and by data modality (unimodal, multimodal). [arxiv](https://arxiv.org/abs/2505.08464v1)
-   **Use it for:** your main literature-review anchor, and evidence that multimodal stance with LLMs is still an open area.

### Fake news and datasets

**7\. Su, Cardie & Nakov: Adapting Fake News Detection to the Era of LLMs (NAACL 2024 Findings)**

-   **About:** detectors trained only on human-written articles can detect machine-generated fake news, but not the other way round. [arxiv](https://arxiv.org/pdf/2311.04917v1)
-   **Gap:** classifies article veracity only. It doesn’t look at comments or how people react.
-   **Use it for:** a contrast. They ask “is the news fake?”; you ask “does the crowd believe it?”

**8\. Nielsen & McConville: MuMiN dataset (2022)**

-   **About:** 21,565,018 tweets from 26,048 Twitter threads discussing 12,914 fact-checked claims, in 41 languages, with images and replies. [github](https://mumin-dataset.github.io/)
-   **Gap:** no stance labels on replies; the task is claim veracity.
-   **Use it for:** future work, a fact-checked, multilingual source for applying your pipeline beyond Fakeddit.

**9\. Shu et al.: FakeNewsNet (Big Data, 2020)**

-   **About:** two datasets combining news content, social context and spatiotemporal information. The authors argue that a credible user’s comment like “This is fake news” is a strong signal. [psu](https://faculty.ist.psu.edu/szw494/publications/FakeNewsNet.pdf)[arxiv](https://arxiv.org/html/1809.01286)
-   **Gap:** uses user engagement to *detect* fake news, not to measure crowd acceptance; no comment stance labels.
-   **Use it for:** supporting your argument that comments carry useful signal.

### The research gap your thesis fills

Every stance paper above is **text only**, works on single posts or targets rather than reply threads, and never connects stance to whether the news is fake. The fake-news papers and datasets do the opposite: they predict veracity and treat comments only as an input signal. **None of them uses a vision-language model to read image + headline + each comment together, aggregates comment stances per post, and combines that with the fake/real label to identify posts where the crowd supports a false claim.** That combination is your contribution.

### Corrections to your table

-   **#1:** it tested **10 models**, not 6 datasets. It also doesn’t show that zero-shot “beats” fine-tuning, only that fine-tuning doesn’t necessarily help. I couldn’t confirm the ACM TIST venue; cite it as an arXiv preprint unless you find the journal version.
-   **#3:** the correct title is “Stance Detection with Collaborative Role-Infused LLM-Based Agents”, and it’s published at **ICWSM 2024**, not just arXiv.
-   **#4:** the authors are **Ma et al.**
-   **#5:** it was an **AAAI-2024 workshop** paper, and it uses fine-tuning, so it isn’t purely zero-shot.
-   **#7:** published in **NAACL 2024 Findings**.
-   **Rankings** (Q1, CORE A*, impact factors): I didn’t verify any of these. Remove them from the thesis unless you check each one yourself.

Sources:

-   [Fakeddit paper (Nakamura et al., LREC 2020)](https://aclanthology.org/2020.lrec-1.755/), your dataset, which belongs in this related-work section too
-   [RumourEval 2019 overview (Gorrell et al.)](https://aclanthology.org/S19-2147/), your external benchmark

These are the LLM multimodal stance classifications related papers, which is also related to my research theory or research paper. So please analyze these all these papers and all the data sets, and try to and remember all these papers, and give me a overview of all these papers, like what is paper about, what paper has done, what is paper gaps analysis. So in short, you have to give this all the information in short way. Don't give me details about this paper.

I don’t see a new file attached to this message, so I’m assuming it’s the same 9-paper list as before. If you meant to send a different list of multimodal stance papers, please attach it and I’ll cover those. Within this chat I can only use what you send me here, so I can’t open your files or run searches right now. This summary comes from the checks I did earlier.

| # | Paper | About | Gap |
| --- | --- | --- | --- |
| 1 | Cruickshank & Ng, *Prompting and Fine-Tuning Open-Source LLMs for Stance* | Tests 10 open LLMs with 7 prompting schemes. LLMs are competitive but inconsistent, and fine-tuning doesn’t always help. | Text only, no replies, no link to fake/real. |
| 2 | Ng et al., *Political Bias in LLM Stance* (ICWSM 2025) | LLM stance accuracy varies with political leaning and with how ambiguous the target is. | Text only, studies bias rather than misinformation. |
| 3 | Lan et al., *COLA* (ICWSM 2024) | Role-playing LLM agents debate a stance with no training. | Text only, many LLM calls per comment, so costly at scale. |
| 4 | Ma et al., *Chain of Stance* (2024) | Stance as a chain of intermediate assertions, few-shot. | Text only, target-based datasets rather than reply threads. |
| 5 | Mahmoudi et al., *DyMoAdapt* (2024) | LLM-generated data to adapt to unseen topics. | Needs fine-tuning, weak gains, text only. |
| 6 | *LLMs Meet Stance Detection: A Survey* (2025) | Taxonomy of LLM stance methods, including multimodal. | A survey with no experiments. It shows multimodal stance is still open. |
| 7 | Su, Cardie & Nakov, *Fake News Detection in the Era of LLMs* (NAACL 2024 Findings) | Detectors trained on human-written news struggle with machine-generated news. | Predicts article veracity only, ignores crowd reaction. |
| 8 | MuMiN (SIGIR 2022) | 12,914 fact-checked claims, 21.5M tweets, images, replies, 41 languages. | No stance labels on replies. |
| 9 | FakeNewsNet (Big Data, 2020) | News content, social context and timing data from PolitiFact and GossipCop. | Uses comments to detect fakes, with no per-comment stance labels. |

**What’s missing across all nine:**

-   Almost all of them are text only, and none reads the image together with the headline and each comment.
-   The stance papers never connect stance to whether the news is fake.
-   The fake-news papers only use comments as a signal, without measuring crowd acceptance.
-   None of them aggregates comment stance per post and combines it with the authenticity label to flag fake posts the crowd supports.

That combination is your contribution. Zero-shot, multimodal, comment-level stance with post-level Media Trial identification is not covered by these papers.

**One weakness in this list:** it’s thin on genuinely multimodal stance work, which is exactly your angle. Beyond your own Fakeddit and RumourEval references, look for papers on multimodal stance detection. From memory, “Multimodal Stance Detection: New Datasets and Model” (Liang et al., 2024) and the MultiClimate dataset are relevant, but **I haven’t verified either**, so check the titles, authors and venues before citing them.

**Before citing any of these:**

-   Use the corrections I gave earlier: Chain of Stance is Ma et al., COLA is ICWSM 2024, DyMoAdapt was an AAAI 2024 workshop paper, and Su et al. was NAACL 2024 Findings.
-   Remove the Q1 and CORE ranking claims unless you verify them yourself.

To make these stick for your next chats, I can write this as a one-page “related work” note for you to save in your Project files. Do you want that?