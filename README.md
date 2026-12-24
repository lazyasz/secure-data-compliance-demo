# SecureData Compliance Demo

Coursework/internship mock dashboard demonstrating how common **GDPR** (Articles 6, 7, 17, 32) and **HIPAA** privacy/security concepts map to concrete application controls.

> **Scope & attribution note:** Mock demonstration using synthetic data (`data/synthetic_records.json`) and a local SQLite database. Not intended for real patient or personal data. Implementation includes assisted prototyping.

## Controls Modeled

- **Field-level encryption:** Symmetric encryption at rest for sensitive columns (`backend/encryption.py`).
- **Role-based masking:** Redacts sensitive fields depending on the active role.
- **Consent checks:** Blocks analyst access to restricted records when consent is not granted.
- **Right to erasure workflow:** Removes synthetic patient records and logs the erasure event.
- **Audit ledger:** Records actions with operator, timestamp, action type, and status.

## Key Artifact

- [Executive Summary & Compliance Mapping](docs/executive-summary.md) — Threat model overview and control-to-regulation mapping table.

## Repository Structure

```text
secure-data-compliance-demo/
├── backend/       FastAPI app, models, encryption, and mock pipeline
├── data/          Synthetic records only
├── docs/          Executive summary and GDPR/HIPAA control mapping
└── frontend/      Static HTML/CSS/JS dashboard served by FastAPI
```

## Local Setup (Reference)

```bash
pip install fastapi uvicorn sqlalchemy cryptography
uvicorn backend.main:app --reload --port 8000
```
