# vex

Small pipeline: **markdown in → vector store → retrieval for LLMs**.

Ingest markdown files into a vector database so an assistant can load only the chunks that match a query, instead of stuffing whole files into context. Pair this repo with a **Claude skill** (or similar) that calls your search API and injects the returned passages into the prompt.

## What you get

- **Ingestion**: walk a directory of `.md` files, chunk text, embed, upsert into your vector DB.
- **Query**: embed the user question, run similarity search, return top-k chunks with source paths for citations.

## License

TBD.
