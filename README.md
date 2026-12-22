<p align="center"><img src="docs/assets/banner.svg" alt="Database Webhook Gateway — design study" width="100%"></p>

<h1 align="center">Database Webhook Gateway</h1>

<p align="center"><strong>A design study for a webhook-to-database middleware layer: receive, format, map, and store — with security controls designed in from the start.</strong></p>

<p align="center">
<img alt="n8n" src="https://img.shields.io/badge/n8n-Workflow_design-EA4B71?style=flat-square">
<img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-Payload_formatting-F7DF1E?style=flat-square&logo=javascript&logoColor=black">
</p>

<p align="center">
<a href="https://naveensharma.net/">Naveen Sharma</a> · <a href="https://opility.com/">Opility</a> · <a href="https://www.linkedin.com/in/naveensharmatech/">LinkedIn</a>
</p>

## Overview

Many automations eventually need the same building block: an endpoint that accepts webhook payloads from external systems, normalises them, and writes clean records to a database. This repository documents the design of that gateway layer, using n8n-style node workflows and JavaScript formatting steps.

It is a design study: the repository contains the architecture and learning notes, not a deployable gateway service. The security controls described below are design requirements for an implementation, not features you can run from this repo today.

## Proposed design

```mermaid
flowchart LR
  A["Webhook input"] --> B["Authentication &<br/>signature verification"]
  B --> C["Payload validation"]
  C --> D["JavaScript formatting<br/>& timestamp normalisation"]
  D --> E["Field mapping"]
  E --> F[("Database")]
  C -.->|invalid payload| G["Reject & log"]
```

1. **Receive** — a webhook listener accepts JSON payloads from a source system.
2. **Verify** — authenticate the sender and verify the payload signature before trusting any field.
3. **Validate** — check required fields, types, and sizes; reject and log malformed payloads instead of writing partial records.
4. **Format** — JavaScript code nodes normalise timestamps, trim and type-convert fields, and apply consistent naming.
5. **Map & store** — map source fields to the database schema and write the record, with secrets held in the platform's credential store, never in workflow code.

## Design focus

- Webhook payload handling and validation
- JavaScript formatting and timestamp normalisation
- Database field mapping and configuration
- Authentication, signature verification, and secret management as first-class design requirements
- Failure paths: malformed data, duplicate events, and downstream write failures

## Example mapping

```json
{
  "source_payload": {
    "event": "order.created",
    "created_at": "2026-12-22T10:15:00+02:00",
    "customer": { "email": "customer@example.com" },
    "total": "149.00"
  },
  "database_record": {
    "event_type": "order.created",
    "event_at_utc": "2026-12-22T08:15:00Z",
    "customer_email": "customer@example.com",
    "total_amount": 149.00
  }
}
```

## Related work

- [Customer Inquiry Router](https://github.com/naveensharmatech/customer-inquiry-router-zapier) — Gmail → Claude → HubSpot inquiry routing.
- [CRM Revenue Operations Workflow](https://github.com/naveensharmatech/crm-revenue-operations-workflow) — CRM workflow design.
- [Portfolio](https://naveensharma.net/) — Naveen Sharma, AI Automation & Integration Engineer.

## Security

See [SECURITY.md](SECURITY.md). Any implementation of this design must verify webhook signatures, authenticate senders, validate payloads, and keep credentials in a secret manager before it handles real data.
