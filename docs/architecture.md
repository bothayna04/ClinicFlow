# Architecture and module inventory

## Integrations

| Service | Role |
|---|---|
| n8n | Visual workflow orchestration, scheduled tasks, webhooks |
| Supabase | Database API over PostgreSQL |
| Tally | Patient intake, booking and follow-up forms |
| Twilio | WhatsApp/SMS communication |
| SMTP | Email confirmations and alerts |
| PDFMonkey | Invoice PDF generation |

## Entry points

The recovered export contains a single canvas with 11 connected components, representing 10 functional modules. Monitoring has two separate components. Webhook paths below are new, sanitized local paths; they are not original production endpoints.

| Module | Entry point | Nodes |
|---|---|---:|
| Patient intake | `clinicflow-patient-intake` | 10 |
| Appointment booking | `clinicflow-appointment` | 16 |
| Reminders | Hourly schedule | 11 |
| Incoming replies | `clinicflow-incoming-reply` | 24 |
| Document intake | `clinicflow-document` | 12 |
| Invoicing | `clinicflow-invoice` | 18 |
| Post-consultation follow-up | Daily schedule | 10 |
| Follow-up questionnaire | `clinicflow-followup-response` | 15 |
| Monitoring | 15-minute schedule | 12 |
| Alert resolution | `clinicflow-alert-resolved` | 3 |
| NLP router | `clinicflow-message-router` | 17 |

## Router design

```mermaid
flowchart TD
 A[Twilio inbound message] --> B[Extract phone and text]
 B --> C[Identify patient in Supabase]
 C --> D[Classify intent with JavaScript rules]
 D --> E[Log message and retrieve conversation]
 E --> F[Prepare context update]
 F --> G{Existing conversation?}
 G -->|Yes| H[Update conversation]
 G -->|No| I[Create conversation]
 H --> J{Switch intent}
 J --> K[Appointment webhook]
 J --> L[Incoming reply webhook]
 J --> M[Document webhook]
 J --> N[Record urgent alert and reply]
 J --> O[General help reply]
```

The create-conversation branch has no outgoing connection in the recovered export. Review that branch before any controlled testing; it may prevent routing of a first message. The router has no LLM or learned NLP model in this snapshot.

The recovered graph contains three schedules, eight webhooks, 64 Supabase nodes, 22 Function nodes, 21 Twilio nodes, 12 conditions, 11 email nodes, four HTTP requests and three switch nodes.
