# PR 5 — Sentiment Analysis with RNN, LSTM and GRU
## Objective

Build and compare recurrent neural network models to classify IMDB movie reviews as **positive** or **negative**.

## Dataset

- **Name:** IMDB Dataset of 50K Movie Reviews
- **Source:** [Kaggle — IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- **File required:** `IMDB Dataset.csv`
- **Task:** Binary sentiment classification

Place `IMDB Dataset.csv` in the notebook's working folder before running the notebook.

## Topics Covered

- Text cleaning and preprocessing
- Tokenisation and sequence padding
- ANN baseline model
- SimpleRNN
- Backpropagation Through Time (BPTT)
- Vanishing and exploding gradients
- LSTM networks and their gates
- GRU networks and their gates
- RNN, LSTM and GRU comparison
- Sentiment prediction on new reviews

## Tools and Libraries

- Python 3
- TensorFlow / Keras
- NumPy
- pandas
- scikit-learn
- Matplotlib
- seaborn

## How to Run

1. Install the required libraries:
   ```bash
   pip install -r requirements.txt
   ```
2. Download `IMDB Dataset.csv` from the Kaggle link above.
3. Place the CSV file in the notebook's working folder.
4. Open `DL_PR5_No_Theory_No_Step.ipynb` in Jupyter Notebook or Google Colab.
5. Run the notebook cells from top to bottom.
6. Review the model evaluation metrics, plots and comparison results.

## Main Notebook

`DL_PR5_No_Theory_No_Step.ipynb`

## Expected Outputs

- Cleaned and tokenised text data
- ANN baseline results
- SimpleRNN, LSTM and GRU model summaries
- Training and validation plots
- Model evaluation metrics and confusion matrices
- Model comparison table
- Sentiment prediction function

