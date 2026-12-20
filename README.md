# Word Embedding Evaluation

An NLP coursework project comparing five pretrained word embeddings on 20 analogies. All models rank against the same 269,720 lowercased candidates in the original run. The arithmetic analogy uses cosine similarity to `b − a + c`; the three 300-dimensional models are also compared against a nearest-neighbor baseline using `c` alone. Both methods exclude the three input words.

## Original saved results

| Model | Capitals Top-1 / Top-5 | Plurals Top-1 / Top-5 |
|---|---:|---:|
| Word2Vec 300d | 80% / 90% | 60% / 70% |
| GloVe 50d | 80% / 80% | 50% / 80% |
| GloVe 100d | 80% / 90% | 80% / 80% |
| GloVe 300d | 80% / 90% | 90% / 90% |
| fastText 300d | 90% / 90% | 70% / 80% |

There are 10 questions per category, so one answer moves a score by 10 percentage points. These scores describe this small question set, not a general ranking of embedding methods. See [all saved accuracy figures, including baselines](results/saved_accuracy.csv). These are historical results extracted from the original notebook, not new measurements from the refactor.

The original [GloVe t-SNE plot](results/tsne_glove_300d.png) and [Word2Vec t-SNE plot](results/tsne_word2vec_300d.png) visualize the same 18 words. Each projection is fitted separately; within-group cosine similarity is calculated in the original 300-dimensional space, not from plot coordinates.

## Run it

1. Use a Python 3.13 notebook environment (the original report recorded Python 3.13.18).
2. From the project folder, install the original environment pins with `python -m pip install -r requirements.txt` (or upload the requirements file into Colab and run `%pip install -r requirements.txt` in a setup cell).
3. Open `word_embedding_evaluation.ipynb` and run all cells. The first run needs internet, disk space, and several GB of memory. Gensim caches model downloads. The notebook uses one model at a time over two passes to avoid retaining all five in memory.
4. Fresh per-question predictions, accuracy summaries, and plots are written to `generated/`.

The review build was smoke-tested using synthetic vectors; the five full pretrained models were not rerun. No embeddings, assignment report, or model weights are distributed in this package.

## Pretrained model sources

Model downloads are supplied by [Gensim Data](https://github.com/piskvorky/gensim-data): Google News Word2Vec 300d, Wikipedia/Gigaword GloVe 50d, 100d and 300d, and Wiki News fastText subwords 300d. The source models retain their respective terms.
