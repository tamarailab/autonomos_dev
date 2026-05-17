# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

This is the **Autonomos Dev** documentation and project hub containing two main initiatives:

1. **Proyecto Vigía** — HIPAA-compliant medical patient management system (implementation lives at `autonomos-cl/vigia` on Hugging Face Spaces)
2. **Proyecto SIE** — Chilean public sector educational analytics platform (implementation at `AutonomosCdM/sie-pred` on GitHub)

The `src/` directory contains scaffolding (`backend/`, `frontend/`, `analytics/`) with README stubs only — actual implementation code is in the external repositories listed in `docs/repos-equipo.md`.

## Development Commands

This repository has no build system or test runner. It is a documentation and planning hub. When working on the actual project implementations, refer to the respective external repos.

## Architecture

### Proyecto Vigía — Medical System

**5-Phase Patient Workflow:**
- **Fase 1**: Patient intake via WhatsApp → immediate PHI tokenization (e.g. "Bruce Wayne" → "Batman token")
- **Fase 2**: Multimodal analysis — MONAI (primary, 90-95% precision) + YOLOv5 (backup, 85-90%) for imaging; Hume AI for voice; 9-agent medical analysis chain; combined confidence score 0.93
- **Fase 3**: Slack notification to clinical team with full multimodal context and escalation triggers
- **Fase 4**: Human review workflow with bidirectional Slack communication and PHI bridge for authorized staff
- **Fase 5**: Approved response delivery back to patient via WhatsApp with HIPAA-compliant audit trail

**Security Architecture — Dual Database:**
- **Hospital PHI DB**: Raw patient data (real names, medical records) — never exposed to processing layer
- **Processing DB**: Tokenized data only (Batman tokens, analysis results) — all AI/agent operations run here
- PHI tokenization happens at the WhatsApp entry point (Layer 1) before any further processing
- 7/7 core systems fully tokenized; compliant with HIPAA, ISO 13485, SOC2, and MINSAL

**9-Agent Analysis Chain:** RiskAssessmentAgent, MonaiReviewAgent, DiagnosticAgent + 6 supporting agents — full decision traceability stored per case.

**Tech stack**: Python async/Celery, PostgreSQL (dual), FastAPI, WhatsApp API, Slack API, Docker (dual-network isolation), React (medical image viewer)

### Proyecto SIE — Educational Platform

**Purpose**: Optimize management of USD 9B/year in Chilean educational subsidies for 11,000+ schools.

**Proposed stack**: Python/FastAPI + PostgreSQL + TimescaleDB + Redis + Apache Spark (backend); React + TypeScript + Tailwind + Chart.js/D3.js PWA (frontend); AWS/Azure + Docker + Kubernetes + GitHub Actions + Grafana (infra)

**SIE microservices:** Auth Service (JWT/OAuth2), Analytics Engine, Alert Service, Report Generator, Integration Gateway

**Compliance**: Chilean Ley 19.628 (data privacy)

## Key Documentation

| Path | Contents |
|------|----------|
| `claude.md` | Project status summary (Spanish) |
| `README.md` | SIE challenge description and KPIs |
| `docs/tecnico/arquitectura.md` | SIE technical architecture outline |
| `docs/prd/prd-sie.md` | SIE product requirements |
| `knowledge_base/documentacion/BRUCE_WAYNE_PHASE_REVIEW.md` | Complete Vigía case study with all 5 phases |

## Development Branch

Active feature branch: `claude/tamara-feature-cERe7`. Push all changes to this branch.
