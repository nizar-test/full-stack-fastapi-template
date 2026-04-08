---
name: qa
description: >
  Run QA tests for FullStackFastAPITemplate. Analyzes git diff to determine affected areas,
  runs configured test flows with multiple personas, and generates diff-targeted tests.
  Uses agent-browser for web testing, curl for API testing.
  Use when testing PRs, releases, or smoke testing environments.
---

# QA Orchestrator

**SCOPE: This skill performs manual/functional QA only -- verifying that the application actually works by interacting with it as a real user would (browser, API calls). Do NOT run or report on CI checks, linting, ESLint, typecheck, unit tests, or any static analysis. Those are handled by separate workflows.**

## Step 1: Load Configuration

Read `.factory/skills/qa/config.yaml` for environment URLs, credentials, personas, and app definitions.

## Step 2: Determine Target Environment

Use the `default_target` from config unless the user specifies a different environment.
Respect any environment restrictions.

Default target is **local** -- the agent must start the dev servers before testing.

### Starting Local Dev Environment

The project uses Docker Compose. To start the full local environment:

```bash
docker compose up -d
```

This starts: PostgreSQL (db), Mailcatcher, backend (FastAPI on port 8000), frontend (Vite on port 5173), and runs prestart (migrations + seed data).

Wait for all services to be healthy before testing. Verify:
- Backend: `curl -f http://localhost:8000/api/v1/utils/health-check/`
- Frontend: `curl -f http://localhost:5173`
- Mailcatcher: `curl -f http://localhost:1080`

If Docker Compose is not available (e.g., CI without Docker), start services individually:
1. Ensure PostgreSQL is running and configured
2. `cd backend && fastapi dev app/main.py` (backend on port 8000)
3. `cd frontend && bun run dev` (frontend on port 5173)

## Step 3: Analyze Git Diff

Run `git diff` (or `git diff origin/master...HEAD` for PRs) to determine what changed. Map changed files to apps using the path_patterns in config.yaml:

- `frontend/**` → frontend app → use qa-web sub-skill
- `backend/**` → backend app → use qa-backend sub-skill

Files that don't match ANY app's path_patterns (e.g., `.factory/skills/**`, `docs/**`, `.github/**`, config files) are NOT associated with any app. Do NOT run app test flows for them.

For each affected app:
- Run ONLY that app's flows from its sub-skill
- Generate ADDITIONAL targeted tests based on the specific changes in the diff

For apps NOT affected by the diff:
- Do NOT load or run their sub-skill. Do NOT run their flows. Do NOT run their pre-flight checks.

If NO app is affected by the diff (e.g., docs-only, CI-only, or config-only changes), report as INCONCLUSIVE: "No app code changed -- QA not applicable for this diff."

## Step 4: Pre-flight Checks (app-specific only)

Run pre-flight checks ONLY for the apps affected by the diff:

**For frontend (qa-web):**
- Verify frontend dev server is responding at http://localhost:5173
- Verify backend API is responding at http://localhost:8000/api/v1/utils/health-check/

**For backend (qa-backend):**
- Verify backend API is responding at http://localhost:8000/api/v1/utils/health-check/
- Verify database is accessible (the health check confirms this)

**For email-related flows:**
- Verify Mailcatcher is responding at http://localhost:1080

If a pre-flight check fails, report it as BLOCKED with the specific error and remediation steps -- but still proceed with other affected apps.

## Step 5: Execute Diff-Relevant Flows Only

For each app that IS affected by the diff, read its sub-skill:
- Frontend: `.factory/skills/qa-web/SKILL.md`
- Backend: `.factory/skills/qa-backend/SKILL.md`

The sub-skill contains a MENU of available test flows. You must:

1. Read the diff carefully and identify which flows are relevant to the change
2. Run those flows PLUS any adjacent flows that verify the change integrates correctly
3. Do NOT run completely unrelated flows
4. If no existing flow covers the change, write a NEW ad-hoc test that directly verifies the changed behavior
5. Do NOT run unit tests, lint, typecheck, or any automated test suite

## Step 6: Evidence Capture

After each significant test step, capture evidence.

For web apps (agent-browser):
- Use `agent-browser snapshot` to capture the page's accessibility tree as text evidence
- Save screenshot files to `./qa-results/$RUN_ID/`
- Do NOT embed `![image](url)` markdown in the report -- reference filenames for downloadable artifacts

For API testing (curl):
- Capture request/response pairs as evidence
- Include status codes, response bodies (truncated if large)

Evidence quality rules:
- Focus on the RELEVANT content
- Label each snapshot clearly: what it shows and why it matters
- NEVER embed broken image links -- use text evidence instead
- The workflow uploads all files in `./qa-results/` as a downloadable artifact

## Step 7: Test Quality Gate

1. CHANGE-SPECIFIC FIRST. At least half your tests should directly verify the new/changed feature.
2. INTEGRATION TESTS ARE VALID. Tests verifying the change integrates correctly with existing features are good.
3. NO UNRELATED FLOWS. Do NOT test features completely unrelated to the diff.
4. NO AUTOMATED TEST SUITES. Do NOT run pytest, playwright, or any CI-style checks.
5. NEGATIVE TESTS. Include at least 1 test verifying error handling or boundary conditions.
6. INTERACTIVE TESTING. Test by actually interacting with the app.
7. INCONCLUSIVE IF UNSURE. If you cannot articulate what the PR changes, mark as INCONCLUSIVE.

## Step 8: Handle Failures

**Never silently skip a flow.** If a flow cannot complete, report it as BLOCKED with what was tried and how the user can fix it. Then continue to the next flow.

## Step 9: Generate Report

Generate the report at `./qa-results/<RUN_ID>/report.md` using `.factory/skills/qa/REPORT-TEMPLATE.md`.

Rules:
- Start with `## QA Report` heading followed by the test results table
- Result column MUST use emojis: :white_check_mark: PASS, :x: FAIL, :no_entry: BLOCKED, :warning: FLAKY, :grey_question: INCONCLUSIVE
- Keep it CONCISE
- Do NOT include setup steps as test rows -- only report user-facing behavior verification
- Put ALL evidence in a single collapsed `<details>` block

## Step 10: Suggest Skill Updates (Failure Learning)

After generating the report, check if any BLOCKED or FAIL results revealed new testing environment insights. Include a "Suggested Skill Updates" table in the report if warranted.

Format:

### Suggested Skill Updates (N issues found)

| # | Severity | File | Issue | Fix Prompt |
|---|----------|------|-------|------------|

Severity levels:
- `🔴 Breaking` -- Causes test failures every run
- `🟡 Degraded` -- Causes intermittent failures
- `🔵 Info` -- New knowledge for future runs

Do NOT suggest updates for failures already in Known Failure Modes or expected behavior changes from the PR. If no new insights, omit this section.
