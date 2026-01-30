# Setup Guide — Autonomous Meeting-to-Execution System

This guide explains how to run the system **end-to-end using real Google Meet meetings and Fireflies transcripts**.

---

## Prerequisites

- Node.js ≥ 18
- Docker (recommended)
- n8n (local or cloud)
- Fireflies.ai account
- Google Calendar + Google Meet access
- Trello account
- Replicate API key

---

## Run n8n Locally (Recommended)

```bash
docker run -it --rm \
  -p 5678:5678 \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=password \
  n8nio/n8n
