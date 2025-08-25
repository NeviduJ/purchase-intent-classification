# Purchase Intent Classification

## Overview
This repository demonstrates a comprehensive NLP workflow for purchase intent classification using real-world tweet data. It covers data analysis, cleaning, model development, and evaluation with both traditional and modern deep learning approaches.

## Repository Structure
- **Solution_20200878_2017824.ipynb**: Main notebook with all tasks and solutions.
- **Task_1&2.ipynb**, **Task_3.ipynb**, **Task_4.ipynb**, **Task1.ipynb**: Supplementary notebooks for individual tasks.
- **Purchase_Intent_Dataset/**: Contains the dataset (`Purchase_Intent.csv`) and documentation.
- **Written_Reflection.doc/pdf**: Reflections on the NLP process and methodologies.

## Task Explanations

### Task 1: Dataset Analysis
- Explores the dataset, including class distribution and language detection.
- Identifies challenges such as inconsistent class labels and presence of non-English tweets.
- Presents key statistics: number of samples, word and sentence counts, and class breakdown.

### Task 2: Data Cleaning & Preparation
- Removes duplicates and non-English tweets.
- Applies text preprocessing: lowercasing, tokenization, lemmatization.
- Filters short texts and finalizes the dataset for modeling.
- Reports updated statistics: document count, word count, unique words, and class distribution.

### Task 3: Baseline Model
- Implements a Naive Bayes classifier using TF-IDF features.
- Reports accuracy, precision, recall, and F1-score for each class.
- Interprets baseline results for management.

### Task 4: Deep Learning Models
- Explores three architectures: Feed-Forward Neural Network, 1D CNN, and LSTM.
- Justifies model choices and compares their performance.
- Presents detailed metrics and discusses strengths of each approach.

### Task 5: Transformer Models
- Implements an encoder-only transformer (BERT) for classification.
- Fine-tunes the model and compares its results to previous models.
- BERT achieves the highest accuracy among all tested models.

### Task 6: Large Language Models (Zero/Few-Shot)
- Evaluates three pretrained LLMs (Bart, GPT-2, Bloom) in zero-shot and few-shot settings.
- Uses prompt engineering and few-shot examples for classification.
- Compares LLM performance to fine-tuned models; notes that LLMs underperform compared to BERT and deep learning models, but Bloom shows some promise.

## How to Use
1. Clone the repository:
   ```bash
   git clone <https://github.com/NeviduJ/purchase-intent-classification>
   ```
2. Open the main notebook (`Solution_20200878_2017824.ipynb`) to review the full workflow and results.
3. Use the dataset in `Purchase_Intent_Dataset` for your own experiments.
