# Customer Support Chatbot using Deep Learning

This project implements a **Deep Learning based chatbot for customer support** using **Natural Language Processing (NLP)**. The chatbot is trained on the **Customer Support on Twitter dataset** to understand user queries and generate meaningful responses.

The model is built using a **Sequence-to-Sequence (Seq2Seq) architecture** with **Bidirectional LSTM and an Attention mechanism** implemented using **TensorFlow and Keras**. The attention mechanism helps the model focus on relevant parts of the input sentence, improving response generation for longer conversations.

---

## Dataset

The model is trained using the **Customer Support on Twitter dataset**, which contains real conversations between customers and company support teams.

Dataset link:  
https://www.kaggle.com/thoughtvector/customer-support-on-twitter

---

## Model Architecture

The chatbot uses a **Seq2Seq Encoder–Decoder architecture**.

**Encoder**
- Bidirectional LSTM layers  
- Encodes user input sequences  

**Decoder**
- LSTM layers  
- Generates response sequences  

**Attention Mechanism**
- Allows the decoder to focus on important words from the input sequence  
- Improves handling of long and complex sentences  

Framework used: **TensorFlow / Keras**

---

## Project Workflow

The notebooks should be executed in the following order:

1. **EDA** – Exploratory Data Analysis of the dataset  
2. **Cleaning** – Data cleaning and noise removal  
3. **Preprocessing** – Tokenization, padding, and sequence preparation  
4. **Model and Training** – Building and training the Seq2Seq model with attention  
5. **Error Analysis** – Evaluating model predictions using BLEU score  
6. **Final Notebook** – Final implementation and testing  

---

## Project Structure

```
Chatbot/
│
├── 1. EDA/
│   └── Exploratory Data Analysis.ipynb
│
├── 2. Cleaning/
│   └── Data Cleaning.ipynb
│
├── 3. Preprocessing/
│   └── Data Preprocessing.ipynb
│
├── 4. Models/
│   └── Trained_CS2_Attention_Spell_corrected.ipynb
│
├── 5. Error Analysis/
│   └── EDA on bleu scores spell corrected.ipynb
│
├── 6. Final/
│   ├── Final.ipynb
│   ├── GetModel.py
│   ├── Interference.py
│   ├── Preprocessing.py
│   └── TextCleaning.py
│
└── README.md
```

---

## Technologies Used

- Python  
- TensorFlow  
- Keras  
- Natural Language Processing (NLP)  
- NumPy  
- Pandas  
- Matplotlib  
- Jupyter Notebook  

---

## Evaluation Metrics

The model performance is evaluated using:

- **Categorical Cross-Entropy** – Loss function used during training  
- **BLEU Score** – Measures similarity between generated and actual responses  

---

## Challenges

Some challenges faced during the project include:

- Handling long and complex sentences  
- Managing informal language and slang from Twitter conversations  
- Ensuring meaningful response generation  

---

## Future Improvements

- Improve response quality using **Transformer-based models (BERT / GPT)**  
- Deploy the chatbot using a **web-based interface**  
- Add real-time conversational capabilities  
- Improve handling of multilingual or mixed-language inputs  