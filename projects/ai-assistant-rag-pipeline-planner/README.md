# AI Assistant RAG Pipeline Planner

**The model is not the hard part. The hard part is getting the right passage into the prompt before the model starts writing.** This planner scores a retrieval-augmented generation pipeline before it is built, names the pipeline design, and writes the plan to build it.

## What it does

Pick the one job the assistant answers from, count the source documents, choose the chunking strategy and the overlap, choose how the pipeline retrieves and how many chunks reach the generator, say whether citations are shown and checked, whether an eval set exists, and whether sources re-index when they change, and tick ten readiness checks. The planner returns:

- A readiness score out of 100 (the job 5, sources and chunking 25, retrieval 20, grounding and evaluation 20, readiness checks 30) and a verdict: Ready to build the pipeline, Close the gaps first, Chunk it on paper first, or Start with the question, not the chunks.
- Two verdict caps that keep the score honest: no chunking strategy chosen caps the verdict at Chunk it on paper first, and no eval set caps a Ready verdict at Close the gaps first.
- The pipeline design: source document count, chunking line, overlap, retrieval method with its note, top-k, reranker state, citations, eval set, and freshness.
- The gaps to close, heaviest first, each with the fix and the effort in person-days, a four-phase plan with weeks for one person and a team of two, and a ten-item printable checklist.

Three presets: Permit questions, ready (100, Ready to build the pipeline); GIS helpdesk, half built (52, Close the gaps first); Open data questions, from scratch (5, Start with the question, not the chunks). Clear all resets to an empty state.

## How to run it

Open `index.html` in any browser. No backend, no API key, no account. Nothing typed leaves the page. Print prints the plan.

## Facts it is built on

- Chunking happens once, at indexing time, and every query for the life of the index inherits whatever the chunks got wrong. Fixed-size chunking splits every N tokens with no awareness of sentence boundaries; sentence-boundary chunking keeps whole sentences; semantic chunking cuts where the meaning shifts; structure-aware chunking cuts where the document says the topic changes. 200 to 500 tokens is the practical range for most retrieval-then-generate pipelines, with 10 to 20 percent overlap between adjacent chunks. (Steve Kaschimer, RAG in Production: Chunking, Indexing, and Observability with Azure AI Search)
- Hybrid search runs keyword (BM25) and vector queries in parallel, then merges results using reciprocal rank fusion. The semantic ranker is a transformer model that re-scores the top 50 results from the first stage. Microsoft's own benchmarking puts 512-token chunks with 25 percent overlap, sentence boundaries preserved, as the starting point that outperforms other sizes across query types. (Suhas Mallesh, Azure AI Search Advanced RAG)
- RAG has two halves that fail differently, retrieval and generation, so they are evaluated separately. Recall at k is the most important retrieval metric, because a chunk that is not retrieved cannot be used. Faithfulness (groundedness) is the share of the answer's claims supported by the retrieved context. An eval set is built from real user queries, expert-written questions, and synthetic questions, with hard cases on purpose: exact identifiers, multi-hop, questions with no answer in the corpus, and questions that need the newest version of a document. (Suryanand Bootcamp, Evaluating RAG: Retrieval)

The scoring weights, the gap efforts, and the day rates are planning rules from practice, not vendor numbers, and the page says so.

## What to do next

Email Janaki Gattu at gjanaki360@gmail.com with the use case, the source count, and the score, or book a session at https://janakigattu.github.io/ to plan the RAG pipeline together.
