# airport-message-triage-center
AI-powered airport passenger message classification and urgency prioritization using pretrained NLP models and Gradio.
✈️ Airport Message Triage Center

An AI-powered airport passenger message classification and triage system designed to help airport teams identify, categorize, and prioritize passenger requests based on their content and urgency.

Overview

Airport Message Triage Center uses Natural Language Processing (NLP) and pretrained Deep Learning models to analyze passenger messages, identify their categories and sentiment, and support urgency-based prioritization.

The system aims to help airport customer service and operations teams organize incoming messages and identify cases requiring attention.

Key Features

	•	Message Classification: Classifies messages into 8 categories: Medical, Security, Delay, Baggage, Immigration, Wayfinding, Facilities, and Praise.
	•	Sentiment Analysis: Identifies positive, neutral, and negative sentiment.
	•	Urgency Scoring: Assigns an urgency score from 0 to 100.
	•	Department Assignment: Identifies the relevant department for each message.
	•	Flight Number Extraction: Extracts flight numbers when available.
	•	Arabic Reply Drafting: Generates suggested Arabic responses for human review.
	•	Inbox Management: Organizes multiple messages based on urgency.

AI Models

1. mDeBERTa-v3-base-mnli-xnli

	•	Task: Zero-Shot Text Classification.
	•	Architecture: Multilingual Transformer.
	•	Purpose: Classifies passenger messages into predefined airport-related categories without task-specific fine-tuning.

Model: https://huggingface.co/MoritzLaurer/mDeBERTa-v3-base-mnli-xnli

2. Arabic CamelBERT Sentiment

	•	Task: Text Classification.
	•	Architecture: BERT-based Transformer.
	•	Purpose: Analyzes Arabic text sentiment and identifies positive, neutral, and negative expressions.

Model: https://huggingface.co/CAMeL-Lab/bert-base-arabic-camelbert-da-sentiment

Both models are pretrained models from Hugging Face. No model training or fine-tuning was performed.

Technical Concepts

	•	Artificial Intelligence (AI)
	•	Deep Learning
	•	Natural Language Processing (NLP)
	•	Transformer-based Neural Networks
	•	Zero-Shot Learning
	•	Multilingual Text Classification
	•	Arabic Sentiment Analysis
	•	Pretrained Language Models

Technology Stack

	•	Language: Python
	•	AI Framework: Hugging Face Transformers
	•	Deep Learning: PyTorch
	•	Interface: Gradio
	•	Development Environment: Google Colab
	•	Data Processing: Pandas

How It Works

	1.	The user submits a passenger message.
	2.	The classification model identifies the message category.
	3.	The sentiment model analyzes its emotional tone.
	4.	The system calculates an urgency score based on its implemented logic.
	5.	The message is assigned to a relevant department.
	6.	The interface displays the analysis and suggested response.

Testing & Evaluation

The system was evaluated using 15 custom passenger messages, including 7 challenging test cases.

Testing focused on classification performance, urgency prioritization, and the system’s ability to handle ambiguous, complex, and multilingual messages.

The results also highlighted limitations in handling sarcasm, mixed-intent messages, and overlapping categories.

Limitations & Responsible Use

	•	Predictions may be incorrect, especially for ambiguous or sarcastic messages.
	•	Urgency scores are system-generated estimates, not verified emergency assessments.
	•	Human review is required before taking operational action.
	•	The application is intended as a decision-support tool, not a replacement for airport emergency services or human staff.

How to Run

	1.	Open the notebook in Google Colab.
	2.	Install the required dependencies.
	3.	Load the pretrained models.
	4.	Run the notebook cells.
	5.	Launch and interact with the Gradio interface.

Author

Shahad Al-Shaibani

Deep Learning Mini-Project | 2026
