---
title: "[infoq] Pinecone Introduces Open Source Vector Search Extension for PostgreSQL"
url: "https://www.infoq.com/news/2026/11/pinecone-postgresql-vector/?utm_campaign=infoq_content&utm_source=infoq&utm_medium=feed&utm_term=global"
source: "engineering"
category: "engineering"
tags: ["system-design", "architecture", "scalability", "infoq"]
date: "2026-11-29T12:47:48Z"
metadata:
  {}
---

# [infoq] Pinecone Introduces Open Source Vector Search Extension for PostgreSQL

> Source: engineering | Category: engineering | 2026-11-29T12:47:48Z

Pinecone Introduces Open Source Vector Search Extension for PostgreSQL

Pinecone has announced pg_pinecone, an open source PostgreSQL extension that adds vector search to existing pgvector columns without requiring a Pinecone account. Its native engine uses an IVF index with RaBitQ quantization and applies filters during search rather than after candidate retrieval, addressing a limitation of pgvector's HNSW approach for selective queries.   By Renato Losio
