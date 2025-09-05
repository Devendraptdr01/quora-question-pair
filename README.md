# Quora Question Pairs - NLP Project

This project aims to determine whether two given questions are semantically similar. It leverages Natural Language Processing (NLP) techniques and machine learning models to analyze and predict the similarity between question pairs.

## Dataset
The dataset used for this project is from the [Kaggle Quora Question Pairs competition](https://www.kaggle.com/c/quora-question-pairs). It contains pairs of questions along with labels indicating whether the questions are duplicates.

## Features
- **Preprocessing**: 
  - Lowercasing, removing special characters, and handling contractions.
  - Removing HTML tags and stopwords.
- **Feature Engineering**:
  - Token-based features (e.g., common words, total words, word share).
  - Length-based features (e.g., absolute length difference, mean length).
  - Fuzzy matching features using `fuzzywuzzy`.
  - Bag-of-Words (BoW) representation.
- **Dimensionality Reduction**:
  - Used t-SNE for visualizing high-dimensional data in 2D and 3D spaces.
- **Machine Learning Models**:
  - Random Forest Classifier.
  - XGBoost Classifier.


Create and activate a virtual environment:
Install the required dependencies:
Usage
Place the dataset (train.csv) in the data/ directory.
Run the Jupyter Notebook:
Follow the steps in the notebook to preprocess the data, extract features, and train the models.
Results
The project evaluates the performance of the models using metrics like accuracy and confusion matrices.
Visualizations are provided for better understanding of the data and model predictions.
Contributing
Contributions are welcome! Feel free to fork the repository and submit a pull request.

License
This project is licensed under the MIT License.

Acknowledgments
Kaggle Quora Question Pairs for the dataset.
Libraries used: pandas, numpy, scikit-learn, matplotlib, seaborn, nltk, fuzzywuzzy, xgboost, and more.

