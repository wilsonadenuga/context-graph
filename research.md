# Postman AI-Ready API Rules (draft v0.2)

Nov 25, 2026 · @Tunmii

## 1. How to read this

These rules help make APIs easier for AI agents to understand and use. They come from [Postman's guide to AI-ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf).

Rules POS-001 to POS-015 are about the API's documentation (the OpenAPI spec). Rules POS-016 to POS-033 are about the API itself and how the team builds and runs it.

**Severity**

- **Must:** has to be fixed.
- **Should:** fix it unless there's a good reason not to.
- **Could:** worth doing, but optional.

Only Must issues fail the pipeline. The tool labels Must, Should and Could as error, warning and suggestion.

The severity levels and examples are proposed, not defined by Postman.

## 2. Rules for the uplift tool

**15 rules: 3 Must, 8 Should and 4 Could.**

These rules can be checked in the OpenAPI spec, and better docs would fix them. The examples use OpenAPI 3.1.

| ID | Severity | Rule | Source |
|---|---|---|---|
| POS-001 | Must | The spec must be a valid OpenAPI 3.x document. | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-002 | Should | Every operation should have a unique, meaningful `operationId`. | [Section 1 (page 4), section 3 (page 5), section 4 (pages 6–7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-003 | Must | The spec must define its security schemes (how to authenticate) and which ones each operation needs. | [Section 1, page 4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-004 | Should | Every parameter should have a type and a description. If the value must look a certain way, like a date or a UUID, the spec should say so using `format` or `pattern`. | [Section 1, pages 3–4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-005 | Should | The spec should define the content type and a schema with typed properties for every request and successful response. | [Section 1 (pages 3–4), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-006 | Could | Schemas could include realistic examples. | [Section 1 (page 3), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-007 | Should | The spec should list the errors each operation can return, each with a description and a schema. | [Section 1 (page 3), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3) |
| POS-008 | Should | The spec should use one consistent format for all error responses, preferably RFC 9457. | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-009 | Could | Validation errors could name the field, what was expected and what was received. They must not echo back personal data. | [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-010 | Could | The spec could show when one operation's output is another's input. | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-011 | Must | Every operation must have a description that clearly says what the operation does. | [Section 1 (page 4), section 4 (pages 6–7), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-012 | Should | The spec should document rate limits. | [Section 1 (page 4), section 7 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-013 | Should | The spec should clearly state which API version it describes. | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-014 | Could | The spec could include a clear description of the API and tags that group related operations. | [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10) |
| POS-015 | Should | Response schemas should follow one standard format across the whole spec. | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |

### Examples

**POS-001**

Good:

```yaml
openapi: 3.1.0
info:
  title: User Preferences API
  version: 1.2.0
paths:
  /users:
    get:
      responses:
        '200':
          description: A list of users
```

Bad:

```yaml
swagger: '2.0'
info:
  title: User Preferences API
  version: 1.2.0
```

**POS-002**

Good:

```yaml
get:
  operationId: getUserPreferences
```

Bad:

```yaml
get:
  operationId: op1
```

**POS-003**

Good:

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
security:
  - bearerAuth: []
```

Bad:

```yaml
info:
  description: Send your token in the Authorization header.
```

**POS-004**

Good:

```yaml
- name: userId
  in: path
  required: true
  description: The user's unique ID
  schema:
    type: string
    format: uuid
```

Bad:

```yaml
- name: userId
  in: path
  required: true
  schema:
    type: string
```

**POS-005**

Good:

```yaml
'200':
  description: The user's preferences
  content:
    application/json:
      schema:
        type: object
        properties:
          theme:
            type: string
          notifications:
            type: boolean
```

Bad:

```yaml
'200':
  description: OK
```

**POS-006**

Good:

```yaml
theme:
  type: string
  examples:
    - dark
```

Bad:

```yaml
theme:
  type: string
```

**POS-007**

Good:

```yaml
'401':
  description: Not signed in
  content:
    application/problem+json:
      schema:
        $ref: '#/components/schemas/Problem'
'404':
  description: No user with this ID
  content:
    application/problem+json:
      schema:
        $ref: '#/components/schemas/Problem'
```

Bad:

```yaml
'200':
  description: The user's preferences
```

**POS-008**

Good:

```yaml
Problem:
  type: object
  properties:
    type:
      type: string
    title:
      type: string
    status:
      type: integer
    detail:
      type: string
```

Bad:

```yaml
NotFoundError:
  type: object
  properties:
    error:
      type: string
ValidationError:
  type: object
  properties:
    message:
      type: string
    code:
      type: integer
```

**POS-009**

Good:

```yaml
'400':
  description: The request has invalid fields
  content:
    application/problem+json:
      example:
        title: Invalid request
        status: 400
        errors:
          - pointer: '#/theme'
            detail: Theme must be light or dark
            expected: light or dark
            received: blue
```

Bad:

```yaml
'400':
  description: Bad request
  content:
    application/json:
      example:
        error: Invalid request
```

**POS-010**

Good:

```yaml
'201':
  description: The user was created
  links:
    getUser:
      operationId: getUser
      parameters:
        userId: $response.body#/id
```

Bad:

```yaml
'201':
  description: The user was created
```

**POS-011**

Good:

```yaml
get:
  operationId: getUserPreferences
  description: Gets the saved preferences for one user, found by their user ID.
```

Bad:

```yaml
get:
  operationId: getUserPreferences
  description: User endpoint
```

**POS-012**

Good:

```yaml
'429':
  description: Too many requests. The limit is 100 requests per minute per client.
```

Bad:

```yaml
'429':
  description: Too many requests
```

**POS-013**

Good:

```yaml
info:
  title: User Preferences API
  version: 1.2.0
servers:
  - url: https://api.example.gov.uk/v1
```

Bad:

```yaml
info:
  title: User Preferences API
  version: latest
servers:
  - url: https://api.example.gov.uk
```

**POS-014**

Good:

```yaml
info:
  title: User Preferences API
  version: 1.2.0
  description: Read and change a user's saved preferences.
tags:
  - name: Preferences
    description: A user's saved settings
```

Bad:

```yaml
info:
  title: User Preferences API
  version: 1.2.0
```

**POS-015**

Good:

```yaml
UserList:
  type: object
  properties:
    items:
      type: array
    nextPageToken:
      type: string
GroupList:
  type: object
  properties:
    items:
      type: array
    nextPageToken:
      type: string
```

Bad:

```yaml
UserList:
  type: object
  properties:
    items:
      type: array
GroupList:
  type: object
  properties:
    data:
      type: array
    total:
      type: integer
```

## 3. Rules outside the uplift tool

**18 rules: 12 Should and 6 Could.**

These rules need live API testing, changes to the API itself, or team practices. Some, like path names, show up in the spec, but only changing the API fixes them.

| ID | Severity | Rule | Good example | Bad example | Source |
| --- | --- | --- | --- | --- | --- |
| POS-016 | Should | Paths should describe resources, not actions, and use the correct HTTP methods. | Updating preferences uses the resource path and the right method: `PUT /users/{userId}/preferences` | `POST /users/{userId}/update-preferences` | [Section 4, pages 6–7](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-017 | Should | Field names should follow one naming convention, and the same thing should always have the same name. | The user's ID has the same name in every response: `userId` | `user_id` in one response and `uid` in another | [Section 4 (pages 6–7), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-018 | Should | The live API should return the same response shape every time for the same request. | The address always comes back as one nested object: `address: {street, city, postcode}` | `address` is nested in one response and split into separate `street` and `city` fields in another | [Section 5, pages 7–8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=7) |
| POS-019 | Should | The API should not fail silently or return misleading success responses. | A failure returns an error code and an error body: `422` with `application/problem+json` | `200 OK` with `{"status": "failed"}` inside | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-020 | Should | Every available endpoint should be included in the spec. | Every route in the API gateway has a matching path in the spec | The gateway has `/users/export`, but the spec doesn't mention it | [Section 6, page 9](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=9) |
| POS-021 | Should | Errors from the live API should explain what went wrong and how to fix it. | Sending `pageSize=500` returns a `400` naming the field, the allowed range (1 to 100) and the value sent | Sending `pageSize=500` returns a `400` that just says "Bad request" | [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-022 | Should | The API should respond quickly and reliably, including during repeated requests. | Responses come back quickly, well inside an agent's timeout | Responses take 5–10 seconds, so agents time out | [Section 7, page 9](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=9) |
| POS-023 | Should | One central spec should be available at a known location. | Agents can fetch the spec from a known address: `https://api.example.gov.uk/v1/openapi.json` | The spec is only a file on a developer's laptop | [Section 1 (page 4), section 3 (page 5)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4) |
| POS-024 | Could | Ready-to-run examples could demonstrate common API workflows. | A ready-to-run set for "create a user, then update their preferences" | No sample requests or workflows | [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-025 | Could | The API could be listed in an API catalogue with a verified owner. | Listed in an API catalogue with a description, tags and a named owning team | The API is only known through word of mouth | [Section 8, pages 10–11](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10) |
| POS-026 | Should | Automated tests should check that the live API matches its spec. | CI runs tests against the live API that fail when a response doesn't match the spec's schema or status codes | The spec says the response has `userId`, but the live API sends `user_id`, and nobody notices | [Section 2 (page 5), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-027 | Should | API changes should be tracked and breaking changes identified before release. | CI compares each spec change with the last release and flags breaking changes, like a removed field | A field is removed from a response without warning, and agents using it break | [Section 2 (page 5), section 4 (page 7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-028 | Should | Older API versions should remain available during an agreed transition period. | `/v1` keeps working for six months after `/v2` is released | `/v1` is switched off the day `/v2` goes live | [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-029 | Should | The API should be monitored for performance, errors and downtime. | Dashboards and alerts for response times, error rates and unexpected response shapes | Nobody knows responses have slowed to 8 seconds until users complain | [Section 2 (page 5), section 7 (page 10)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5) |
| POS-030 | Could | A mock server could allow testing before the live API is ready. | A mock server returns the spec's examples, so an agent can be tried out before the backend is built | Agents can't be tried until the backend is finished | [Section 5 (page 8), section 7 (page 10)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8) |
| POS-031 | Could | The API could be tested with AI agents using realistic tasks and workflows. | An agent is given a task in plain English, like "update this user's preferences", and the team reviews where it went wrong | The API is only tested by people, so agent problems show up in production | [Section 3 (page 6), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-032 | Could | Human-readable docs could be generated from the spec, so the two stay aligned. | The docs site is rebuilt from the spec on every release | Docs are written by hand in a wiki and no longer match the spec | [Section 3 (page 6), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6) |
| POS-033 | Could | API design rules could be checked automatically during development. | A linter runs the team's design rules on every commit | Design rules are only checked by eye in code review | [Section 4, page 7](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=7) |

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