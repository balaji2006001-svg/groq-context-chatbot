# groq-context-chatbot
# Context-Aware Groq Chatbot

A chatbot built in Google Colab using the Groq API. It remembers the
conversation and trims the oldest messages when the history grows
past a token limit (context window management).

## Features
- Remembers earlier messages, so follow-up questions work
- Context trimming with a token budget (MAX_CONTEXT_TOKENS)
- Type `reset` to clear memory and `exit` to quit

## How to run
1. Open the notebook in Google Colab.
2. Get a free API key from https://console.groq.com/keys
3. In Colab, open Secrets (key icon) and add GROQ_API_KEY with your key.
4. Turn on Notebook access, then run all cells.
