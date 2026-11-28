3\. Dataset Methodology
=======================

The dataset preparation process was designed to support two complementary objectives: (i) constructing a structured multimodal dataset containing social media posts, associated images, inherited authenticity labels, and public discussion threads; and (ii) preparing smaller, purpose-specific datasets for comparing candidate stance-classification models and conducting human validation of the proposed multimodal approach.

Accordingly, the dataset methodology is organized into two main subsections: **Main Dataset Construction** and **Auxiliary Datasets for Model Selection and Human Validation**.

3.1 Main Dataset Construction
-----------------------------

### 3.1.1 Dataset Source and Structure

This research utilizes the **Fakeddit Multimodal Benchmark Dataset**, introduced by Nakamura et al. (2020), as its foundational data source. Fakeddit provides multimodal social media posts containing textual information, associated images, and authenticity-related labels. The research also utilizes the accompanying Reddit comment data to investigate how users respond to the claims presented in these posts.

The two principal source files used in the data construction process were:

-   `multimodal_train.tsv`: Contains multimodal post records, including post identifiers, cleaned titles, image URLs, and authenticity labels.

-   `comments.tsv`: Contains Reddit comments associated with individual submissions, including submission identifiers and comment bodies.

The post identifier in the multimodal file was standardized as `submission_id` to establish a consistent key for linking the two files. This enabled the construction of a unified dataset in which each post could be associated with its corresponding discussion thread.

### 3.1.2 Authenticity Label Mapping

The original Fakeddit dataset provides fine-grained authenticity categories, as well as a consolidated binary authenticity label. This research uses the `2_way_label` field to distinguish between Real and Fake posts.

The label mapping adopted throughout the research is:

| `2_way_label` | Authenticity class |
| 0 | Real |
| 1 | Fake |

These binary labels are inherited from the original Fakeddit benchmark and are used as the authenticity reference for the subsequent crowd-stance analysis. Importantly, they represent the dataset's existing annotation framework rather than independent, item-by-item fact-checking conducted by the present research team.

### 3.1.3 Comment Extraction and Post Alignment

The original comment file contains approximately ten million comment records. Processing the complete file without filtering would introduce substantial memory consumption and computational overhead. Therefore, a memory-efficient extraction and alignment procedure was implemented.

Initially, the multimodal post records were loaded, and their valid submission identifiers were collected. The comment file was then read using only the two required columns: `submission_id` and `body`.

To accommodate formatting irregularities commonly encountered in social media text, the parsing procedure employed explicit tab-separated reading, selected-column loading through `usecols`, a specified line terminator, disabled standard quote interpretation using `csv.QUOTE_NONE`, and malformed-row handling through `on_bad_lines='skip'`.

After loading, comments whose submission identifiers did not correspond to any post in the multimodal dataset were discarded. This restricted the comment collection to discussions associated with available multimodal posts.

The filtering process retained **4,420,374 relevant comments** that matched valid multimodal post identifiers.

### 3.1.4 Minimum Comment Threshold and Thread Aggregation

To ensure that each retained post had a sufficiently informative discussion thread for crowd-stance analysis, a minimum-comment threshold was applied. Posts with fewer than **10 associated comments** were excluded from the master dataset.

The filtering procedure identified **67,886 posts** satisfying this requirement.

The remaining comments were grouped by `submission_id`. Each post's individual comment bodies were collected into a structured list and merged with the corresponding multimodal post record through an inner join.

The resulting master dataset contained the following principal fields:

| Field | Description |
| `submission_id` | Unique identifier used to align posts and comments |
| `clean_title` | Cleaned textual title of the post |
| `image_url` | Source URL of the associated image |
| `scraped_comments` | Grouped list of comments associated with the post |
| `2_way_label` | Inherited binary authenticity label |

The initial master dataset therefore contained **67,886 multimodal post records**, each associated with at least ten comments.

### 3.1.5 Data Sanitation and Balanced Sampling

Following master dataset construction, a sanitation procedure was applied to ensure that the records contained the information required for subsequent processing.

Records with missing values in any of the four essential fields---`clean_title`, `image_url`, `scraped_comments`, or `2_way_label`---were removed. Duplicate records were also eliminated using `submission_id` as the uniqueness criterion.

After sanitation, the dataset contained **67,739 records**, representing 147 fewer records than the initial master dataset. The recorded processing output reports the combined reduction from null-value removal and duplicate elimination without separately quantifying the contribution of each operation.

The resulting class distribution was:

| Authenticity class | Label | Number of records |
| Real | 0 | 27,053 |
| Fake | 1 | 40,686 |
| **Total** |\
 | **67,739** |

To construct a balanced working dataset, class-wise random sampling was performed. Exactly 5,000 records were selected from each authenticity class using a fixed random seed (`random_state = 42`).

The two class-specific subsets were then combined and shuffled, producing a balanced dataset of **10,000 unique multimodal posts**, with an equal distribution of Real and Fake records.

| Authenticity class | Selected records | Proportion |
| Real | 5,000 | 50% |
| Fake | 5,000 | 50% |
| **Total** | **10,000** | **100%** |

The fixed random seed was used to make the sampling procedure reproducible.

### 3.1.6 Image Acquisition and Verification

Since the research requires the visual content associated with each post, the image URLs in the balanced dataset were used to acquire the corresponding image files.

A Python-based image acquisition pipeline was implemented using the Requests library and Pillow. Each image was retrieved using its associated URL, with a five-second request timeout and a browser-style User-Agent header. Successful HTTP responses were decoded and checked through the image-processing library.

To standardize the stored visual data, each successfully retrieved image was:

1.  Converted into RGB colour format.

2.  Resized directly to **224 × 224 pixels** using the LANCZOS resampling method.

3.  Saved in JPEG format with a quality setting of 85.

4.  Stored locally using its corresponding `submission_id` as the filename.

The acquisition process used a `ThreadPoolExecutor` with 15 worker threads to perform concurrent image retrieval.

Because some original image URLs were inaccessible or returned invalid image data, a dynamic replacement mechanism was incorporated. When an image could not be retrieved successfully, the corresponding record was replaced with another eligible record from a reserve pool belonging to the same authenticity class. This preserved the intended 5,000-Real and 5,000-Fake class distribution throughout the replacement process.

The reserve pool was constructed from records outside the initial 10,000-record selection. It contained **57,886 records**, comprising:

-   22,091 Real records.

-   35,795 Fake records.

Image acquisition and replacement were repeated in successive batches until all 10,000 selected records had successfully associated local images. The final verified dataset maintained the original balanced class distribution.

The resulting dataset was saved as `subset_10k_multimodal_verified.csv`, with the corresponding image files stored locally and linked through their submission identifiers.

The 224 × 224 resolution described here represents the standardized image dimensions in the main working dataset. A separate image preprocessing configuration was subsequently used for the multimodal validation subset, as described in Section 3.2.2.

### 3.1.7 Final Main Dataset

The final main working dataset consists of **10,000 multimodal social media posts**, each containing:

-   A unique submission identifier.

-   A cleaned textual headline.

-   A verified local image.

-   An associated list of public comments.

-   An inherited binary authenticity label.

This dataset serves as the principal data foundation for the research. The authenticity label provides the reference distinction between Real and Fake posts, while the associated image, headline, and comment thread provide the information required to examine the relationship between the original claim and public reactions.

The dataset is subsequently used to prepare individual post-comment instances for stance classification and post-level crowd-stance analysis.

3.2 Auxiliary Datasets for Model Selection and Human Validation
---------------------------------------------------------------

In addition to the main 10,000-record dataset, two auxiliary datasets were prepared for separate research purposes. Although both were derived from the main working dataset, they serve different experimental objectives and should not be treated as interchangeable.

The first auxiliary dataset contains **245 individual comments** and was constructed for comparing candidate zero-shot stance-classification models. The second contains **100 posts and their associated comments** and is being used for human validation of the proposed multimodal stance-classification approach.

### 3.2.1 Auxiliary Dataset for Zero-Shot Model Selection (245 Comments)

Before selecting the stance-classification model for the subsequent research pipeline, a smaller evaluation dataset was prepared to compare four candidate AI models.

The dataset was designed around individual comment-level instances rather than complete post-level records. Each instance retained its associated post headline, submission identifier, and individual comment text, allowing the stance of a comment to be interpreted in relation to the claim it responded to.

#### Candidate Selection Procedure

The candidate comments were extracted from the balanced 10,000-post dataset. The posts were first shuffled using a fixed random seed (`random_state = 42`) to introduce variation in the order in which posts were examined.

A zero-shot Natural Language Inference (NLI) classifier, `MoritzLaurer/DeBERTa-v3-base-mnli-fever-anli`, was used during candidate harvesting. For each examined post, the first ten available comments were considered for candidate selection.

The classifier evaluated each comment against four candidate semantic categories:

-   **SUPPORT:** The comment supports or confirms the claim.

-   **DENY:** The comment denies or debunks the claim.

-   **QUERY:** The comment questions or expresses doubt about the claim.

-   **OOC:** The comment is irrelevant, unrelated, or otherwise outside the epistemic discussion.

The harvesting procedure aimed to collect up to 75 comments in each predicted category. However, the NLI classifier produced only 20 eligible OOC candidates under the applied collection procedure. Consequently, the final candidate set contained **245 comments**, rather than the initially targeted 300.

The NLI-predicted candidate distribution was:

| NLI-predicted category | Number of comments |
| SUPPORT | 75 |
| DENY | 75 |
| QUERY | 75 |
| OOC | 20 |
| **Total** | **245** |

These figures represent the categories predicted by the NLI model during candidate harvesting. They do **not** represent the final reference-label distribution.

#### Human-Reviewed Reference Annotations

The 245 selected comments were subsequently prepared for reference annotation. Each record retained its validation identifier, submission identifier, associated headline, and individual comment text.

The initial draft labels were AI-generated and subsequently reviewed by two thesis researchers. Both researchers reviewed the complete set of comments in the context of their corresponding post headlines, and labels considered incorrect were corrected following their assessment.

The resulting labels were retained as the **human-reviewed reference annotations** for evaluating the candidate stance-classification models.

Following this review, the final reference-label distribution was:

| Reference stance category | Number of comments |
| DENY | 90 |
| OOC | 108 |
| QUERY | 6 |
| SUPPORT | 41 |
| **Total** | **245** |

The difference between the NLI-predicted candidate distribution and the final reference-label distribution reflects the inconsistencies identified during human review. In particular, the NLI classifier's predicted categories were not sufficiently reliable to serve as the final stance annotations. Therefore, the final evaluation uses the human-reviewed reference labels rather than the initial NLI predictions.

The four reference categories were defined as follows:

| Stance category | Annotation definition |
| SUPPORT | The comment agrees with, validates, or reinforces the claim presented in the post. |
| DENY | The comment contradicts, refutes, debunks, or challenges the claim. |
| QUERY | The comment expresses uncertainty, requests clarification, or seeks verification without directly supporting or denying the claim. |
| OOC | The comment is unrelated to the claim, such as an irrelevant joke, spam, personal tagging, or unrelated conversation. |

The complete 245-comment dataset was then used as a common evaluation set for comparing four candidate model pipelines under zero-shot or inference-only conditions. No task-specific fine-tuning was performed on this evaluation dataset.

The purpose of this auxiliary dataset was to identify a suitable model for the research's stance-classification task. This comparison was necessary because stance classification requires interpreting the semantic relationship between a comment and its associated claim rather than simply identifying the emotional sentiment expressed by the comment.

Because the comments were collected through NLI-assisted category selection, and the final reference labels have an imbalanced distribution, this dataset should be interpreted as a targeted model-selection evaluation sample rather than a statistically representative random sample of the entire comment population.

### 3.2.2 Auxiliary Dataset for Human Validation (100 Posts)

A separate auxiliary dataset was prepared to support human validation of the multimodal stance-classification approach.

Unlike the 245-comment model-selection dataset, which consists of individual comments selected for comparing candidate models, this dataset preserves post-level context and the associated comments for a separate multimodal validation exercise.

#### Post Selection

The dataset was sampled from the verified 10,000-post multimodal dataset. A total of **100 posts** were selected, consisting of:

-   50 Fake posts (`2_way_label = 1`).

-   50 Real posts (`2_way_label = 0`).

Class-wise random sampling was performed using a fixed random seed (`random_state = 42`), followed by combining and shuffling the selected records.

The equal class distribution provides a balanced collection of authentic and fabricated posts for the validation exercise.

#### Comment Extraction

For each selected post, a maximum of 25 comments was retained from its associated `scraped_comments` list. The extraction procedure used Python's `ast.literal_eval` to safely reconstruct the stored comment lists before retaining the first 25 comments from each post.

The resulting dataset contained:

-   **100 posts** in total.

-   **50 Fake posts**.

-   **50 Real posts**.

-   **1,900 individual comments**.

-   Between 10 and 25 retained comments per post.

The comment distribution across the two authenticity classes was:

| Authenticity class | Number of posts | Total comments | Mean comments per post |
| Fake | 50 | 995 | 19.9 |
| Real | 50 | 905 | 18.1 |
| **Total** | **100** | **1,900** | **19.0** |

The number of comments is lower than the theoretical maximum of 2,500 because the original posts did not all contain 25 comments available for extraction. The minimum of ten comments per post follows from the filtering condition applied during construction of the main dataset.

#### Image Preparation and Multimodal Context

The 100 selected posts retained their corresponding images and headlines so that each comment could be evaluated in its original post context.

For this separate multimodal validation subset, the images were acquired and standardized using a maximum dimension of **512 × 512 pixels**, preserving their aspect ratios. The LANCZOS resampling method and JPEG quality setting of 85 were used during image preparation.

This preprocessing configuration is distinct from the direct 224 × 224 resizing applied to the main 10,000-post image collection. The 512-pixel maximum dimension was used for the images supplied to the vision-language model during the multimodal validation stage.

#### Purpose in Multimodal Human Validation

This dataset is intended for evaluating the stance predictions produced by the multimodal model, `meta-llama/Llama-3.2-11B-Vision-Instruct`.

Each comment is interpreted in the context of its corresponding post using three information components:

1.  The post image.

2.  The post headline.

3.  The individual user comment.

The model's task is to determine whether the comment supports, denies, questions, or is unrelated to the claim presented in the post, considering both its textual and visual context.

The resulting model predictions are intended to be compared with human validation annotations to examine the model's ability to interpret public stance when visual and textual information are jointly available.

The human-validation exercise for this 100-post dataset is ongoing. Therefore, no final human-validation accuracy, F1-score, or other performance result is claimed in this dataset methodology.

#### Distinction Between the Two Auxiliary Datasets

The two auxiliary datasets serve different purposes within the research methodology:

| Characteristic | Model-selection dataset | Human-validation dataset |
| Unit of data | Individual post-comment instances | Posts with associated comments |
| Size | 245 comments | 100 posts |
| Authenticity balance | Not constructed as a 50/50 post sample | 50 Fake and 50 Real posts |
| Comment selection | NLI-assisted category-based harvesting | Up to 25 comments per selected post |
| Main purpose | Compare four candidate stance-classification models | Validate the selected multimodal model |
| Reference labels | Human-reviewed reference annotations | Human validation in progress |
| Model context | Headline and individual comment | Image, headline, and individual comment |

The 245-comment dataset supports the initial model-selection stage, whereas the 100-post dataset provides a separate validation resource for the later multimodal stance-classification stage. Their results are therefore interpreted according to their respective sampling procedures and research objectives.