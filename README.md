# NewsChecker

NewsChecker trains a TensorFlow model to classify news headlines as `REAL` or
`FAKE` using the `news.csv` dataset and pretrained GloVe word embeddings.

## Setup

1. Create and activate a Python virtual environment.
2. Install the required packages:

   ```bash
   pip install numpy pandas scikit-learn tensorflow
   ```

3. Download [GloVe 6B](https://nlp.stanford.edu/data/glove.6B.zip).
4. Extract `glove.6B.50d.txt` into the project directory beside `main.py`.
5. Run the program:

   ```bash
   python main.py
   ```

The pretrained embedding files are intentionally excluded from Git because
they exceed GitHub's normal file-size limit.

## Important limitation

The model learns language patterns found in articles labeled `REAL` and
`FAKE`. It does not independently verify claims against external evidence, so
its output should not be treated as a factual determination.
