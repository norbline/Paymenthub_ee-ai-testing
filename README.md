# AI‑Driven Architectural Test for MIFOS Payment Hub EE

> **Goal**  
> Exercise the Payment Hub EE architecture under realistic load and failure conditions, and use AI/heuristics to **detect**, **explain**, and **route** signals (performance regressions, resilience issues, and payload/security anomalies) to Slack—fast enough to act.

---

## Why this exists

Payment processing is unforgiving: spikes, partial failures, or subtle payload issues can cascade into incidents. This project turns logs + metrics into actionable signals:

- **Predict & detect:** find early signs of backpressure, resource exhaustion, or noisy tenants.
- **Explain:** package a concise Slack card with what happened, where, and next steps.
- **Respond:** guide operators using embedded runbook hints; wire in automation later.

---

## What it detects (MVP)

**Resilience**
- Zeebe gateway/broker **backpressure** (`writer is full` / `Failed to write client request`).
- **ClientStatusException** spikes.

**Performance**
- **Ops‑App p95** SLO breach (parses access‑line `total:` and computes p95/p99).

**Security & payload hygiene** (channel)
- Negative amounts, too many decimals, **invalid partyIdType**.
- SQLi‑like and XSS‑like patterns.
- **BigInteger overflow** (`MessagePack cannot serialize BigInteger larger than 2^64-1`).

All payload checks live in [`detectors.py`](./detectors.py). It includes the allowed `partyIdType` list, regex guards for SQLi/XSS, and helpers like `summarize_payload_issues(...)`. :contentReference[oaicite:3]{index=3}

Slack delivery supports a **webhook** or **bot token + channel**, implemented in [`slack_client.py`](./slack_client.py). :contentReference[oaicite:4]{index=4}

---

## Quick start (Docker Compose)

```bash
cp .env.example .env    # fill ES_URL and Slack creds
docker compose build
docker compose up -d
docker compose logs -f ai-alert-bot
