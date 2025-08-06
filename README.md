# AmazonBot Chatbot
A Flask-based chatbot that provides information about the Amazon Jungle, built with Python, NLTK, and scikit-learn. It uses a JSON file to define 38 intents covering topics like biodiversity, tourism, and conservation.

## Setup
1. Install dependencies: `pip install flask nltk scikit-learn`
2. Run `nltk.download('punkt')` in Python.
3. Place `amazon_jungle_chatbot.json` in the project root and `index.html` in a `templates/` folder.
4. Run the app: `python app.py`
5. Access at `http://localhost:5000`.

## Files
- `app.py`: Flask backend with NLP-based intent matching.
- `amazon_jungle_chatbot.json`: Intent data for Amazon Jungle queries.
- `templates/index.html`: Web interface for user interaction.