# ai-context-rag-chatbot

> Context-engineered AI chatbot and RAG pipeline in TypeScript featuring hybrid search (vector + keyword), token-aware memory management, guardrails, streaming responses, and DuckDB fine-tuning data preparation.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-25%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?style=flat-square&logo=openai&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-node--api-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![RAG](https://img.shields.io/badge/Architecture-Hybrid%20RAG-0EA5E9?style=flat-square)
![LLM](https://img.shields.io/badge/Domain-LLM%20%26%20Context%20Engineering-8B5CF6?style=flat-square)

---

## Overview

**`ai-context-rag-chatbot`** is a hands-on **AI Context Engineering** project built with TypeScript and Node.js. It demonstrates how to design reliable, production-oriented **LLM** and **RAG (Retrieval-Augmented Generation)** workflows — going beyond simple prompt calls to manage context windows, retrieval quality, safety guardrails, and dataset preparation.

### Key Capabilities

- **Hybrid RAG Pipeline**: Combines semantic vector search (`cosineSimilarity`) and lexical keyword scoring (`keywordScore` / `hybridScore`) over chunked documents (`chunkText`).
- **Context Window & Memory Management**: Sliding-window conversation state (`ContextWindow`), persistent message history (`MessageRepository`), token estimation (`estimateTokens`), automatic context compression (`maybeCompress`), history summarization (`summarizeHistory`), and context stitching (`stitchContext`).
- **Input & Output Guardrails**: Pre-flight input filtering for sensitive terms (`validateInput`), response validation (`validateOutput`), safe RAG answering (`safeRagAnswer`), and self-critique loops (`generateWithCritique`).
- **Streaming & Resilience**: Real-time token streaming (`streamResponse`) and retry handling (`withRetry`) with the OpenAI SDK.
- **Fine-Tuning Data Preparation**: Generates structured sentiment review datasets exported to Apache Parquet via `@duckdb/node-api` (`fineTuningData.ts`) and JSONL conversion/validation utilities (`toJsonl`, `validateJsonl`).

---

## Project Structure

```text
.
├── docs/
│   ├── politica-de-ferias.txt        # Sample policy document for RAG ingestion
│   └── politica-de-final-de-ano.txt  # Sample policy document for RAG ingestion
├── src/
│   ├── clients/
│   │   └── openai.ts                 # OpenAI client configuration
│   ├── utils/
│   │   ├── buildRagPrompt.ts         # RAG prompt assembly
│   │   ├── chunkText.ts              # Document chunking
│   │   ├── cosineSimilarity.ts       # Vector similarity calculation
│   │   ├── embed.ts                  # Text embedding generation
│   │   ├── estimateTokens.ts         # Token count estimation
│   │   ├── generateWithCritique.ts   # Self-critique generation loop
│   │   ├── hybridScore.ts            # Vector + keyword hybrid ranking
│   │   ├── ingest.ts                 # Document ingestion helper
│   │   ├── keywordScore.ts           # Lexical keyword scoring
│   │   ├── maybeCompress.ts          # Automatic context compression
│   │   ├── ragAnswer.ts              # Core RAG answer generation
│   │   ├── ragDebug.ts               # RAG retrieval debugging
│   │   ├── safeRagAnswer.ts          # Guardrailed RAG answering
│   │   ├── stitchContext.ts          # Context window assembly
│   │   ├── streamResponse.ts         # Streaming LLM responses
│   │   ├── summarizeHistory.ts       # Conversation history summarization
│   │   ├── toJsonl.ts                # JSONL formatting for fine-tuning
│   │   ├── validateInput.ts          # Input guardrail validation
│   │   ├── validateJsonl.ts          # JSONL dataset validation
│   │   ├── validateOutput.ts         # Output guardrail validation
│   │   └── withRetry.ts              # Retry wrapper for API calls
│   ├── chatbot.ts                    # Interactive CLI chatbot with memory & guardrails
│   ├── contextWindow.ts              # Sliding-window context manager
│   ├── fineTuningData.ts             # Parquet dataset generator using @duckdb/node-api
│   ├── index.ts                      # RAG debug & safe answer entrypoint
│   ├── ingest.ts                     # Document ingestion entrypoint
│   ├── messageRepository.ts          # Conversation history persistence
│   ├── types.ts                      # Shared TypeScript types
│   └── vectorRepository.ts           # Vector store repository
├── .env.example
├── package.json
└── tsconfig.json
```

---

## Prerequisites

- **Node.js** `v25+` (uses native TypeScript execution and top-level `await`)
- **Yarn** (or `npm`)
- **OpenAI API Key**

---

## Getting Started

1. **Install dependencies:**

   ```bash
   yarn install
   ```

2. **Configure environment variables:**

   ```bash
   yarn env:setup
   ```

   Edit `.env.local` (or `.env`) and set your `OPENAI_API_KEY`.

3. **Ingest documents into the vector repository:**

   ```bash
   node --env-file=.env.local src/ingest.ts
   ```

4. **Run the RAG query example:**

   ```bash
   node --env-file=.env.local src/index.ts
   ```

5. **Start the interactive CLI chatbot:**

   ```bash
   node --env-file=.env.local src/chatbot.ts "You are a helpful assistant."
   ```

   You can also pass an optional `windowId` as the second argument to resume a previous conversation session.

6. **Generate the fine-tuning Parquet dataset with DuckDB:**

   ```bash
   node src/fineTuningData.ts
   ```

---

## Tech Stack

- **Language & Runtime**: TypeScript, Node.js (ESM + native `.ts` execution)
- **LLM & Embeddings**: OpenAI SDK (`openai`)
- **Data & Analytics**: DuckDB (`@duckdb/node-api`) for Parquet export

---

## Tags & Keywords

`ai` · `llm` · `rag` · `retrieval-augmented-generation` · `chatbot` · `ai-chatbot` · `context-engineering` · `prompt-engineering` · `hybrid-search` · `vector-search` · `embeddings` · `semantic-search` · `context-window` · `memory-management` · `guardrails` · `fine-tuning` · `streaming` · `openai` · `typescript` · `nodejs` · `duckdb` · `parquet` · `jsonl` · `generative-ai` · `nlp`
