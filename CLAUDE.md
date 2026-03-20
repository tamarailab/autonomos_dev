# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projects Overview

This repository contains two parallel initiatives under **Autonomos Dev**:

### 1. SIE (Sistema de Retroalimentación Educativa)
Education resource feedback platform for Chile's public education system. Currently in **documentation and planning phase** — no working code yet. Goal: compete in Desafíos Públicos 2025 challenge (May–July 2025 application window).

### 2. Proyecto Vigía
Medical management system with patient tracking and AI-driven analysis. **~90% production ready**.

## Repository Structure

```
src/
  backend/      # Python/FastAPI API (stub)
  frontend/     # React + TypeScript dashboard (stub)
  analytics/    # Analytics engine (stub)
docs/
  prd/          # Product requirements (prd-sie.md)
  tecnico/      # Technical architecture (arquitectura.md)
  investigacion/# Market research and competitor analysis
knowledge_base/ # Vigia system documentation (BRUCE_WAYNE_PHASE_REVIEW.md)
```

## Technology Stack

**Backend:** Python/FastAPI · PostgreSQL + TimescaleDB · Redis · Apache Spark
**Frontend:** React + TypeScript · Tailwind CSS · Chart.js/D3.js · PWA
**AI/ML:** MONAI (primary medical imaging, 90–95% precision) · YOLOv5 (backup) · Hume AI (voice analysis)
**Infrastructure:** AWS/Azure · Docker + Kubernetes · GitHub Actions · Grafana

## Proyecto Vigía Architecture

Patient data flows through five phases with strict PHI tokenization (real identity → token, e.g., "Bruce Wayne → Batman"):

1. **Phase 1 – Patient Reception:** PHI tokenization + dual database separation (Hospital PHI DB vs. Processing tokenized DB)
2. **Phase 2 – Multimodal Processing:** MONAI image analysis + Hume AI voice analysis (9-agent medical analysis system, confidence score 0.93)
3. **Phase 3 – Medical Team Notification:** Slack integration with multimodal context
4. **Phase 4 – Human Review:** Approval workflow with secure PHI access
5. **Phase 5 – Patient Response:** WhatsApp bidirectional communication

Compliance targets: HIPAA · SOC2 · ISO 13485 · Chilean MINSAL standards · Ley 19.628

## SIE Key Indicators

The platform must compute five contextual indicators per educational establishment:
1. Territory Complexity Index (rurality, connectivity, vulnerability)
2. Cost per student vs. cluster benchmarking
3. Teaching staff efficiency (curricular vs. contracted hours)
4. Pedagogical innovation spending (% of non-salary expenses)
5. Financial sustainability index (HHI funding source dependency)

## SIE Architecture (planned)

Microservices: Auth Service (JWT + OAuth2) · Analytics Engine · Alert Service · Report Generator · Integration Gateway
Security: End-to-end encryption · Ley 19.628 compliance · full audit trail · redundant backup
