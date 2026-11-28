We will treat Fakeddit as the foundational dataset of our FYDP research, and I want to establish its role carefully before we move into further dataset engineering.

There is an important distinction in our research: we are not using Fakeddit simply as a fake-news classification dataset. We are leveraging its multimodal post structure, authenticity labels, and associated Reddit discussion threads to investigate crowd stance and potential Online Media Trials.

Fakeddit Multimodal Benchmark Dataset

Fakeddit: A New Multimodal Benchmark Dataset for Fine-grained Fake News Detection

Nakamura et al. · LREC 2020

* Original research: https://arxiv.org/abs/1911.03854
* Full HTML paper: https://arxiv.org/html/1911.03854v2
* Official website: https://fakeddit.netlify.app/
* GitHub: https://github.com/entitize/Fakeddit
* Drive link of Data : https://drive.google.com/drive/folders/1jU7qgDqU1je9Y0PMKJ\_f31yXRo5uWGFm



2. Why Fakeddit is suitable for our research
The most important characteristic is its multimodal structure.
Component	Research purpose
Post ID (id)	Unique post identification
Headline (clean\_title)	Textual claim representation
Image (image\_url)	Visual claim representation
Authenticity (2\_way\_label)	Distant-supervision ground truth
Comments (comments.tsv)	Public reaction and discourse
Submission ID	Cross-file alignment





Our dataset uses:

* 2\_way\_label = 1 → Fake
* 2\_way\_label = 0 → Real




One important methodological distinction: the subreddit-level distant-supervision labels are inherited benchmark annotations, not independent fact-checking of every post.

3. How we transform Fakeddit into our research dataset
Our established data engineering pipeline
4. Original Fakeddit files

   multimodal\_train.tsv + comments.tsv

5. Robust data ingestion

   Streaming Pandas parser, usecols, lineterminator='\\n', quoting=csv.QUOTE\_NONE, and on\_bad\_lines='skip'.

6. Post-comment alignment

   Match id with submission\_id, aggregate body comments, and filter posts with at least 10 comments.

7. Master dataset

   67,886 initial events, reduced to 67,739 after sanitation.

8. Stratified sampling

   10,000 posts: 5,000 Fake and 5,000 Real, using random\_state=42.

9. Dynamic visual replacement

   Replace dead image URLs from the reserve pool to preserve the balanced sample.

10. VLM evaluation dataset

    100 posts, 50 Fake and 50 Real, with a maximum of 25 comments per post.

11. The most important conceptual distinction
Our research pipeline has three different information sources:



Post content

Headline + image

What is being claimed?



Crowd reaction

User comments

How are people responding?



Authenticity ground truth

Fakeddit 2\_way\_label

Is the post labeled Fake or Real by the benchmark?



These three components allow us to investigate something different from conventional fake-news detection:

Does the crowd predominantly support a fabricated claim?

That is the foundation of our Online Media Trial quantification framework.

5. Where I want to take our dataset discussion next
Before writing more code, I suggest we examine the original Fakeddit dataset itself at the research-paper level.

There are several important questions worth investigating:

1. Distant supervision validity: Exactly how Fakeddit generated its labels from subreddit communities, and what limitations this introduces.
2. Dataset composition: The original one-million-plus records, label distributions, modalities, and dataset versions.
3. Comment provenance: Whether the associated comments.tsv represents a complete, representative, or potentially biased sample of Reddit discussions.
4. Sampling bias: Whether our minimum-10-comment filter and balanced 10,000-post selection introduce engagement or class-selection bias.
5. Research reproducibility: Whether our extracted 100-post evaluation sample can support defensible conclusions about crowd susceptibility.

