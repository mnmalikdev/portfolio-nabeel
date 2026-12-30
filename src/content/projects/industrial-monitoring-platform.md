---
title: Industrial monitoring + agent layer
summary: Backend and infra for real-time multimodal monitoring, designed for a multi-agent LLM layer on top. In active development.
year: "2026"
role: Backend & infra
client: Platform · R&D
tags: [AI, Infra, Backend]
stack: [Python, FastAPI, PostgreSQL, Alembic, Docker]
art: agents
order: 4
featured: true
---

## What it is

A platform for real-time, multimodal industrial monitoring, designed so autonomous LLM agents can reason over the incoming data. It's in active development, and the backend platform comes first.

## Built so far

The first milestone is done:

- **Ingestion & API:** a FastAPI service that takes in batches of machine data over HTTP and stores them in PostgreSQL.
- **Data model:** versioned event schemas, with Alembic migrations.
- **Simulator:** generates machine data to test against.
- **Delivery:** Docker Compose for local runs, plus CI.

## What's next

- **Infra:** AWS, defined in Terraform.
- **Observability:** OpenTelemetry tracing across the services.
- **Agents:** a separate multi-agent layer that queries the system through tools rather than raw database access.
