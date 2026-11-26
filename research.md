# Postman AI-Ready API Rules (draft v0.2)

Nov 25, 2026 · @Tunmii

## 1. How to read this

These rules help make APIs easier for AI agents to understand and use. They come from [Postman's guide to AI-ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf).

Rules POS-001 to POS-015 are about the API's documentation (the OpenAPI spec). Rules POS-016 to POS-033 are about the API itself and how the team builds and runs it.

**Severity**

- **Error:** must be fixed.
- **Warning:** should be fixed.
- **Suggestion:** recommended improvement.

These severity levels are proposed, not defined by Postman.

## 2. Rules for the uplift tool

**15 rules: 2 Errors, 8 Warnings and 5 Suggestions.**

These rules can be checked in the OpenAPI spec, and better docs would fix them.

| ID | Severity | Rule | Good example | Bad example | Source |
| --- | --- | --- | --- | --- | --- |
| POS-001 | Error | The spec must be a valid OpenAPI document. | The spec file passes an OpenAPI validator with no errors: `openapi: 3.1.0` | A spec that fails validation, or a Word document instead of a spec | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-002 | Warning | Every operation should have a unique, meaningful `operationId`. | Each operation has a clear name: `operationId: getUserPreferences` | `operationId: op1`, or no `operationId` at all | [Section 1 (page 4), section 3 (page 5), section 4 (pages 6–7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-003 | Error | The spec must define its security schemes (how to authenticate) and which ones each operation needs. | The sign-in method is defined once, and each operation says it needs it: `oauth2` under `components.securitySchemes`, and `security: [{oauth2: [preferences:read]}]` on each operation | No `securitySchemes`, so an agent doesn't know how to sign in | [Section 1, page 4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-004 | Warning | Every parameter should have a type and a description. If the value must look a certain way, like a date or a UUID, the spec should say so using `format` or `pattern`. | The `userId` input says it's a UUID and what it's for: `type: string`, `format: uuid`, `description: The user's unique ID` | `userId`: `type: string`, with no format and no description | [Section 1, pages 3–4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-005 | Warning | The spec should define the content type and a schema with typed properties for every request and successful response. | The `200` response is `application/json` and points to a named schema with typed properties: `$ref: '#/components/schemas/UserPreferences'`, where `theme` is `type: string` and `notifications` is `type: boolean` | A `200` response with no content type and no schema, just `description: OK` | [Section 1 (pages 3–4), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-006 | Suggestion | Schemas should include realistic examples. | Each property shows a realistic value: `theme`: `type: string`, `example: dark` | `theme`: `type: string`, with no example, so an agent guesses what real values look like | [Section 1 (page 3), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-007 | Warning | The spec should list the errors each operation can return, each with a description and a schema. | `GET /users/{userId}` lists every error it can return: `401` (not signed in), `404` (no user with this ID) and `500` (server error), each with a schema | Only `200` is listed, so every error is a surprise | [Section 1 (page 3), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-008 | Warning | The spec should use one consistent format for all error responses, preferably RFC 9457. | Every error uses the same layout: `application/problem+json` with `$ref: '#/components/schemas/Problem'` | One error returns `{"error": "Not found"}` and another returns `{"message": "Invalid", "code": 1}` | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-009 | Suggestion | Validation errors should name the field, what was expected and what was received, without echoing back personal data. | The error names the field, what was allowed and what was sent: `"errors": [{"pointer": "#/pageSize", "detail": "Too large", "expected": "integer 1 to 100", "received": "500"}]` | `{"error": "Invalid request"}`, with no clue which field was wrong | [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-010 | Suggestion | The spec should show when one operation's output is another's input. | After creating a user, the spec says the new `id` is used to get that user: `links` → `getUser` with `userId: $response.body#/id` | Nothing says the `id` from `POST /users` is the `{userId}` in `GET /users/{userId}` | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-011 | Suggestion | Operation descriptions should explain what they do, what they need and what they return. | The description says what it does, needs and returns: "Returns the saved preferences for one user, found by user ID. Returns 404 if the user doesn't exist." | `description: User endpoint` | [Section 1 (page 4), section 4 (pages 6–7), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-012 | Warning | The spec should document rate limits. | The spec states the limit: "Limit: 100 requests per minute per client. Over the limit returns 429." | No limit mentioned, so an agent only finds out when it gets a `429` | [Section 1 (page 4), section 7 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-013 | Warning | The spec should clearly state which API version it describes. | The spec states its version, and the URL includes it: `info.version: 1.2.0`, `https://api.example.gov.uk/v1` | No `info.version` and no version in the URL | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-014 | Suggestion | The spec should include a clear description of the API and tags that group related operations. | The spec says what the API is for and groups related operations: `info.description: Read and change user preferences`, `tags: [{name: Preferences, description: A user's saved settings}]` | No `info.description` and no `tags`, so every operation sits in one long list | [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10) |
| POS-015 | Warning | Response schemas should follow one standard format across the whole spec. | Every list response uses the same shape, like `{items, nextPageToken}` | One list returns `{items: [...]}` and another returns `{data: [...], total: 5}` | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |

## 3. Rules outside the uplift tool

**18 rules: 12 Warnings and 6 Suggestions.**

These rules need live API testing, changes to the API itself, or team practices. Some, like path names, show up in the spec, but only changing the API fixes them.

| ID | Severity | Rule | Good example | Bad example | Source |
| --- | --- | --- | --- | --- | --- |
| POS-016 | Warning | Paths should describe resources, not actions, and use the correct HTTP methods. | Updating preferences uses the resource path and the right method: `PUT /users/{userId}/preferences` | `POST /users/{userId}/update-preferences` | [Section 4, pages 6–7](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-017 | Warning | Field names should follow one naming convention, and the same thing should always have the same name. | The user's ID has the same name in every response: `userId` | `user_id` in one response and `uid` in another | [Section 4 (pages 6–7), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-018 | Warning | The live API should return the same response shape every time for the same request. | The address always comes back as one nested object: `address: {street, city, postcode}` | `address` is nested in one response and split into separate `street` and `city` fields in another | [Section 5, pages 7–8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=7) |
| POS-019 | Warning | The API should not fail silently or return misleading success responses. | A failure returns an error code and an error body: `422` with `application/problem+json` | `200 OK` with `{"status": "failed"}` inside | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-020 | Warning | Every available endpoint should be included in the spec. | Every route in the API gateway has a matching path in the spec | The gateway has `/users/export`, but the spec doesn't mention it | [Section 6, page 9](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=9) |
| POS-021 | Warning | Errors from the live API should explain what went wrong and how to fix it. | Sending `pageSize=500` returns a `400` naming the field, the allowed range (1 to 100) and the value sent | Sending `pageSize=500` returns a `400` that just says "Bad request" | [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-022 | Warning | The API should respond quickly and reliably, including during repeated requests. | Responses come back quickly, well inside an agent's timeout | Responses take 5–10 seconds, so agents time out | [Section 7, page 9](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=9) |
| POS-023 | Warning | One central spec should be available at a known location. | Agents can fetch the spec from a known address: `https://api.example.gov.uk/v1/openapi.json` | The spec is only a file on a developer's laptop | [Section 1 (page 4), section 3 (page 5)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-024 | Suggestion | Ready-to-run examples should demonstrate common API workflows. | A ready-to-run set for "create a user, then update their preferences" | No sample requests, so agents work out the steps by trial and error | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-025 | Suggestion | The API should be listed in an API catalogue with a verified owner. | Listed in an API catalogue with a description, tags and a named owning team | The API is only known through word of mouth | [Section 8, pages 10–11](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10) |
| POS-026 | Warning | Automated tests should check that the live API matches its spec. | CI runs tests against the live API that fail when a response doesn't match the spec's schema or status codes | The spec says the response has `userId`, but the live API sends `user_id`, and nobody notices | [Section 2 (page 5), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-027 | Warning | API changes should be tracked and breaking changes identified before release. | CI compares each spec change with the last release and flags breaking changes, like a removed field | A field is removed from a response without warning, and agents using it break | [Section 2 (page 5), section 4 (page 7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-028 | Warning | Older API versions should remain available during an agreed transition period. | `/v1` keeps working for six months after `/v2` is released | `/v1` is switched off the day `/v2` goes live | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-029 | Warning | The API should be monitored for performance, errors and downtime. | Dashboards and alerts for response times, error rates and unexpected response shapes | Nobody knows responses have slowed to 8 seconds until users complain | [Section 2 (page 5), section 7 (page 10)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-030 | Suggestion | A mock server should allow testing before the live API is ready. | A mock server returns the spec's examples, so an agent can be tried out before the backend is built | Agents can't be tried until the backend is finished | [Section 5 (page 8), section 7 (page 10)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-031 | Suggestion | The API should be tested with AI agents using realistic tasks and workflows. | An agent is given a task in plain English, like "update this user's preferences", and the team reviews where it went wrong | The API is only tested by people, so agent problems show up in production | [Section 3 (page 6), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-032 | Suggestion | Human-readable docs should be generated from the spec, so the two stay aligned. | The docs site is rebuilt from the spec on every release | Docs are written by hand in a wiki and no longer match the spec | [Section 3 (page 6), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-033 | Suggestion | API design rules should be checked automatically during development. | A linter, like the uplift tool, runs the team's design rules on every commit | Design rules are only checked by eye in code review | [Section 4, page 7](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=7) |

## 4. How the uplift tool works

The uplift tool checks the OpenAPI spec against rules POS-001 to POS-015. It should:

1. Validate the spec.
2. Check each rule and find missing or unclear information.
3. Suggest a fix for each finding.
4. Let the developer accept the fix, reject it or ask why.
5. Write accepted fixes to the spec.

The tool must not invent missing API information, such as rate limits or error codes. Where only the team knows the answer, it should ask the developer.

## 5. Important distinction

A well-documented API isn't automatically AI-ready. Three things matter:

- **Specification:** can the agent understand the API?
- **Runtime:** does the API behave as expected?
- **Agent usability:** can the agent complete tasks with it?

The uplift tool covers the first. The other two need testing against the live API, including the agentic test.

## 6. Sources

- [Postman, The Developer's Guide to AI-Ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf)
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)