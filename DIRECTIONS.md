# Directions — go-ai-webhook-agent

## What this is
Go HTTP webhook agent. POST any JSON/text event to `/webhook`; it returns an AI triage analysis.

## Setup
1. Install Go 1.22+
2. `cp .env.example .env` and set `OPENAI_API_KEY`

## Run
```bash
go run .
# health check
curl localhost:8080/health
# send an event
curl -s -X POST localhost:8080/webhook -H 'Content-Type: application/json' \
  -d '{"type":"lead","email":"a@b.com","message":"Need a demo next week"}'
```

## API keys
| Variable | Required | Source |
|----------|----------|--------|
| OPENAI_API_KEY | Yes | https://platform.openai.com/api-keys |
| PORT | No | default 8080 |
