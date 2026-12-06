# Deep Learning and Chatbot Projects

## Projects

### 1. Intent-based chatbot (`Chatbot.py`)
A Streamlit chatbot that classifies user messages into intents (greeting, goodbye, thanks, and so on) and replies with a matching response.

- Text features: TF-IDF (`scikit-learn`)
- Classifier: logistic regression
- Tokenization: NLTK

```bash
pip install streamlit nltk scikit-learn
streamlit run Chatbot.py
```

### 2. Run Ollama in Google Colab (`run_ollama_in_colab.ipynb`)
Notebook that installs [Ollama](https://ollama.ai) inside a Colab runtime, opens a terminal with `colab-xterm`, and pulls a model such as Mistral so you can try local LLMs on Colab's hardware.

## Tech stack

Python · Streamlit · NLTK · scikit-learn · Ollama · Google Colab

## License

[MIT](LICENSE)
