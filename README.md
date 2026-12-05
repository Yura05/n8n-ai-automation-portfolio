# n8n-ai-automation-portfolio
n8n AI automations: RAG sales agent (Supabase, hybrid search, memory), catalog sync, lead routing

# AI Sales Assistant for an Online Swimwear Store (n8n + RAG)

A RAG-based chat agent that consults customers using the real product catalog: it searches by meaning, respects budget, and never invents products or prices.

## Business problem
An online swimwear store gets dozens of repetitive questions a day:
"Do you have goggles under 500 UAH?", "Which fins fit a beginner?".
Managers answer manually, customers wait, and evening and weekend
requests are lost. A plain chatbot is not an option: it invents
products and prices that do not exist.

## Result
- 24/7 sales assistant that answers only from the real catalog
  (300 products, no invented items or prices)
- Respects the customer's budget: shows only what fits, or honestly
  says "nothing in your budget" and offers the closest options
- Gentle cross-sell (goggles → cap, fins → paddles)
- Price change for one product = 1 AI request instead of 300
- ~5x fewer tokens per answer (19.6k → 3.6k) thanks to hybrid search
- Remembers the conversation across restarts (Postgres memory)

## Architecture
| Workflow | What it does |
|---|---|
| `rag-agent/RAG — agent Supabase.json` | Chat agent: hybrid search (vector similarity + SQL filters by price and category), guardrails in the system prompt, Postgres chat memory |
| `rag-agent/Catalog ingestion (full load).json` | Loads the full catalog from Google Sheets, creates Gemini embeddings, stores them in Supabase (pgvector) |
| `rag-agent/Update product by SKU.json` | Incremental update: deletes one product by SKU (parameterized query) and re-inserts its fresh data |

## Tech stack
n8n (self-hosted, Docker on WSL) · Supabase (Postgres + pgvector) · Google Gemini (chat + embeddings) · Google Sheets · SQL

## Screenshots
_Coming soon._
