# Safe local exploration

The recovered project is not an operational system. Use test-only infrastructure and synthetic data. No original database, provider credentials, VPS files or patient data are provided.

1. Copy `.env.example` to `.env` locally. Choose a specific n8n image tag compatible with the recovered legacy Function nodes; the exact deployed version was not recovered. Generate an encryption key locally and keep it private.
2. Start the optional local demonstration service with `docker compose up -d`. It binds only to localhost. Open http://localhost:5678 and create a local owner account.
3. Import `workflows/clinicflow-complete.json` using the editor's import-from-file option. Leave it inactive. Do not execute any nodes until you have inspected them.
4. Create a separate synthetic Supabase database, or recover the project's original schema without personal data. The list in `database/README.md` is only a starting point.
5. Configure new test credentials in n8n for Supabase, Twilio, SMTP and PDFMonkey; do not paste secrets into the workflow or Git.
6. Replace placeholder sender numbers, staff email addresses, Tally form links, template and doctor UUIDs, and router base URL. Check the renamed webhook paths and adjust test integrations. Review any fixed values manually.
7. Before running anything, disable or mock outbound communication nodes, use fake records, and test in an isolated environment. Review webhook authentication, authorization and privacy controls separately. Never expose the local service or connect it to a real clinic without a professional review.

To stop the local environment: `docker compose stop`. Do not delete the data volume unless you intend to erase the local instance.
