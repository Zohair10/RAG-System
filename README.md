# RAG System

A minimal Retrieval-Augmented Generation (RAG) prototype that:
1. Ingests a local PDF (GitHub Git Cheat Sheet) and chunks it.
2. Generates vector embeddings with Google Gemini (text-embedding-004).
3. Stores chunk embeddings in a Pinecone vector index.
4. Rewrites user follow‑up questions into standalone queries.
5. Retrieves top-k relevant chunks from Pinecone.
6. Uses Gemini (gemini-2.0-flash) to answer strictly from retrieved context (grounded QA loop).

---
## Project Structure
```
index.js        # One-time (or on-demand) ingestion + vector indexing pipeline
query.js        # Interactive CLI Q&A leveraging retrieval + Gemini generation
package.json    # Dependencies (ESM modules)
github-git-cheat-sheet.pdf  # Sample source document
.env            # (not committed) API keys & config
.gitignore      # Ignores secrets, build artifacts, node_modules, etc.
```

---
## Implemented Tasks (So Far)
- Initialized Node.js ES Module project.
- Added core RAG dependencies: LangChain (community/core/textsplitters), Google Gemini SDK, Pinecone client, pdf-parse, dotenv, readline-sync.
- Built ingestion pipeline (index.js):
  - Load PDF via PDFLoader.
  - RecursiveCharacterTextSplitter (chunkSize=1000, overlap=200).
  - Generate embeddings using GoogleGenerativeAIEmbeddings (text-embedding-004).
  - Upsert documents into Pinecone via PineconeStore.fromDocuments.
- Built interactive retrieval + answer loop (query.js):
  - Query rewriting function (transformQuery) using chat history + Gemini to produce a fully-qualified standalone query.
  - Embed rewritten query and perform topK (k=5) similarity search against Pinecone index.
  - Construct context string and call Gemini (gemini-2.0-flash) with a constrained system instruction (only answer from context or explicitly say not found).
  - Maintains a simple in-memory History array for query rewriting & conversational continuity.
- Added .gitignore & removed committed .env by amending initial commit before first push (protect secrets early).
- Created initial Git repository, renamed branch master -> main, pushed to GitHub.

---
## Tech Stack
- Runtime: Node.js (ESM)
- Vector Store: Pinecone
- LLM + Embeddings: Google Gemini (text-embedding-004, gemini-2.0-flash)
- Framework Helpers: LangChain (loaders, splitters, vector store integration)
- PDF Parsing: pdf-parse via LangChain loader
- CLI Interaction: readline-sync
- Environment Management: dotenv

---
## Environment Variables (.env)
Create a `.env` file (NOT committed) containing:
```
GEMINI_API_KEY=your_gemini_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_pinecone_index_name
# Optional / legacy depending on Pinecone setup:
# PINECONE_ENVIRONMENT= (If required by older SDK versions)
```
Ensure the Pinecone index exists (dimension must match text-embedding-004 output size — currently 768). If not created, create it in the Pinecone console first.

---
## Installation
```bash
npm install
```

---
## 1. Ingest & Index the PDF
Run ONLY when:
- First setup.
- Source documents changed.
- You intentionally want to refresh the index.

```bash
node index.js
```
Logs you should see (approximate):
```
PDF Loaded
Converted to junks
Vector embedding created
Connection estabilished with pinecone
Data Successfully stored
```

### Important
Re-running `index.js` will ADD duplicate vectors unless you: (a) clear the index, (b) namespace version your data, or (c) add an idempotent upsert strategy (not yet implemented).

---
## 2. Query / Chat
Start interactive QA loop:
```bash
node query.js
```
You will be prompted:
```
Ask me anything--> 
```
Features:
- Follow-up clarification is rewritten into a standalone query before retrieval.
- Retrieval uses topK=5 vectors.
- Model answers only from provided context; otherwise returns: "I could not find the answer in the provided document." (As instructed.)

Exit: Use Ctrl+C.

---
## Query Rewriting Logic
`transformQuery` appends the latest user message to History, calls Gemini with a system instruction to output ONLY the rewritten standalone question, then removes the temporary user entry (ensuring History remains clean for subsequent steps).

---
## Retrieval Flow Summary
1. User raw question -> transformQuery -> rewritten standalone question.
2. Embed rewritten question -> vector.
3. Pinecone similarity search (topK=5, includes metadata.text).
4. Aggregate matched chunk texts into a delimited context string.
5. Pass context + original question to Gemini with strict systemInstruction.
6. Stream/return final answer; store model response into History.

---
## Security & Operational Notes
- `.env` is ignored; secrets not in Git history (commit was amended before first push).
- Avoid logging raw API keys.
- Consider rate limiting & exponential backoff for production.
- Add validation to ensure index dimensions match embedding model.

---
## Known Limitations / Next Improvements
| Area | Current State | Potential Improvement |
|------|---------------|-----------------------|
| Idempotency | Re-index duplicates possible | Use deterministic doc IDs / hash-based upsert |
| Multi-Doc Support | Single PDF | Generalize loader to a /docs directory |
| History Persistence | In-memory only | Persist (Redis, file, DB) |
| Eval | None | Add retrieval & answer quality tests |
| Observability | console.log only | Structured logging + metrics |
| Ranking | Raw similarity topK | Add MMR / re-ranking model |
| Prompt Robustness | Basic system instruction | Add guardrails / adversarial filtering |
| Error Handling | Minimal try/catch | Wrap critical sections with detailed error messages |

---
## Troubleshooting
| Issue | Cause | Fix |
|-------|-------|-----|
| Pinecone dimension mismatch | Index created with wrong dimension | Recreate index with correct embedding dimension (e.g. 768) |
| Empty retrieval matches | Index empty or wrong index name | Confirm PINECONE_INDEX_NAME and that ingestion succeeded |
| Gemini auth error | Missing / invalid GEMINI_API_KEY | Regenerate key, update .env, restart process |
| Duplicate answers / context drift | History grows unchecked | Implement truncation or summarization |

---
## Git Workflow (Completed)
```
git init
(git branch -m main)
git add . && git commit -m "Initial commit"
Added .gitignore; removed .env from history via commit amend
git remote add origin https://github.com/Zohair10/RAG-System.git
git push -u origin main
```

---
## Future Roadmap (Suggested)
- Add command to purge / reinitialize Pinecone namespace.
- Support multiple documents + dynamic ingestion folder.
- Add streaming output for model responses.
- Build a small REST API or web UI wrapper (Express + simple frontend).
- Implement evaluation scripts for retrieval recall & answer groundedness.
- Introduce caching layer (e.g., Redis) for repeated queries.
- Add embeddings versioning & migration strategy.

---
## License
(Choose a license; e.g., MIT. Add LICENSE file if desired.)

---
## Disclaimer
Educational prototype. Not production-hardened.

---
## Quick Start (TL;DR)
```bash
npm install
# create .env with GEMINI_API_KEY, PINECONE_API_KEY, PINECONE_INDEX_NAME
node index.js   # ingest & index
node query.js   # interactive QA
```

---
Feel free to extend and iterate.
