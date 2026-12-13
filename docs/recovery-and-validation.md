# Recovery and validation

## Provenance

- Recovered source: a JSON export supplied by Bothayna, originally named “Workflow 8 : Router WhatsApp/SMS”.
- The report's chapter 5 describes ten modules; the recovered export contains all ten functional groups (148 nodes). Its 17-node router also appeared in an earlier independent export.
- The recovered file had no creation or modification timestamp. Its original version and exact deployment date cannot be established.
- The original JSON is kept privately by the owner, not included in this public-ready archive.

## Sanitization

The portfolio copy preserves node names, types, positions, logic and graph connections, except for configuration-related substitutions. Removed all 97 credential references, original workflow/instance metadata, webhook IDs and any pinned payloads. Set the workflow inactive; replaced eight webhook paths, private router URLs, Tally form URLs, literal email addresses, phone values (including a domestic-format number in an email template; replaced with non-dialable text placeholders) and embedded UUID configuration values. The public PDFMonkey API endpoint remains. Router URLs use a reserved invalid domain until configured.

A second scan found zero remaining contiguous or separated phone-number candidates of 9–15 digits in node parameters. This is a best-effort privacy scan, not a security audit. Review fixed strings and messages, confirm team permission, and inspect all configuration before publishing. No database rows or credential exports are included.

## Validation performed

- Parsed recovered and sanitized JSON successfully.
- Compared node count, node names, node types and entire connection map.
- Checked that every connection references an existing node.
- Confirmed that the export is inactive and credential references are absent.
- Documented 11 connected components / 10 functional modules.

No n8n import, provider API calls, real messages or database operations were performed. A complete runtime or production readiness claim would be inaccurate. One known branch to review: the router's newly created conversation is not connected to the intent switch.
