# Security audit & GDPR compliance for Persona workflows

Summary
-------
This document provides: (1) a concise security audit of the Persona workflows found in the `Workflows/` folder and (2) an evidence-backed checklist showing how the workflows implement (or still need to implement) GDPR requirements.

Scope & data flow (summary)
---------------------------
- Data collected: `EMail` (personal identifier), `Interests` (preferences), `Hours`/`timeInterval` (scheduling metadata), `nextTime`.
- Primary storage: Supabase table `PersonaUserData` (via `ConfirmSubscribe.json`, `PersonaMainLoop.json`, `Unsubscribe.json`).
- Ingress points: chat trigger (`Chatbotsubscriber.json`) and webhooks (`InterceptSubscribeTrigger.json`, `Unsubscribe.json`).
- Outbound processors: Gmail (send verification/newsletters), external LLMs/APIs (OpenRouter, Google Gemini, Tavily, Wikipedia plugin) used for content generation and research.

Key findings (security audit)
----------------------------
1. Consent & verification
	- Double opt-in flow is implemented: `Chatbotsubscriber.json` → `HandleUserInfo.json` → `ConfirmSubscribe.json` sends a confirmation email and waits for webhook confirmation (`Wait until confirmation`). This documents explicit consent before creating a persistent record.

2. Data minimization
	- Stored fields are limited to email, interests and scheduling. No other user metadata is stored in the workflows themselves.

3. Data deletion
	- `Unsubscribe.json` exposes an `unsubscribe-persona` webhook which deletes the row from `PersonaUserData` using the email filter. This provides a deletion mechanism on user request.

4. Validation & integrity
	- `HandleUserInfo.json` runs an RFC-5322 email validation step to avoid bad data and reduce erroneous entries.

5. Use of third-party processors
	- Supabase (PaaS DB) — primary data controller/processor for storage.
	- Gmail (sending) — transmits email messages to users.
	- OpenRouter / Google Gemini / Tavily / Wikipedia — used for generating or verifying content. Some prompts explicitly avoid passing email addresses to LLMs (see `Web-research.json` comment about GDPR safety), which helps reduce PII leakage.

6. Secrets & credentials
	- Workflows include credential references (Supabase API, Gmail OAuth2, OpenRouter, Tavily, Google API ids). These are stored as n8n credentials (not visible in plaintext in the JSON exports here), but ensure they remain in n8n credential storage and not checked into VCS.

7. Transport & exposure
	- Webhook endpoints are used to confirm subscriptions and to unsubscribe. These endpoints must be served over HTTPS and protected from enumeration/replay where possible. The confirmation flow uses `resumeUrl` tokens to bind confirmation — avoid exposing long-lived tokens in logs.

8. Logging & audit trails
	- There is no explicit logging node shown here; n8n's internal execution history may store inputs/outputs. Ensure sensitive fields (emails) are redacted in long-term logs or access-controlled.

GDPR compliance mapping (evidence + gaps)
---------------------------------------
- Lawful basis (consent): Evidence — Double opt-in implemented (`ConfirmSubscribe.json` sends confirmation; `Wait until confirmation` enforces it).
- Transparency (right to be informed): Gap — provide/update a public privacy notice describing data use and processors (Supabase, Gmail, LLM providers). Recommendation: host a `/privacy` page and link it in confirmation emails.
- Data minimization: Evidence — stored fields are limited; prompts avoid sending emails to LLMs.
- Purpose limitation: Evidence — workflows show a single purpose (newsletter delivery). Document this purpose in the privacy notice.
- Right to access / rectification: Partial — no explicit endpoint to fetch or edit stored user data via public API shown. Recommendation: add a `GET /manage-subscription?email=` secure endpoint or a preference UI that exposes current stored data and allows edits after verification.
- Right to erasure: Evidence — `Unsubscribe.json` deletes rows matching the email filter.
- Right to restriction / portability: Gap — no explicit export endpoint shown. Recommendation: implement an authenticated export (CSV/JSON) for a user after verification.
- Data retention: Gap — retention policy not defined. Recommendation: document retention periods and implement scheduled purging or archiving for inactive accounts.
- Data Processing Agreements (DPAs): Gap — third-party processors are used. Recommendation: obtain DPAs with Supabase, Gmail (Google Workspace), and any LLM vendors (OpenRouter, Tavily, Google) and keep records of processing activities (Article 30).

Threats & recommended mitigations
---------------------------------
- Unauthorized access to Supabase/Gmail credentials
  - Mitigation: store credentials in n8n credential manager, use environment-level secrets, rotate keys regularly, enable 2FA and IP-restriction on the service accounts.
- LLM data leakage (sending PII to external models)
  - Mitigation: strictly sanitize data before sending to any LLM; avoid including `EMail` or user identifiers in prompts; use pseudonymized identifiers when needed; prefer on-prem or DPA-backed LLM providers for sensitive tasks.
- Webhook replay or enumeration
  - Mitigation: require time-limited tokens for confirmation links, validate token signature or value server-side, use HTTPS and set short expiry for `resumeUrl` tokens.
- Insufficient logging/auditability
  - Mitigation: enable secure audit logging with redaction for PII, store consent timestamps and ip/user-agent for consent records.
- Data retention risks
  - Mitigation: implement retention schedule and automatic purge for unsubscribed or inactive users.

Operational / procedural recommendations
-------------------------------------
1. Add a small privacy notice and a link in the confirmation email (see `ConfirmSubscribe.json` email template) describing data collected and processors.
2. Maintain a record of processing activities (RoPA) including processors: Supabase, Gmail/Google, OpenRouter, Google Gemini, Tavily, Wikipedia plugin.
3. Execute DPAs with third parties where available, and document their security features (encryption at rest/transport, residency, access controls).
4. Restrict LLM prompts to non-PII contexts; where content generation requires user topics only, pass only the `Interests` field.
5. Implement or document a secure admin process for handling access to n8n credentials; do not export credentials into repo files.
6. Add endpoints or UI for data subject access/portability and rectification protected by verification (email token or login).

Checklist / Proof-of-Implementation (quick)
-----------------------------------------
- Double opt-in consent: Implemented — `ConfirmSubscribe.json` (email + wait for webhook).
- Deletion on request: Implemented — `Unsubscribe.json` deletes row by email.
- Data minimization: Implemented — only `EMail`, `Interests`, `Hours/timeInterval` stored.
- Email validation: Implemented — `HandleUserInfo.json` email check code node.
- No PII to LLMs (intended): Stated in `Web-research.json` prompts. Verify runtime to ensure no accidental PII is sent.

Next steps & evidence to gather
------------------------------
1. Confirm where n8n credentials are stored (n8n instance environment). Ensure they are not commited to VCS.
2. Obtain DPAs / security whitepapers from Supabase, Google (Gmail/Workspace), OpenRouter, Tavily.
3. Add a short Privacy Policy and a data subject request process (endpoints + verification).
4. Implement export endpoint for portability and a management endpoint for rectification.

Contact and revision history
----------------------------
Generated from the workflows in the repository: `Workflows/Chatbotsubscriber.json`, `Workflows/HandleUserInfo.json`, `Workflows/ConfirmSubscribe.json`, `Workflows/InterceptSubscribeTrigger.json`, `Workflows/PersonaMainLoop.json`, `Workflows/Unsubscribe.json`, `Workflows/Web-research.json`.

Last updated: 2026-06-03

Completed security measures (concise)
-----------------------------------
- **Double opt-in consent:** Implemented — `ConfirmSubscribe.json` sends confirmation email and `Wait until confirmation` enforces explicit consent.
- **Deletion on request (erasure):** Implemented — `Unsubscribe.json` triggers `unsubscribe-persona` webhook which deletes the `PersonaUserData` row matching the email.
- **Data minimization:** Implemented — only `EMail`, `Interests`, and scheduling metadata are persisted in `PersonaUserData`.
- **Email validation:** Implemented — `HandleUserInfo.json` performs RFC-5322 style validation before persistence.
- **Credential handling (practices):** Implemented — credentials are referenced as n8n credential entries (ensure they remain in n8n and out of VCS).
- **PII avoidance in LLM prompts:** Implemented (intended) — prompts documented to avoid sending `EMail` to external LLMs; runtime sanitization recommended.

Proof artifacts & how to produce them
------------------------------------
The repository shows implementation patterns; to produce verifiable proof artifacts for audits, collect the following from your runtime environment and include them in a secured evidence folder (not in VCS):

- **Consent records:** export n8n execution data (or database consent timestamps) for `ConfirmSubscribe` executions. Example Supabase query:

	SELECT email, created_at AS consent_timestamp
	FROM "PersonaUserData"
	WHERE created_at IS NOT NULL
	ORDER BY created_at DESC

- **Deletion proof:** run the deletion flow for a test email, then query Supabase before/after:

	-- before: SELECT count(*) FROM "PersonaUserData" WHERE email = 'test@example.com';
	-- call `Unsubscribe` webhook with test email
	-- after: SELECT count(*) FROM "PersonaUserData" WHERE email = 'test@example.com';

- **Credential storage evidence:** take a screenshot or export of your n8n credential entries (access-controlled) showing credentials exist only in n8n and not in repo.

- **Email verification logs:** capture the sent confirmation message headers from Gmail or send logs showing the `resumeUrl` token was delivered (redact token values in published evidence).

- **Prompt sanitization checks:** run a small set of inputs through the content-generation nodes and capture the request payloads sent to external LLMs, verifying no `EMail` fields are present.

- **DPAs & vendor docs:** collect DPA or security whitepaper links from Supabase, Google Workspace (Gmail), and each LLM vendor used (OpenRouter, Tavily, Google). Store copies/links in your records.

Notes on publishing evidence
---------------------------
- Do NOT commit secrets, raw tokens, or live logs with unredacted PII to VCS. Store audit evidence in a secured, access-controlled location (company drive, encrypted archive) and reference its availability in this document.
- For public-facing proof, publish redacted exports and an auditor statement describing how to reproduce the artifacts using the queries/steps above.

Error handling & resilience
---------------------------
To make the workflows reliable, observable, and safe under failure, implement the following across all nodes and integrations:

- **Input validation & sanitization:** validate and normalize all inbound fields (email syntax is already validated in `HandleUserInfo.json`). Also validate `Interests` and `timeInterval` formats and reject malformed inputs early.
- **Retries with backoff:** on transient network or API failures (Supabase, Gmail, LLMs), use exponential backoff with a capped retry count. Ensure idempotency where possible (use deduplication keys for writes).
- **Timeouts & graceful degradation:** set short timeouts for external calls. If an LLM or news-source times out, fallback to cached content, a reduced newsletter, or queue the job for retry.
- **Webhook verification & replay protection:** validate signatures or tokens on inbound webhooks, enforce short token expiry, and store used tokens to prevent replay.
