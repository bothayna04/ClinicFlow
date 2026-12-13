![ClinicFlow — Healthcare Workflow Automation](assets/banner.svg)

# ClinicFlow

An academic healthcare administration automation project built with n8n, Supabase and communication APIs. ClinicFlow connects patient intake, appointment management, notifications, document handling, invoicing and follow-up through a visual orchestration layer.

**ENSA El Jadida · Information Systems and Communication Engineering · 2025–2026**

## Project scope

- **10 functional modules**, represented by 148 n8n nodes in the recovered export.
- Multi-channel communication through Twilio (WhatsApp/SMS) and SMTP.
- Rule-based NLP intent classification using JavaScript keyword scoring and conversation context.
- Supabase/PostgreSQL integration for records, appointments, reminders, invoices and logs.
- Form intake through Tally, PDF generation through PDFMonkey, and HTTP/webhook routing.
- Originally deployed on a VPS with Docker, as documented in the academic report.

This is a sanitized portfolio snapshot of the recovered academic implementation, not a production-ready healthcare product. The original database, credentials and live deployment are not included. The last deployed revision and runtime behavior have not been verified.

## Architecture

```mermaid
flowchart TD
  T[Tally forms] --> N[n8n orchestration]
  W[Twilio WhatsApp / SMS] --> N
  S[Scheduled triggers] --> N
  N --> P[(Supabase / PostgreSQL)]
  N --> R[Rule-based NLP router]
  R --> N
  N --> E[SMTP notifications]
  N --> W
  N --> D[PDFMonkey invoices]
```

The router identifies patient intent and directs requests to the appropriate webhook. The system also contains scheduled processes for reminders, follow-up and monitoring. Clinical alerting and scheduling are academic demonstration logic; they must not be used to make medical decisions.

## Functional modules

| Module | Nodes |
|---|---:|
| Patient intake and medical record creation | 10 |
| Appointment booking | 16 |
| Automated reminders | 11 |
| Incoming reply handling | 24 |
| Document reception and archiving | 12 |
| Post-consultation follow-up | 10 |
| Follow-up questionnaire processing | 15 |
| Automated invoicing | 18 |
| Monitoring and alert resolution | 15 |
| Omnichannel NLP router | 17 |
| **Total** | **148** |

## Repository layout

```text
ClinicFlow/
├── README.md
├── assets/banner.svg
├── workflows/clinicflow-complete.json
├── database/README.md
├── docs/
│   ├── architecture.md
│   ├── setup.md
│   └── recovery-and-validation.md
├── docker-compose.yml
├── .env.example
└── .gitignore
```

## Explore locally

Read [setup instructions](docs/setup.md) before importing. Use an isolated local n8n instance, a synthetic database and test credentials. The export is intentionally inactive and private endpoints have been replaced; **do not activate it or run it against real patient data**.

- [Architecture and workflow inventory](docs/architecture.md)
- [Inferred Supabase data contract](database/README.md)
- [Recovery, sanitization and verification notes](docs/recovery-and-validation.md)

## Project team

Academic PFA by **Ali Dali, Bothayna Akhdar-Idrissi and Manar Ouarda**, supervised by Prof. Mohamed Bousmah at ENSA El Jadida. Presented on 18 May 2026. This repository is prepared for Bothayna's engineering portfolio; it credits the original team. Confirm permission from team members before distributing the original project code publicly.
