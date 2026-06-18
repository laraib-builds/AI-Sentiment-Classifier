##🧠 Sentiment Classification using Ollama (Phi-3)

This is a simple Python project that uses Ollama’s Phi-3 model to classify text sentiment as Positive, Negative, or Neutral using prompt engineering.

##🚀 Requirements
Python 3.8+
Ollama installed → https://ollama.com
Phi-3 model

##Install model:

ollama pull phi3

##Install dependency:

pip install ollama
##▶️ How to Run
python app.py
##🧪 What It Does

The script:

Sends a prompt with few-shot examples to Phi-3
Classifies input text sentiment
Tests multiple English + Roman Urdu sentences
##📌 Output Example
Text: This is the best app I've ever used
Sentiment: Positive
##🧠 Key Idea

Uses prompt engineering (few-shot learning) instead of training a model.
