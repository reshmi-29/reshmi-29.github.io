---
title: "Multi-Hop XAI"
summary: "Guideline-verifiable multi-hop explainable AI for clinical decision support."
date: 2026-08-25
featured: true
image:
  filename: "projects/multihop_xai.png"
  alt_text: "Multi-Hop XAI project"
tags:
  - AI
  - Python
  - RAG
  - Explainable AI
---

## Overview

Designed a four-layer conceptual framework for multi-hop explainable AI in clinical decision support and implemented it as System C — a 3-hop reasoning pipeline for identification, confirmation, and management.

The system was checked against a guideline knowledge base covering six clinical conditions. On a 56-case evaluation set (53 in-scope notes and 3 out-of-scope controls), it rejected 100% of out-of-scope cases (9 of 9 hops). When the condition was routed correctly, 91% of hops were verifiable, and 81% end-to-end, because routing was correct in 83% of cases. On 100 hand-built claims with known answers, the verifier judged 99 correctly. A 36-rater human evaluation (12 clinicians or clinical students, 24 non-clinicians) rated clarity 3.62/5 and trust 3.65/5.

## Tools

Python, LLM-based reasoning and verification, ChromaDB, Sentence-Transformers, RAG pipeline design

## Project Link

[GitHub Repository](https://github.com/reshmi-29/Multi-Hop-Explainable-AI-for-Clinical-Decision-Support)
