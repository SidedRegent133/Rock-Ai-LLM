# Rock AI

A minimal dark-mode AI chat starter built with HTML, CSS, and vanilla JavaScript for Vercel.

## Deploy

1. Import this repository into Vercel.
2. Deploy with the default settings.
3. The interface will load immediately. Chat replies remain disabled until a model provider is connected.

## Connect an AI provider

Implement the provider call in `api/chat.js`. Keep the provider API key in a Vercel Environment Variable and access it only in the serverless function. Never place private API keys in `app.js`, HTML, or other browser-delivered files.

The frontend sends `{ messages: [{ role, content }] }` to `POST /api/chat` and expects `{ reply: "..." }`.

## Current scope

- Responsive chat interface
- New conversation control and in-session conversation list
- Prompt suggestions
- Vercel serverless API placeholder

Authentication, persistent chat history, rate limiting, and the model integration are not included yet.
