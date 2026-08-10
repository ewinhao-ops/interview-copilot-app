---
name: boss-resume-ingest
description: Use only when platform rules clearly permit it and all required authorizations and lawful bases are in place, to sanitize candidate information, normalize it into structured JSON, and ingest it into the Interview Workbench. This source-available template does not grant permission to access BOSS Zhipin or any other platform.
---

# BOSS Resume Ingest

This desensitized skill is a technical example for importing candidate material into the Interview Workbench. It may be used with a third-party platform only when that platform clearly permits the access method and all required authorizations and lawful bases are in place.

## Legal and Platform Permission Gate

- This template is independent and is not affiliated with, authorized by, endorsed by, or sponsored by BOSS Zhipin.
- Authorization from the account holder and the ability to view a page are necessary but may not be sufficient. They do not grant platform permission to automate, copy, transfer, or reuse content.
- Before touching a third-party platform, check its current terms and obtain any permission they require. If browser control, third-party tools, automation, or data transfer is not clearly permitted, stop and use a platform-provided export/API or candidate-supplied material instead.
- Read and follow the repository's `LICENSE`, `NOTICE`, and `DISCLAIMER.md`. This skill does not provide legal or compliance approval.

## Non-Negotiables

- Operate only where the platform clearly permits the access method and the account holder, candidate, employer, and other relevant parties have provided all authorizations required by law and contract.
- Do not bypass platform controls, paywalls, rate limits, login checks, anti-bot checks, or access restrictions.
- Do not scrape in bulk. Process one visible candidate conversation or resume page at a time unless the user provides a compliant export.
- Do not store raw screenshots, page dumps, cookies, tokens, phone numbers, WeChat IDs, or platform identifiers in the repository.
- Redact or omit sensitive personal data unless the user explicitly needs it for the recruiting workflow and the target system is private.
- If a page contains private or irrelevant messages, extract only the resume and recruiting decision fields needed by the workbench.

## Required Setup

Before using this skill, confirm:

1. The workbench is running locally or remotely.
2. `INGEST_TOKEN` is configured if using `POST /api/candidates`.
3. The platform's current rules clearly permit the proposed access method, or the platform has provided the required permission.
4. A lawful basis exists for every planned collection, transfer, storage, AI analysis, recording, and retention step, with notice and consent where required.
5. The user has chosen whether to ingest into SQLite directly through the API or into the legacy Feishu bridge script.

## Desensitization Rules

Use these default redactions unless the user's private deployment requires the original values:

- Name: keep display name if needed for recruiting, otherwise replace with `候选人A`.
- Phone, WeChat, email, ID numbers: omit or replace with `[REDACTED_CONTACT]`.
- Company names from prior employers: keep only when relevant to experience assessment; otherwise replace with `某公司`.
- School names: keep education level and major; redact school name if not necessary.
- URLs, attachments, cloud-drive links: store as `[REDACTED_LINK]` unless already approved for the private system.
- Chat timestamps and message metadata: omit unless they affect next-step timing.
- Salary expectations and city preferences: keep only as normalized fields such as `expectedSalaryRange` and `expectedCity`.
- Internal company names, Feishu base URLs, tenant IDs, app tokens, table IDs, local paths, and operator names: never hard-code in public files.

## Workflow

1. Open the page only after the Legal and Platform Permission Gate above has been satisfied.
2. Identify the current candidate and role being processed.
3. Extract visible resume facts:
   - `bossName`
   - `name` if explicitly available and allowed
   - `role`
   - `currentLocation`
   - `collectedDate`
   - `basicInfo`
   - `jobIntent`
   - `workHistory`
   - `projectHistory`
   - `education`
   - `skills`
   - `works`
   - `selfDescription`
   - `contactClues`
   - `salaryLocationAvailability`
   - `nextStep`
4. Normalize the result into JSON. Keep long resume text under `resumeText` only after applying redaction.
5. Ask for confirmation before writing if the user has not already authorized ingestion.
6. Ingest through one of these paths:
   - Preferred: `POST /api/candidates` with `Authorization: Bearer $INGEST_TOKEN`.
   - Legacy bridge: `node scripts/upsert-boss-resume-to-feishu-library.mjs --write --json '<json>'`.
7. Verify the candidate appears in the workbench and report the created/updated candidate name, role, and next step.

## API Ingest Shape

Use this shape for the preferred API path:

```json
{
  "bossName": "候选人A",
  "name": "候选人A",
  "role": "AI应用工程师",
  "currentLocation": "城市",
  "collectedDate": "YYYY-MM-DD",
  "resumeText": "脱敏后的简历摘要",
  "source": "BOSS",
  "invitationStatus": "uninvited",
  "currentStage": "intake"
}
```

Send it with:

```bash
curl -X POST "$WORKBENCH_URL/api/candidates" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $INGEST_TOKEN" \
  --data @candidate.json
```

## Quality Bar

Before finishing, check:

- The candidate has no raw phone, WeChat, email, ID number, token, cookie, or private URL in files intended for GitHub.
- The JSON contains enough evidence for AI screening to generate a useful assessment.
- The role is normalized to the workbench's position taxonomy.
- The next action is explicit: wait, request material, invite async interview, schedule second interview, or reject.
- The user can reproduce the workflow from the written steps without relying on hidden local files.
