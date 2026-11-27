# NLP Week 2: Text Representations and Word Embeddings

Solved notebooks for the Week 2 assignments. Every notebook contains the code, its saved outputs, and short written notes and answers.

## Contents

| # | Notebook | What it covers |
|---|---|---|
| 1 | [`01_NLP_Week2_Lab_SOLVED.ipynb`](01_NLP_Week2_Lab_SOLVED.ipynb) | Lab: bag of words, TF-IDF, n-grams and a bigram language model, NER and POS tagging (spaCy, NLTK, regex), Word2Vec, FastText and GloVe, with reflection answers |
| 2 | [`02_Word2Vec_FastText_GloVe_Tasks_SOLVED.ipynb`](02_Word2Vec_FastText_GloVe_Tasks_SOLVED.ipynb) | Task 1: Word2Vec vs FastText on word-pair similarity, nearest words and unseen words (with a 10-seed robustness check). Task 2: ranking word pairs with pretrained GloVe, plus analogy tests |
| 3 | [`03_Embedding_Challenge_SOLVED.ipynb`](03_Embedding_Challenge_SOLVED.ipynb) | Talent-matching challenge: TF-IDF vs Word2Vec vs GloVe vs FastText, adversarial tests, ambiguous candidates, explainability, and a final recommendation |

## Setup

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m spacy download en_core_web_md
jupyter notebook
```

Then open a notebook and choose *Run All*.

## Downloads on the first run

* **Notebook 1 and 2:** NLTK data (a few small packages) and `glove-wiki-gigaword-100` via `gensim` (about 130 MB).
* **Notebook 3:** `glove-wiki-gigaword-100`, `word2vec-google-news-300` (about 1.6 GB) and `fasttext-wiki-news-subwords-300` (about 1 GB) via `gensim`, plus the `text8` sample for the small experiment in Phase 3b. Everything is cached in `~/gensim-data`, so later runs are fast. Allow a few minutes the first time (notebook 3 also trains two small models, about 2 minutes).

No model files are stored in this repository.

## Notes on the results

* Numbers from trained models (Word2Vec/FastText on the tiny lab corpus, the Phase 3b models) can differ slightly between machines and library versions. The written answers describe what the outputs show, not exact digits.
* Notebook 3: the pretrained FastText file loaded there contains whole-word vectors only, so its subword (typo-handling) behaviour is demonstrated with small models trained locally in Phase 3b, and the notebook says so.
* The Phase 1 "human benchmark" in notebook 3 is our own judgement; edit it and re-run to see the scores update.

## Environment used to produce the saved outputs

Python 3, gensim 4.4, scikit-learn 1.9, spaCy 3.8, NLTK 3.10, pandas 3.0, numpy 2.5, matplotlib 3.11.
