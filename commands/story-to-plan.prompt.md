---
description: "Transform a user story into a structured implementation plan with backend, frontend, test, and risk sections"
argument-hint: "Paste the user story here"
agent: "agent"
---

Transform the user story below into a practical implementation plan. If no user story was provided, ask for one before continuing.

---

Respond using exactly these four sections. Be concrete and specific — avoid generic advice.

## Backend Changes

List the routes, controllers, database queries, or schema changes needed. For each item, include:
- What needs to be added or modified
- Which file(s) are affected
- Any auth/permission requirements

## Frontend Changes

List the UI components, API calls, or state changes needed. For each item, include:
- What needs to be added or modified
- Which file(s) are affected
- Any navigation or layout impact

## Test Strategy

List what needs to be tested. Cover:
- Unit or integration tests for backend logic
- Frontend tests (component or E2E) for key flows
- Any existing tests that need to be updated

## Risk Checks

Flag anything that could go wrong or needs extra care:
- Security concerns (auth bypass, input validation, data exposure)
- Regression risk on existing features
- Edge cases or missing requirements in the story
- Dependencies on other work or external systems
