# MCP Lab – OpenAI Proxy Integration

This project demonstrates how to use the OpenAI API through the Metropolia proxy.

## Screenshot

![Chat Screenshot](/Screenshot.png)


## Proxy Used

OPENAI_PROXY_URL=https://media2.edu.metropolia.fi/openapi/v1

## Technologies

- Node.js
- Express
- OpenAI SDK
- dotenv

## Installation

1. Clone repository
2. Run:

npm install

3. Create .env file based on .env.example

4. Start server:

npm start

## API Endpoint

POST http://localhost:3000/chat

Body:

{
  "message": "Hello AI"
}

## Example Response

{
  "reply": "Hello! How can I help you?"
}

## Purpose

This lab demonstrates:

- Using OpenAI API
- Proxy configuration
- Environment variables
- Backend AI integration