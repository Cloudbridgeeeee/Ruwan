# Ruwan — proposed AWS architecture

Ruwan is designed on AWS to ingest gauge and rainfall data in real time, run hydrological models on every update and deliver alerts reliably when networks are under strain.

## Request flow

1. Gauges + rainfall
2. AWS IoT Core
3. Amazon S3
4. SageMaker AI
5. AWS Lambda
6. Officer approval
7. Amazon Pinpoint
8. DynamoDB log

## Services

### AWS IoT Core

**Role:** Connect river gauges

Receives readings from automatic river gauges and rain gauges, authenticating each station and flagging gaps when a station goes silent.

### Amazon SageMaker AI

**Role:** Hydrological ML models

Trains and hosts flood forecasting models on rainfall, gauge and terrain data, evaluated against recorded flood events before each season.

### Amazon S3

**Role:** Terrain and forecast archive

Stores terrain models, rainfall forecasts and every issued forecast, versioned so any alert can be traced back to its inputs.

### AWS Lambda

**Role:** Run forecasts on new data

Triggers forecast runs on new gauge readings and rainfall updates and prepares draft alerts for affected areas.

### Amazon Pinpoint

**Role:** Send SMS alerts

Delivers officer-approved SMS alerts to registered community contacts by area and language, with delivery tracking.

### Amazon DynamoDB

**Role:** Keep forecasts and alert logs

Stores forecasts, approvals, alert sends and delivery receipts as a complete audit trail.

### Amazon Bedrock

**Role:** Draft alerts and situation reports

Drafts clear alert wording and situation reports from approved forecasts, always reviewed by an officer before sending.

## Principles

- **Every alert traceable** — Each SMS links to the forecast and approval behind it.
- **Resilient delivery** — Alerts are queued and retried when networks are congested.
- **Consent-based contacts** — Communities opt in to alerts; numbers are protected.

## Safeguards

- **Officials send alerts** — Ruwan drafts alerts. Authorised officials approve every message before it is sent.
- **Uncertainty shown** — Forecasts carry uncertainty, and gauge gaps are clearly flagged.
- **Complements national warnings** — Ruwan works alongside NiMet and NIHSA warnings, never in place of them.
- **Protected contacts** — Phone numbers are opt-in, encrypted and used only for flood alerts.

## MVP scope

We start with one stretch of river and the communities along it. Ruwan forecasts flooding from gauges and rainfall, officers approve SMS alerts, and we compare lead time and reach with the previous season.

- River-gauge and rainfall ingestion
- Street-level flood forecasts
- SMS alert drafting and approval
- Officer dashboard
- Season review report
