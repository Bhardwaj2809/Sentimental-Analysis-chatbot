# Sentiment Analysis Chatbot

A Streamlit chatbot that analyzes the sentiment of user-entered text with a Hugging Face Transformers sentiment analysis pipeline and responds with a positive, negative, or neutral message.

## Features

- Real-time sentiment classification
- Positive, negative, and neutral response branches
- Confidence score for positive or negative model results
- Chat history stored in the Streamlit session
- Cached model loading for faster reuse

## Technologies

- Python
- Streamlit
- Hugging Face Transformers
- PyTorch

## Setup

Create a virtual environment, install dependencies, and start the app:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

## Usage

1. Enter a message in the text field.
2. Submit the chat form.
3. The app sends the text to the Transformers sentiment pipeline.
4. It displays the original message and a sentiment-based chatbot reply.

The app uses the default model selected by `pipeline("sentiment-analysis")`. The first run may download model files and requires network access.

## Project Structure

- `app.py` - Streamlit interface and sentiment pipeline
- `requirements.txt` - Python dependencies
- `frontend/` and `template/` - Additional HTML prototype folders

## Limitations

- The chatbot uses general sentiment classification and does not maintain a conversational language model.
- Chat history lasts only for the active Streamlit session.
- Replies are rule-based templates selected from the model label.