# Generative AI

## Course Summary

This course was completed as part of the Master’s Degree in Artificial Intelligence program. The linked projects explore generative AI systems through fine-tuning and reward shaping for a letter-counting reasoning task, a retrieval-augmented NASA mission chat system, and a multimodal moderation workflow for customer-support training. They emphasize grounding, evaluation, prompt and retrieval design, LLM-backed application interfaces, and safeguards for generated text and image-aware interactions.

## Completed Projects

| Project | Repository | Description |
|---|---|---|
| Project 1 | [Repository](https://github.com/gour6380/LetterCountingReasoner) | Fine-tunes an LLM on structured letter-counting reasoning. |
| Project 2 | [Repository](https://github.com/gour6380/RAG-chat-bot) | Answers NASA mission questions with retrieval-augmented generation. |
| Project 3 | [Repository](https://github.com/gour6380/AcmeMultimodalModeration) | Moderates text and image-aware customer-support training interactions. |

### Project Details

#### Project 1: Letter Counting Reasoner

**High-level goal:** Improve a model’s reliability on a narrow procedural reasoning task by fine-tuning it to spell words, count target letters, and return a structured final answer.

**Technologies used:** Python, Jupyter Notebook, Qwen2.5-3B-Instruct, LoRA, GRPO, synthetic 401-example dataset, XML-style response formatting, five reward functions

**Scope:** The notebook generates examples from 62 curated words, defines reward functions for numbering, spelling, counting, XML format, and final correctness, then fine-tunes the model with LoRA and GRPO. It compares pretrained and adapted model behavior on the same letter-counting prompts and saves the adapted model artifacts for reuse.

#### Project 2: NASA RAG Chat System

**High-level goal:** Create a grounded RAG chat system for Apollo 11 and Apollo 13 mission documents with retrieval-aware prompting, conversation support, and response-quality evaluation.

**Technologies used:** Python 3.8+, Streamlit, ChromaDB, OpenAI API, RAGAS, tiktoken, semantic vector search, query classification, health monitoring, batch evaluation

**Scope:** The repository indexes 16,901 document chunks, combines distance and term-overlap relevance scoring, manages retrieved context and conversation history, and exposes an interactive Streamlit chat interface. It also includes batch evaluation over a test dataset with faithfulness, answer relevancy, source attribution, and technical-accuracy metrics, plus system health checks and recovery logic.

#### Project 3: ACME Multimodal Moderation

**High-level goal:** Build a moderation gate for customer-service training that reviews text, images, audio, and video before trainee messages reach a simulated customer.

**Technologies used:** Python 3.12+, FastAPI, Gradio, Pydantic AI, Pydantic Evals, Google Gemini, Arize Phoenix, OpenTelemetry, python-dotenv, uv

**Scope:** The repository defines structured moderation outputs and specialized agents for text, image, audio, and video checks, with FastAPI endpoints and a Gradio interface that blocks or forwards trainee content. It includes Phoenix tracing, unit tests, and Pydantic Evals for validating moderation behavior across supported modalities.

## Certificate

![Certificate](../../certificates/images/generative-ai.png)
