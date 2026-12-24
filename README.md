# SR Synthesis OS v1.0 - Production Cloud Deployment Guide

## Overview
SR Synthesis OS v1.0 is an Enterprise Multi-Agent AI Architecture, Simulation, and Reality Governance Platform. It includes:
1. **Agent Topology CAD Studio** - Visual DAG topology builder with acyclic graph validation.
2. **Gemini Agent Runtime Engine** - Direct server-side integration with `@google/genai` (Gemini 3.6 Flash / Pro).
3. **Reality Governance Verification Framework (RGVF)** - Dynamic policy evaluation, approval workflows, and audit persistence.
4. **SKID Knowledge Vault** - Level-0 Reality Axiom store and confidence tags.
5. **Enterprise Database & Production Runtime** - User authentication, organization workspace isolation, workflow versioning, and simulation replays.
6. **Production Control Center** - Real-time system status, database health, API latency, Gemini connection, and active telemetry monitoring.

## Environment Configuration
Define variables in `.env`:
- `GEMINI_API_KEY`: API Key for Google Gemini.
- `STORAGE_PROVIDER`: `local_json` (default development), `postgresql`, or `firestore`.
- `PORT`: `3000` (required for ingress routing).
- `NODE_ENV`: `production` or `development`.

## Local Build & Start Commands
```bash
# Development Mode (TSX server + Vite)
npm run dev

# Production Build (Vite client + esbuild CommonJS server)
npm run build

# Start Production Express Server
npm run start
```

## Docker Containerization & Google Cloud Run Deployment
```bash
# Build Docker image
docker build -t sr-synthesis-os:v1.0 .

# Run container locally
docker-compose up -d

# Deploy to Google Cloud Run
gcloud run deploy sr-synthesis-os \
  --image gcr.io/sr-synthesis-os/app:v1.0 \
  --port 3000 \
  --platform managed
```
