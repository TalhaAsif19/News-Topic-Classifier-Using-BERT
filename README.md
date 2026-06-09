# DHC-ID 696
# News-Topic-Classifier-Using-BERT
BERT based News Topic Classification on AG News with Hugging Face Transformers, evaluation metrics, and Gradio deployment.
# News Topic Classifier Using BERT

A Transformer-based NLP project that fine-tunes **BERT (bert-base-uncased)** on the **Smaller AG News Dataset** from Hugging Face to classify news text into four categories:

- World
- Sports
- Business
- Sci/Tech

The project includes dataset exploration, preprocessing, tokenization, BERT fine-tuning, model evaluation, and a Gradio web application for real-time news classification.

---

## Dataset

**Dataset Source**

- Hugging Face: HuyAugie/Smaller_AG_News_Dataset

**Dataset Statistics**

| Split | Samples |
|---------|---------:|
| Train | 5,900 |
| Test | 4,000 |
| Total | 9,900 |

### Classes

| Label | Category |
|---------|---------|
| 0 | World |
| 1 | Sports |
| 2 | Business |
| 3 | Sci/Tech |

### Text Analysis

The dataset contains short news articles/snippets rather than single-line headlines.

| Statistic | Value |
|-----------|---------:|
| Mean Length | 237 Characters |
| Median Length | 232 Characters |
| Minimum Length | 100 Characters |
| Maximum Length | 852 Characters |

---

## Project Workflow

1. Load Dataset from Hugging Face
2. Explore Dataset Structure
3. Perform Basic Text Preprocessing
4. Tokenize Text Using BERT Tokenizer
5. Fine-Tune BERT (bert-base-uncased)
6. Evaluate Model Performance
7. Generate Classification Report
8. Generate Confusion Matrix
9. Deploy Model Using Gradio

---

## Preprocessing

Only light preprocessing was applied because BERT uses its own tokenizer.

- Removed extra white spaces
- Handled empty text values
- Preserved punctuation and word structure
- Tokenized using BERT tokenizer
- Applied padding and truncation
- Maximum sequence length: 128

---

## Model

### Base Model

- bert-base-uncased

### Architecture

- Transformer-based Encoder Model
- Sequence Classification Head
- 4 Output Classes

### Model Size

| Metric | Value |
|---------|---------:|
| Parameters | 109,485,316 |
| Model Size | 109.49 Million Parameters |

---

## Training Configuration

| Parameter | Value |
|------------|---------|
| Learning Rate | 2e-5 |
| Batch Size | 16 |
| Epochs | 3 |
| Weight Decay | 0.01 |
| Evaluation Strategy | Epoch |
| Optimizer | AdamW (Hugging Face Default) |

---

## Results

### Evaluation Metrics

| Metric | Score |
|---------|---------:|
| Accuracy | 90.80% |
| Precision | 90.90% |
| Recall | 90.80% |
| F1-Score | 90.81% |

### Loss Analysis

| Metric | Value |
|---------|---------:|
| Training Loss | 0.042 |
| Validation Loss | 0.333 |

The model achieved strong classification performance with over 90% accuracy and F1-score on the test dataset.

---

## Classification Report

![Classification Report](images/classification_report.png)

---

## Confusion Matrix

![Confusion Matrix](images/confusion_matrix.png)

---

## Gradio Deployment

A Gradio web application was developed to allow users to classify news text in real time.

### Application Features

- User-friendly interface
- Real-time predictions
- Supports all four topic categories
- Powered by fine-tuned BERT

### Gradio Interface

![Gradio Interface](images/gradio_home.png)

---

## Sample Predictions

### World

![World Prediction](images/world_prediction.png)

---

### Sports

![Sports Prediction](images/sports_prediction.png)

---

### Business

![Business Prediction](images/business_prediction.png)

---

### Sci/Tech

![SciTech Prediction](images/scitech_prediction.png)

---

## Technologies Used

- Python
- Hugging Face Transformers
- Hugging Face Datasets
- PyTorch
- Scikit-learn
- Pandas
- NumPy
- Gradio
- Google Colab

---
