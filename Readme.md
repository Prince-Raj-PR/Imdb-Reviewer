🎬 IMDB Movie Review Sentiment Analysis

A Deep Learning project that classifies movie reviews as Positive or Negative using a Recurrent Neural Network (RNN) built with TensorFlow/Keras.

---

📌 Project Overview

This project uses the IMDB dataset to train a sentiment analysis model. The model learns patterns in text reviews and predicts whether the sentiment expressed is positive or negative.

---

🚀 Features

- 📊 Uses IMDB dataset (50,000 reviews)
- 🧠 Deep Learning model (Embedding + RNN/LSTM)
- ⚡ EarlyStopping to prevent overfitting
- 🧹 Text preprocessing and padding
- 💾 Model saving for deployment
- 🌐 Can be integrated with Streamlit UI

---

🛠️ Tech Stack

- Python 🐍
- TensorFlow / Keras
- NumPy
- Matplotlib (optional for visualization)

---

📂 Project Structure

├── train.py                  # Model training script
├── simple_rnn_imdb.h5       # Saved trained model
├── app.py                   # Streamlit app (optional)
├── requirements.txt         # Dependencies
└── README.md                # Project documentation

---

📥 Installation

1. Clone the repository

git clone https://github.com/your-username/imdb-sentiment-analysis.git
cd imdb-sentiment-analysis

2. Install dependencies

pip install -r requirements.txt

---

▶️ How to Run

Train the Model

python train.py

Run Streamlit App (if added)

streamlit run app.py

---

🧠 Model Architecture

Embedding Layer (10000, 128)
        ↓
SimpleRNN / LSTM (128 units)
        ↓
Dense Layer (Sigmoid)

---

📊 Dataset Details

- Source: IMDB Dataset (Keras)
- 25,000 training samples
- 25,000 testing samples
- Binary classification (positive / negative)

---

⚙️ Preprocessing Steps

- Convert words to integer indices
- Pad sequences to fixed length (500)
- Handle unknown words
- Normalize input format

---

📈 Training Details

- Loss Function: Binary Crossentropy
- Optimizer: Adam
- Batch Size: 32
- Epochs: 10
- Validation Split: 20%
- Callback: EarlyStopping

---

📊 Sample Output

Review: "This movie was absolutely amazing!"
Prediction: Positive 😊
Confidence: 0.92

---

🔥 Future Improvements

- Replace SimpleRNN with LSTM/GRU
- Use Bidirectional layers
- Integrate BERT for higher accuracy
- Add attention mechanism
- Deploy using Streamlit / FastAPI

---

📌 Key Learnings

- Text preprocessing techniques
- Sequence padding
- Word embeddings
- RNN vs LSTM performance
- Model evaluation and tuning

---

🤝 Contributing

Contributions are welcome!
Feel free to fork the repo and submit a pull request.

---

⭐ Support

If you like this project, give it a ⭐ on GitHub!