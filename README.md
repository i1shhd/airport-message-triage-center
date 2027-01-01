# airport-message-triage-center
AI-powered airport passenger message classification and urgency prioritization using pretrained NLP models and Gradio.

✈️ Airport Message Triage Center

An AI-powered application that classifies airport passenger messages, analyzes sentiment, and prioritizes them based on urgency.

Overview

The system helps airport customer service and operations teams organize passenger messages and identify cases that may require immediate attention.

Key Features

* 8 Categories: Medical, Security, Delay, Baggage, Immigration, Wayfinding, Facilities, and Praise.
* Sentiment Analysis: Identifies positive, neutral, and negative sentiment.
* Urgency Scoring: Assigns a score from 0 to 100.
* Department Assignment: Identifies the responsible department.
* Flight Number Extraction: Detects flight numbers from messages.
* Arabic Reply Drafting: Generates suggested replies for human review.
* Inbox Management: Sorts multiple messages by urgency.

Models

* mDeBERTa-v3-base-mnli-xnli — Zero-shot classification.
* Arabic CamelBERT Sentiment — Sentiment analysis.

Both models are pretrained. No model training or fine-tuning was performed.

Tech Stack

Python · Hugging Face Transformers · Gradio · PyTorch · Pandas · Google Colab

Run the Project

Open the notebook in Google Colab, run all cells, and interact with the Gradio interface.

Limitations

The system is a decision-support tool, not an emergency response system. Predictions may be incorrect and must be reviewed by human staff.

Author

Shahad Hussain Al-Shaibani
