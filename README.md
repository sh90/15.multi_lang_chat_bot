## 1. Why are we building this project?

Because real-time multilingual communication is a real-world problem (business, travel, global teamwork).

It ties together fundamental NLP concepts (tokenization, translation, streaming) and builds a tangible end product

## 2. Why start with tokenization?

Tokenization is the first step in all NLP pipelines.

Models like GPT don’t see sentences as words, but as tokens (numbers).


## 3. Why use Google Translate first (before GPT)?

It’s fast, simple, and familiar.

Helps us see a baseline translation (dictionary-style).

Sets up a contrast with GPT’s context-aware translation, which is richer.

## 4.Why use GPT-4o-mini when Google Translate already works?

Google Translate: word/phrase mapping, not context-aware.

GPT: considers context, tone, and intent → “You” in formal Spanish = usted; in casual = tú.

Shows power of LLMs beyond traditional translation.

## 5.Why auto-detect language instead of selecting it manually?

Real chats don’t have dropdowns for language → the system should figure it out.

Makes app more realistic and user-friendly.

Let us see: different tokenizers → different outputs (English vs Chinese).
