# 🧠 Next Word Prediction using LSTM

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![TensorFlow](https://img.shields.io/badge/TensorFlow-DeepLearning-orange?style=for-the-badge&logo=tensorflow)
![Keras](https://img.shields.io/badge/Keras-LSTM-red?style=for-the-badge&logo=keras)
![Streamlit](https://img.shields.io/badge/Streamlit-Deployed-ff4b4b?style=for-the-badge&logo=streamlit)
![NLP](https://img.shields.io/badge/NLP-Next_Word_Prediction-green?style=for-the-badge)

</div>

---

## ✨ Project Overview

This project uses a **Deep Learning LSTM (Long Short-Term Memory)** network to predict the **next word** in a sequence of text.

The model is trained on **Shakespeare's Hamlet** and learns contextual relationships between words, enabling it to generate meaningful next-word predictions.

Example:

```text
Input:
To be or not to

Prediction:
be
```

---

## 🚀 Live Demo

### 🌐 Streamlit App

[![Open App](https://img.shields.io/badge/Launch-App-success?style=for-the-badge&logo=streamlit)](YOUR_STREAMLIT_LINK)

---

## 🎥 Demo

<p align="center">
<img src="demo.gif" width="900">
</p>

> Replace `demo.gif` with your application demo.

---

# 🏗️ Architecture

```mermaid
flowchart LR

A[Raw Text Dataset] --> B[Tokenizer]
B --> C[Text Sequences]
C --> D[Padding]
D --> E[Embedding Layer]
E --> F[LSTM Layer]
F --> G[Dropout]
G --> H[LSTM Layer]
H --> I[Dense Softmax]
I --> J[Predicted Next Word]
```

---

# 🔥 Model Architecture

```python
Embedding(total_words, 100)

LSTM(150, return_sequences=True)

Dropout(0.2)

LSTM(100)

Dense(total_words, activation='softmax')
```

---

# 📊 Dataset

### Shakespeare Hamlet Dataset

The model is trained using Shakespeare's famous play:

📖 **Hamlet**

Dataset preprocessing includes:

- Text Cleaning
- Lowercase Conversion
- Tokenization
- Sequence Generation
- Padding
- One-Hot Encoding

---

# ⚙️ Workflow

```mermaid
graph TD

A[Raw Text] --> B[Tokenizer]
B --> C[Integer Encoding]
C --> D[N-Gram Sequences]
D --> E[Padding]
E --> F[LSTM Training]
F --> G[Next Word Prediction]
```

---

# 💡 Features

✅ Next Word Prediction

✅ LSTM Based Deep Learning

✅ NLP Text Processing

✅ Shakespeare Dataset Training

✅ Streamlit Web Interface

✅ Real-Time Predictions

✅ Responsive UI

---

# 🛠️ Tech Stack

| Technology | Usage |
|------------|--------|
| Python | Programming Language |
| TensorFlow | Deep Learning |
| Keras | Neural Network API |
| NumPy | Numerical Operations |
| Streamlit | Web Deployment |
| Pickle | Tokenizer Storage |

---

# 📈 Training Performance

| Metric | Value |
|---------|---------|
| Architecture | LSTM |
| Embedding Size | 100 |
| LSTM Units | 150 + 100 |
| Dropout | 0.2 |
| Optimizer | Adam |
| Loss | Categorical Crossentropy |

---

# 🖥️ Installation

Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/Next-Word-Prediction-LSTM.git
```

Move into Project Directory

```bash
cd Next-Word-Prediction-LSTM
```

Install Dependencies

```bash
pip install -r requirements.txt
```

Run Application

```bash
streamlit run app.py
```

---

# 🎯 Example Predictions

| Input Text | Prediction |
|------------|------------|
| To be or not to | be |
| The king is | dead |
| What is the | question |

---

# 📂 Project Structure

```bash
├── app.py
├── next_word_lstm.h5
├── tokenizer.pickle
├── requirements.txt
├── hamlet.txt
├── README.md
```

---

# 🔮 Future Improvements

- Transformer Based Language Model
- GPT Style Text Generation
- Beam Search Decoding
- Top-K Sampling
- Temperature Controlled Predictions
- Larger Training Corpus

---

# 🌟 Why This Project?

This project demonstrates:

✔ Natural Language Processing

✔ Sequence Modeling

✔ Deep Learning

✔ LSTM Networks

✔ Text Generation

✔ Streamlit Deployment

It serves as an excellent beginner-to-intermediate NLP project for understanding how language models learn contextual relationships between words.

---

<div align="center">

### ⭐ If you found this project useful, please consider starring the repository ⭐

</div>
