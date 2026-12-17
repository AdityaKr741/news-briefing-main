# AI-Powered News Briefing System

A Python-based Generative AI application that fetches recent news, summarizes it using Google Gemini and LangChain, and delivers category-wise news briefings via email.

## Features

- Fetches up to 35 news articles across 7 categories using NewsAPI.
- Generates concise news summaries using Gemini 2.5 Flash and LangChain.
- Automates email delivery using SMTP with TLS encryption.
- Uses a modular Python architecture and environment-based credential management.

## Tech Stack

Python, LangChain, Google Gemini 2.5 Flash, NewsAPI, REST API, SMTP, python-dotenv.

## Setup and Run

```bash
git clone https://github.com/AdityaKr741/news-briefing-main.git
cd news-briefing-main
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```env
NEWS_API_KEY=your_newsapi_key
GOOGLE_API_KEY=your_gemini_api_key
EMAIL_SENDER=your_email@gmail.com
EMAIL_PASSWORD=your_email_app_password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
RECIPIENT_EMAIL=recipient@example.com
```

Keep the `.env` file private and do not commit it to GitHub.

Run the application:

```bash
python main.py
```

## Workflow

NewsAPI → Data Preprocessing → LangChain + Gemini → News Summary → Email Delivery
