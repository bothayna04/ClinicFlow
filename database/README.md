# Supabase data contract

Derived from the recovered workflow’s Supabase node parameters. This is an incomplete reference, **not** a database dump, migration, or verified schema. Fields referenced in JavaScript expressions or returned by queries may not be listed. Restore the original schema from Supabase (without patient records), or design and test a synthetic development schema. Confirm types, foreign keys, constraints, defaults, storage policies and RLS independently.

| Table | Explicitly referenced fields | Operations in export |
|---|---|---|
| `alerts` | `appointment_id`, `id`, `medecin_id`, `message`, `niveau`, `patient_id`, `resolved` | default, update |
| `appointments` | `date`, `facture`, `heure`, `id`, `medecin_id`, `patient_id`, `specialite`, `status`, `suivi_envoye` | default, getAll, update |
| `conversations` | `canal`, `context`, `id`, `last_intent`, `telephone`, `updated_at` | default, getAll, update |
| `follow_ups` | `created_at`, `message`, `niveau`, `patient_id`, `telephone` | default, getAll |
| `followup_logs` | `appointment_id`, `demande_rdv`, `douleurs`, `effets_secondaires`, `message`, `niveau_suivi`, `note`, `patient_id`, `remarques`, `ressenti`, `traitement` | default |
| `invoices` | `appointment_id`, `email`, `patient_id`, `patient_prenom`, `pdf_document_id`, `pdf_url`, `status`, `telephone`, `total_ht`, `total_ttc`, `tva` | default |
| `medecins` | `id` | getAll |
| `medical_acts` | `appointment_id` | getAll |
| `medical_records` | `allergies`, `antecedents`, `created_at`, `documents`, `groupe_sanguin`, `patient_id`, `traitements`, `updated_at` | default, getAll, update |
| `messages_log` | `canal`, `email`, `intent`, `message`, `received_at`, `telephone` | default |
| `patients` | `assurance`, `cin`, `email`, `id`, `nom`, `prenom`, `telephone` | default, getAll, update |
| `raw_messages` | `canal`, `intent`, `message`, `received_at`, `telephone` | default, getAll |
| `reminders` | `appointment_id`, `canal`, `email`, `id`, `patient_id`, `scheduled_at`, `sent_at`, `status`, `telephone` | default, getAll, update |
