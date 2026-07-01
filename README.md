# arXiv RAG Research Assistant (n8n)

A local, fully self-hosted Retrieval-Augmented Generation (RAG) pipeline built in n8n that turns recent arXiv papers into a searchable AI research
assistant. Ask it a question in plain English, and it retrieves the most relevant papers from a vector store and answers using their actual content- 
with source titles and links.

Built from scratch to learn n8n, and apply AI-automation concepts (embeddings, vector search, LLM agents) end to end. Runs entirely on free tools.

# what it does?

The assistant embeds your question, searches a vector store of arXiv abstracts by semantic meaning, retrieves the closest matches, and hands them to
a Gemini Flash model, which writes an answer citing each paper's title and URL, instead of hallucinating from the model's own training data.

# How it works

The project is split into two n8n workflows that share the same vector store and embedding model — the standard RAG pattern of separating ingestion from querying.

## Workflow A — Ingestion (arxiv-ingest)

Fetches recent papers and loads them into the vector store:

Manual Trigger — starts the run
HTTP Request — pulls the 25 most recent papers from the arXiv API (returned as Atom XML)
XML — converts the XML response into clean JSON
Split Out — splits the feed into one item per paper
Edit Fields — keeps only title, abstract, url, published
Simple Vector Store (Insert) — embeds each abstract with Google Gemini embeddings and stores it, with title/url/published attached as metadata for citations

<img width="1312" height="481" alt="image" src="https://github.com/user-attachments/assets/54f149eb-8d5b-4bb8-9cab-c13bc96405c4" />

## Workflow B — Agent (arxiv-agent)

The conversational layer that answers questions:
Chat Trigger — a chat window to ask questions
AI Agent — orchestrates retrieval + answering, instructed to always search before answering and to cite sources
Google Gemini Chat Model — the LLM that writes the final answer (Gemini Flash)
Simple Vector Store (Retrieve, as tool) — searches the same store, using the same Gemini embedding model as ingestion so the vectors line up

<img width="1153" height="449" alt="image" src="https://github.com/user-attachments/assets/948d5d1b-ceb8-4fe8-bf37-46a16528f81c" />

**Tech stack**
n8n (self-hosted Community Edition, via Docker) — visual workflow / orchestration
Google Gemini — embeddings (gemini-embedding-001) + chat model (Gemini Flash)
Simple Vector Store — in-memory semantic search
arXiv API — data source

**What I learned**:
What I learned
1. The RAG pattern in practice: separating ingestion from querying, and why the embedding model must match on both sides
2. Embeddings and vector search, epresenting text meaning as vectors and retrieving by semantic similarity
3. Building and wiring an LLM agent with tools (it's actually easier than i thought ngl)
4. Working with real-world API data (parsing arXiv's Atom XML into usable fields)


Everything here runs locally and on free tiers — no paid infrastructure.

