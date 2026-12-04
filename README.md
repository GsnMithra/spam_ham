<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="Spam/Ham: SMS spam detection with TF-IDF features and Naive Bayes." src=".github/readme/hero-light.svg">
</picture>

SMS spam detection with scikit-learn on the SMS Spam Collection dataset (`spam.csv`).

## What the notebook does

- Cleans the data and labels messages as spam (1) or ham (0).
- Draws word clouds for spam and ham messages.
- Turns messages into TF-IDF features and splits the data 70/30.
- Compares Gaussian, Multinomial and Bernoulli Naive Bayes and logistic regression in pipelines.
- Evaluates the chosen model, Bernoulli Naive Bayes, with a confusion matrix, a classification report and a ROC curve, then classifies new messages.

## Run

```bash
pip install pandas numpy scikit-learn seaborn matplotlib wordcloud jupyter
jupyter notebook spamham.ipynb
```

## License

MIT
