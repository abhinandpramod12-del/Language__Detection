# Language Detection

A machine learning project that predicts the language of a text sample. It uses a dataset containing text labeled in 17 languages and a scikit-learn pipeline with `CountVectorizer` and a Multinomial Naive Bayes classifier.

## Languages

Arabic, Danish, Dutch, English, French, German, Greek, Hindi, Italian, Kannada, Malayalam, Portuguese, Russian, Spanish, Swedish, Tamil, and Turkish.

## Model performance

The notebook reports about **98.4% accuracy** on its test set. Results may vary if the dataset or train/test split changes.

## Requirements

- Python 3
- pandas
- scikit-learn
- Jupyter Notebook

Install the Python packages with:

```bash
pip install pandas scikit-learn jupyter
