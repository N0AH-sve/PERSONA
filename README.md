# Persona — N8N Workflows (Prototype)

Persona is a personalisable AI newsletter automation implemented as n8n workflows. It runs without a UI — users interact via a chatbot trigger which collects or deduces an email, interests, and schedule. The workflows fetch news from multiple RSS sources, filter by user interests using the in-workflow matching logic, generate summaries, and send scheduled newsletters.

Deliverables
------------
- Workflow JSON files (n8n export) placed in `Workflows/`:
  - `Chatbotsubscriber.json`
  - `HandleUserInfo.json`
  - `ConfirmSubscribe.json`
  - `InterceptSubscribeTrigger.json`
  - `PersonaMainLoop.json`
  - `Newsletter.json`
  - `Unsubscribe.json`

Quick start (n8n)
------------------
1. Host n8n locally (recommended) or use a managed instance. See n8n docs: https://docs.n8n.io/
2. Import each workflow JSON via the n8n Editor: open the Editor → click the workflow dropdown → `Import` → choose the JSON file.
3. Create credentials in n8n for the services you use (Supabase, Gmail/SMTP, chosen LLMs, etc.). Use descriptive but non-sensitive names.
4. For each imported workflow, open it and assign the appropriate credentials to the nodes.
5. Test with a safe, non-production email and sample interests before enabling production runs.

Exporting & sharing workflows (sanitization)
--------------------------------------------
- In n8n Editor, export workflows as JSON using the `Download` or `Export` option.
- Before sharing publicly, remove or anonymize credential *names* and any fields that may contain secrets or environment-specific headers. Replace credential names with placeholders like `CREDENTIAL_SUPABASE_PLACEHOLDER`.
- Remove any pinned test data (`pinData`) or sample records containing real emails, user keys, or other personal data before sharing.
- NEVER commit secret files, raw tokens, or screenshots containing credentials to version control.

Security & GDPR summary
-----------------------
- Consent: Double opt-in implemented by `ConfirmSubscribe.json` (confirmation email + webhook).
- Erasure: `Unsubscribe.json` deletes database rows matching the user's email.
- Minimization: Only `EMail`, `Interests`, and scheduling metadata are stored.
- Validation: `HandleUserInfo.json` implements email validation.
- Credential handling: keep credentials in n8n; do not export them into repo files.
- External services currently used: OpenRouter, OpenAI, Gmail, and Supabase. The current newsletter workflow does not depend on Tavily or Wikipedia.

Error handling & resilience
---------------------------
See `SECURITY_GDPR.md` for a complete list. Key items:
- Input validation and sanitization
- Retries with exponential backoff for transient failures
- Timeouts and graceful degradation for external services
- Webhook verification

Proof artifacts and audit
------------------------
Follow the steps in `SECURITY_GDPR.md` to generate redacted proof artifacts for consent, deletion, prompt sanitization checks, and vendor DPAs/security documents. Keep these artifacts in a secured, access-controlled location — do not commit them to VCS.

Testing recommendations
-----------------------
- Use a staging Supabase project and test Gmail account.
- Mock values with the N8N pin/mock data feature
- Manual smoke tests: subscribe/unsubscribe flows using a test email and verify database state changes and emails sent.

Contact
-------
See `SECURITY_GDPR.md` for audit notes and revision history.
