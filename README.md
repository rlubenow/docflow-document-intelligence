# DocFlow

Agentic document ingestion pipeline for scanned documents and PDFs.

## Problem
Organizations need reliable extraction from messy, scanned PDFs. Most tools fail on real‑world variability, and scaling extraction requires robust workflows, access control, and auditability.

## Solution
DocFlow delivers a LandingAI‑style extraction pipeline with agentic OCR, configurable extraction flows, and human‑in‑the‑loop review. It includes user accounts, tiered pricing, and Hydra‑managed configuration for repeatability.

## Tech Stack
- FastAPI
- Postgres
- S3
- OpenAI
- Next.js
- Hydra

## Phases
**Phase 1**
- OCR + extraction pipeline for scanned docs and PDFs
- Structured output with confidence scoring

**Phase 2**
- User accounts, tiers, and pricing
- Human‑in‑the‑loop review and audit trails
- Config‑driven workflows via Hydra

## Status
Planned.
