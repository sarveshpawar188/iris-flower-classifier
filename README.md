# Iris Flower Classifier

A beginner-friendly machine learning project that classifies Iris flowers using their sepal and petal measurements.

## Project goal

This project explores the built-in Iris dataset from scikit-learn and compares three approaches:

1. **Baseline** – always predicts the most common class in the training data.
2. **K-Nearest Neighbours (KNN)** – predicts a class using the five closest training examples.
3. **Decision Tree** – learns decision rules from the training data.

## Files

- `iris_flower_classifier.ipynb` – complete notebook with data exploration, visualisation, model training, evaluation, and conclusion.

## How to run

1. Download `iris_flower_classifier.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the notebook.
4. Select **Runtime → Run all**.
5. Check the accuracy table and confusion matrices in the output.

The notebook uses scikit-learn, pandas, and matplotlib. These libraries are already available in Google Colab.

## Dataset

The Iris dataset contains 150 flower samples from three species:
- Setosa
- Versicolor
- Virginica

Each sample has four measurements:
- Sepal length
- Sepal width
- Petal length
- Petal width

## Experiment setup

- Train/test split: 80% training and 20% testing
- `random_state=42` for a repeatable split
- `stratify=y` keeps the species proportions similar in both sets
- KNN uses `n_neighbors=5`
- Decision Tree uses `random_state=42`

## Results

Run the notebook to generate the results table using the actual predictions from the test set. The notebook calculates and displays the baseline, KNN, and Decision Tree accuracy, along with confusion matrices for both trained models.

| Model | Test accuracy |
|---|---:|
| Baseline | Generated when notebook runs |
| K-Nearest Neighbours | Generated when notebook runs |
| Decision Tree | Generated when notebook runs |

## Conclusion

The baseline provides a simple reference because it ignores the flower measurements and always predicts the most common training class. KNN and Decision Tree use the measurements to learn patterns. After running the notebook, compare their test accuracies and confusion matrices. Choose the model with the stronger test performance, and use the confusion matrix to check which species it misclassifies.

## Tools used

- Python
- Google Colab / Jupyter Notebook
- pandas
- matplotlib
- scikit-learn

## Author

Add your name here before publishing the repository.
