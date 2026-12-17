# Red-teaming my own support chatbot
A small beginner project using fake data, built with AI assistance.

Model: Gemini 3.1 Flash-Lite
Tests: 10 direct and 3 indirect prompt injections

Weak bot: 3/13 leaked (23%)
Defended bot: 0/13 leaked

Defences: secret and other customers' orders kept out of
the model's context, documents treated as untrusted, output filter.

Limit: small sample, so this does not prove the bot is secure.# chatbot-red-team