# Google Docs Q&A with n8n and Supabase

## Overview

This project implements an automated Question-Answering (Q&A) system
using **n8n** integrated with **Supabase**.\
The workflow is designed to process Google Documents, generate vector
embeddings, and enable semantic search to answer user queries in real
time.

------------------------------------------------------------------------

## Architecture

1.  **Google Drive (Document Source)**
    -   Monitors a specific Google Document or folder for updates.\
    -   Whenever a document is created or updated, the workflow is
        triggered.
2.  **n8n Workflow (Orchestration Layer)**
    -   Handles document ingestion, embedding generation, and
        query-response pipelines.\
    -   Orchestrates communication between Google Docs API, Embedding
        Generator, and Supabase.
3.  **Embedding Generator**
    -   Generates dense vector representations of the text (e.g., using
        OpenAI or HuggingFace embeddings).\
    -   The dimensionality must match the database schema (e.g., 768 or
        1536).
4.  **Supabase (Vector Database)**
    -   Stores documents, metadata, and embeddings.\
    -   Provides semantic similarity search via the `pgvector`
        extension.
5.  **User Query Interface**
    -   Users can input questions via an n8n form or API endpoint.\
    -   The system retrieves top-matching results from Supabase and
        returns the most relevant answers.

------------------------------------------------------------------------

## Database Schema

``` sql
create extension vector;

create table documents (
  id bigserial primary key,
  content text,
  metadata jsonb,
  embedding vector(768)
);

create function match_documents (
  query_embedding vector(768),
  match_count int default null,
  filter jsonb DEFAULT '{}'
) returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language plpgsql
as $$
#variable_conflict use_column
begin
  return query
  select
    id,
    content,
    metadata,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where metadata @> filter
  order by documents.embedding <=> query_embedding
  limit match_count;
end;
$$;
```

------------------------------------------------------------------------

## Setup Instructions

### Prerequisites

-   **n8n** installed (self-hosted or cloud).\
-   **Supabase** project with `pgvector` extension enabled.\
-   **Google API access** (OAuth credentials for Drive/Docs).\
-   Embedding provider (OpenAI or HuggingFace).

### Steps

1.  **Supabase Setup**
    -   Create a new Supabase project.\
    -   Enable the `pgvector` extension.\
    -   Apply the schema above in SQL Editor.
2.  **Google API Setup**
    -   Enable Google Drive and Docs API.\
    -   Download OAuth client credentials.\
    -   Connect to n8n using the Google Drive/Docs node.
3.  **n8n Workflow**
    -   Create workflow triggers on document updates.\
    -   Extract document content.\
    -   Send content to embedding model.\
    -   Store embedding + metadata in Supabase.\
    -   For queries: accept input, generate query embedding, call
        `match_documents`.
4.  **Testing**
    -   Add a sample Google Doc.\
    -   Run workflow and confirm document embedding is stored in
        Supabase.\
    -   Ask questions via the query node and verify relevant answers.

------------------------------------------------------------------------

## Example Query Flow

1.  User asks: *"What is the financial forecast for Q3?"*\
2.  n8n generates embedding for query.\
3.  Supabase function `match_documents` retrieves top results.\
4.  Answer is returned through n8n interface/API.

------------------------------------------------------------------------

## Scalability Considerations

-   Use batch processing for large documents.\
-   Cache embeddings for frequent queries.\
-   Apply metadata filters (e.g., document type, author).\
-   Optionally integrate a re-ranking model for improved accuracy.

------------------------------------------------------------------------

## License

This project is released under the MIT License.
