# Stock Market Sentiment Analysis using Generative AI

## Project Overview

**Stock Market Sentiment Analysis using Generative AI** is an NLP and Machine Learning case study designed to analyze the sentiment expressed in **financial news** and classify it into three categories: **Negative, Neutral, and Positive**. The project explores how advanced text embedding techniques can convert unstructured financial news into meaningful numerical representations that can be used for automated sentiment classification.

The primary focus of the project is to compare **traditional Word2Vec embeddings** with modern **Sentence Transformer embeddings** and evaluate their effectiveness when combined with different classification models.

## Objective

The main objective is to develop an effective financial news sentiment classification system and identify the embedding-model combination that provides the best predictive performance. The project evaluates multiple approaches using **Accuracy, Precision, Recall, F1-Score, and Confusion Matrix** to understand the strengths and limitations of each model.

## Methodology

The project follows a structured Natural Language Processing workflow, beginning with financial news text processing and embedding generation. The sentiment labels are mapped into three classes:

* **-1 → Negative**
* **0 → Neutral**
* **1 → Positive**

The dataset is divided into **80% training and 20% testing data** using a fixed random state for consistent evaluation.

Two major text representation approaches are investigated:

### Word2Vec Embeddings

**Word2Vec** is used to generate word-level semantic representations. The resulting embeddings are combined with:

* Random Forest Classifier
* Neural Network Classifier

This approach provides a traditional baseline for understanding sentiment from financial text.

### Sentence Transformer Embeddings

Modern contextual embeddings are generated using:

* **BAAI/bge-base-en-v1.5**
* **all-MiniLM-L6-v2**

These sentence-level embeddings capture contextual and semantic relationships within financial news more effectively than simple word-level representations.

Each embedding approach is evaluated using both:

* **Random Forest**
* **Neural Network**

This results in six different model combinations for comparative analysis.

## Model Development

The Random Forest models are trained directly on the generated embeddings. Neural Network models are built using **TensorFlow/Keras**, consisting of dense layers with **ReLU activation**, dropout regularization, and a **Softmax output layer** for three-class classification.

The Neural Network models use the **Adam optimizer**, sparse categorical cross-entropy loss, **20 epochs**, and a batch size of **32**.

Confusion matrices and classification metrics are generated for both training and testing datasets to evaluate model performance and identify potential generalization issues.

## Model Performance & Final Selection

Six model combinations are compared across Accuracy, Precision, Recall, and F1-Score.

The analysis demonstrates that **contextual Sentence Transformer embeddings generally provide stronger semantic representations than traditional Word2Vec embeddings**.

Among the evaluated approaches, the **Sentence Transformer + Neural Network using all-MiniLM-L6-v2 embeddings** achieved the highest reported **test accuracy of 0.557 and F1-score of 0.551**.

At the same time, the **Sentence Transformer + Random Forest** approach provides a strong alternative by offering a balance between predictive performance and computational simplicity.

## Key Insights

* Contextual embeddings are more effective at capturing the semantic meaning of financial news than traditional Word2Vec representations.
* Sentence Transformer embeddings consistently provide stronger representations for financial sentiment classification.
* Neural Networks can learn complex patterns from contextual embeddings and provide competitive classification performance.
* Random Forest offers a simpler and computationally efficient alternative.
* Sentiment analysis can provide an additional information layer for broader financial analytics and stock market prediction systems.

## Business & Financial Applications

The developed sentiment analysis approach can be used to monitor financial news, identify market sentiment trends, support investment research, and generate sentiment-based signals. Financial sentiment scores can also be integrated with **stock price prediction and broader market forecasting models** to enrich data-driven decision-making.

## Project Outcome

This case study demonstrates the practical application of **Natural Language Processing, Word2Vec, Sentence Transformers, Generative AI concepts, Machine Learning, and Deep Learning** to financial text analytics. It provides a comparative understanding of traditional and contextual embeddings while demonstrating how sentiment information extracted from financial news can contribute to more comprehensive stock market analysis.

## Technologies Used

**Python | Pandas | NumPy | Matplotlib | Seaborn | Scikit-learn | Gensim | Word2Vec | TensorFlow | Keras | Sentence Transformers | BAAI/bge-base-en-v1.5 | all-MiniLM-L6-v2 | Jupyter Notebook**

**Project Focus:** Financial NLP | Sentiment Analysis | Generative AI | Word Embeddings | Sentence Transformers | Machine Learning | Deep Learning | Financial News Analytics | Stock Market Analysis
