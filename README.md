# Digital Twin

A chatbot that acts as me on a website. Visitors can ask about my background, skills and experience, and it answers using my LinkedIn profile and a short personal summary as context.

I built this while learning how to give an LLM real tools instead of just letting it chat.

## Demo



https://github.com/user-attachments/assets/73876ba4-ab12-4b75-8d29-9011d7e0e5d7



## What it does

- Answers questions about my career in a professional but friendly tone
- Says clearly that it is an AI if someone asks
- If a visitor shares their email, it saves it and sends me a push notification
- If it can't answer a question, it records that question and notifies me, so I know what to add next
- Runs as a simple chat page using Gradio

## How it works

1. The notebook reads my LinkedIn PDF and a `summary.txt` file and builds a system prompt from them.
2. The model (OpenAI API) can call two tools:
   - `record_user_details` for visitors who want to get in touch
   - `record_unknown_question` for questions it couldn't answer
3. Each tool sends a notification to my phone through [Pushover](https://pushover.net/).
4. The chat loop keeps running until the model stops asking for tools, then returns the final answer.

## Tech used

Python, OpenAI API (function calling), Gradio, Pushover, pypdf
