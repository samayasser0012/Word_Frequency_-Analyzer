# Word Frequency Analyzer

An end-to-end Natural Language Processing (NLP) and data visualization pipeline built in Python to extract, clean, analyze, and visualize word frequencies from large text corpora (such as WikiText-103) as well as custom user-provided texts and files.

## Academic Information

* **Institution:** Suez Canal University — Faculty of Computers and Information
* **Department:** Computer Science / Artificial Intelligence (Fourth Year)
* **Course:** Advanced Machine Learning (First Semester, 2026/2027)
* **Supervised By:** Dr. Mohamed Mead
* **Assistant Lecturer:** Youssef Mahmoud
* **Team Members:**
  * مريم عبد العال علي (Mariam Abdel Aal Ali)
  * سما ياسر يوسف عبد الرازق (Sama Yasser Youssef Abdel Razek)

---

## Table of Contents

- [Project Overview](#project-overview)
- [Features & Pipeline Phases](#features--pipeline-phases)
- [Tech Stack](#tech-stack)
- [Installation & Setup](#installation--setup)
- [Key Findings & Evaluation](#key-findings--evaluation)
- [Generated Outputs](#generated-outputs)

---

## Project Overview

The **Word Frequency Analyzer** processes raw text datasets to uncover meaningful linguistic patterns. By combining regex-based tokenization, NLTK stopword filtering, statistical frequency analysis, and interactive `ipywidgets` controls, the tool allows users to inspect both raw and cleaned word distributions at scale.

---

## Features & Pipeline Phases

The project is structured into six distinct phases:

### Phase 1: Data Loading
* Streams the **WikiText-103** dataset (`Salesforce/wikitext`, `wikitext-103-raw-v1`) using the Hugging Face `datasets` library.
* Extracts **50,000 non-empty text records** totaling **4,248,254 raw words** (averaging ~84.97 words per record).
* Exports the initial sample to `wikitext_103_sample.csv`.

### Phase 2: Text Preprocessing
* Converts text to lowercase and normalizes typographic apostrophes (`\u2019`).
* Tokenizes words using regular expressions (`r"[^\W\d_]+(?:'[^\W\d_]+)*"`) while stripping punctuation and numbers.
* Filters out common English stopwords using `nltk.corpus.stopwords`.
* Reduces the corpus from **3,497,161** tokenized words to **2,020,441** meaningful words (removing **42.23%** of tokens as stopwords) and saves the result to `wikitext_103_processed.csv`.

### Phase 3: Word Frequency Analysis
* Computes token counts before and after stopword removal using Python's `collections.Counter`.
* Compares the top 10 most frequent words pre-filtering (`the`, `of`, `and`, `in`, `to`, etc.) versus post-filtering (`first`, `one`, `also`, `two`, `new`, etc.).
* Generates comparative bar charts with `matplotlib` and exports full frequency tables to `original_frequency.csv` and `filtered_frequency.csv`.

### Phase 4: Word Cloud & Distribution Visualization
* Generates a high-resolution (`1200x600`) word cloud highlighting the top 100 filtered terms (`wordcloud.png`).
* Plots a 50-bin frequency histogram illustrating the Zipfian/long-tail distribution of the 91,466 unique filtered words.

### Phase 5: Interactive Interface
* Provides a Google Colab / Jupyter Notebook GUI built with `ipywidgets`.
* **Input Modes:** Analyze directly typed/pasted text or upload/select `.txt` and `.csv` files (with automatic column selection for CSVs).
* **Custom Controls:** Toggle stopword removal, adjust the top-$N$ word slider ($5$ to $50$), and look up exact counts for specific target keywords.
* **Improved Regex:** Uses word boundaries (`\b`) to prevent ordinal numbers (e.g., `19th`) from splitting into fragments like `th`.

### Phase 6: Model & Regex Evaluation
* Evaluates tokenization and filtering accuracy against a hand-labeled ground-truth test set (`TEST_SET`) using standard classification metrics:
  * **Accuracy:** $\frac{TP + TN}{TP + TN + FP + FN}$
  * **Precision:** $\frac{TP}{TP + FP}$
  * **Recall:** $\frac{TP}{TP + FN}$

---

## Tech Stack

* **Language:** Python 3
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:**
  * `datasets` (Hugging Face dataset streaming)
  * `pandas` (Data manipulation and CSV export)
  * `nltk` (Stopword corpus)
  * `re` & `collections` (Regex tokenization and `Counter`)
  * `matplotlib` & `seaborn` (Bar charts and distribution histograms)
  * `wordcloud` (Word cloud generation)
  * `ipywidgets` (Interactive notebook UI)

---

## Installation & Setup

1. **Clone or download the notebook** to your local environment or upload it to Google Colab.
2. **Install the required dependencies:**
   ```bash
   pip install -q datasets pandas matplotlib seaborn wordcloud nltk ipywidgets
   ```
3. **Run the notebook cells sequentially** from Phase 1 to Phase 6. NLTK stopwords will download automatically on the first run.

---

## Key Findings & Evaluation

### Tokenization & Filtering Performance
Comparing the Phase 2 regex pattern against the refined Phase 5 word-boundary regex on the test benchmark:

| Version | TP | FP | TN | FN | Accuracy | Precision | Recall |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Phase 2 Cleaning** | 56 | 5 | 45 | 2 | 93.52% | 91.80% | 96.55% |
| **Phase 5 Interface** | 56 | 4 | 46 | 2 | **94.44%** | **93.33%** | **96.55%** |

*Error analysis noted that remaining edge cases primarily involve hyphenated words (e.g., `well-known`), abbreviations with periods (e.g., `U.S.`), and modal/adverbial words not included in NLTK's default stopword list (`also`, `would`, `could`, `may`).*

---

## Generated Outputs

Running the full pipeline produces the following artifacts:
* `wikitext_103_sample.csv` — Raw 50,000-record sample extracted from WikiText-103.
* `wikitext_103_processed.csv` — Dataset containing cleaned tokens, filtered tokens, and per-record word counts.
* `original_frequency.csv` — Full word frequency table prior to stopword removal.
* `filtered_frequency.csv` — Full word frequency table after stopword removal.
* `wordcloud.png` — Visual representation of the top 100 most frequent meaningful words.
* `word_frequency.csv` — Dynamic frequency export generated by the Phase 5 interactive widget.
