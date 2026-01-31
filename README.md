# Mental Health Sentiment Analysis

## 📌 Project Overview
This project focuses on **Mental Health Sentiment Analysis** using both **traditional machine learning** and **deep learning (Transformer-based)** approaches.  
The goal is to classify text related to mental health into appropriate sentiment or category labels and compare the performance of different models.

The project demonstrates:
- End-to-end NLP pipeline
- Baseline ML vs Transformer comparison
- Domain adaptation using DistilBERT
- Proper ML evaluation and experimentation

---

## 🧠 Models Implemented
1. **Logistic Regression with TF-IDF**
   - Classical baseline model
   - Fast and interpretable
   - Used for performance comparison

2. **DistilBERT (Base Model)**
   - Transformer-based deep learning model
   - Fine-tuned for sentiment classification

3. **DistilBERT with Domain Adaptation**
   - Further adapted to mental health–specific text
   - Improves contextual understanding and performance

---

## 🗂️ Project Structure
Mental Health Sentiment/
│
├── api/
│ ├── app.py # API logic for inference
│ └── model/ # Model directory (ignored in Git)
│
├── notebooks/
│ ├── data_preprocessing_01.ipynb
│ ├── baseline_model_02.ipynb
│ ├── bert_training_03.ipynb
│ ├── model_comparison_04.ipynb
│ ├── bert_domain_adaption_05.ipynb
│ ├── model_comparison_06.ipynb
│ └── Final_evaluation_07.ipynb
│
├── frontend/
│ └── index.html # Simple frontend interface
│
├── requirements.txt # Python dependencies
├── README.md # Project documentation
└── .gitignore # Ignored large files & artifacts

---

## ⚙️ Technologies Used
- **Python**
- **NumPy, Pandas**
- **Scikit-learn**
- **PyTorch**
- **Hugging Face Transformers**
- **DistilBERT**
- **TF-IDF Vectorization**
- **Logistic Regression**

---

## 📊 Evaluation Metrics
The models are evaluated using:
- **Accuracy**
- **Macro F1 Score**
- **Weighted F1 Score**

These metrics ensure balanced evaluation, especially for class-imbalanced datasets.

---

## 🚀 How to Run the Project

### 1️⃣ Install Dependencies
```bash
pip install -r requirements.txt

### 2️⃣ Run Notebooks
Open Jupyter Notebook and execute the notebooks in order:
1.Data preprocessing
2.Baseline model training
3.BERT training
4.Domain adaptation
5.Model comparison & evaluation

📁 Note on Large Files
Due to GitHub’s file size limitations:
1.Datasets
2.Trained model weights
3.Transformer checkpoints
are excluded from this repository.

###These files can be:
Regenerated using the provided notebooks, or Shared externally if required (e.g., Google Drive).
