# Unified API Documentation Standard (draft v0.1)

Dec 2, 2026 · @Tunmii

## 1. How the rules were combined

The three rule sets come down to **29 rules: 6 Must, 22 Should and 1 Could**. Where they disagree, Northstar wins, because it's DWP's own standard and the one DWP teams already answer to. Where Northstar says nothing, GOV.UK comes next as the cross-government standard, then Postman's guide.

| Order | Source | Rules | Short name used below |
| --- | --- | --- | --- |
| 1 | Northstar, DWP's engineering standards | NS-001 to NS-021 | NS |
| 2 | [GOV.UK API technical and data standards](https://www.gov.uk/guidance/gds-api-technical-and-data-standards) | Rules 1 to 9 on the GOV.UK rules page | GOV |
| 3 | [Postman, The Developer's Guide to AI-Ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf) | POS-001 to POS-018 | POS |

There is one exception. Northstar asks for RFC 7807, which has been replaced by [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html), so the standard uses RFC 9457 (see Conflicts).

Severity works as before: Must fails the pipeline, Should is a warning, and Could is a suggestion.

## 2. The unified rules

Rules are grouped by category, so each category's rules follow each other. **Sources** lists the matching rules in all three sources. The first one is where the wording comes from.

| Category | The question it answers |
| --- | --- |
| Completeness | Is everything documented? |
| Validation | Is the spec valid, and does it use HTTP correctly? |
| Schema | Is the data defined properly? |
| Security | Is access defined, and nothing leaked? |
| Errors | Can a consumer understand and recover from an error? |
| Clarity | Can a person or an agent understand it? |

| ID | Rule | Category | Severity | Sources |
| --- | --- | --- | --- | --- |
| API-001 | The API description should say what the API does, who it's for, how to get started and get access, and where to get help. | Completeness | Should | GOV-2, GOV-6 |
| API-002 | The spec should list the web address of the live API and of any test version. | Completeness | Should | GOV-1 |
| API-003 | Documentation should describe the API versioning approach. | Completeness | Should | NS-019, GOV-2 |
| API-004 | Documentation should provide migration guidance for breaking changes where applicable. | Completeness | Should | NS-020, GOV-8 |
| API-005 | Documentation should describe rate limits, how they are applied and how consumers should handle rate-limit responses. | Completeness | Should | NS-018, POS-017, GOV-7 |
| API-006 | The spec should say how long responses can be reused (cached). | Completeness | Should | GOV-7 |
| API-007 | Operations that return multiple resources should document pagination behaviour where supported. | Completeness | Should | NS-016 |
| API-008 | Operations that return multiple resources should document the available filtering and sorting parameters and their effect on results. | Completeness | Should | NS-017 |
| API-009 | Documentation for batch operations should explain whether requests succeed as a single unit or can succeed and fail on a per-item basis. | Completeness | Should | NS-021 |
| API-010 | The spec could show when one operation's output is another's input. | Completeness | Could | POS-009 |
| API-011 | The spec must use OpenAPI 3.1 or later and include API metadata, including title, version and description. | Validation | Must | NS-001, POS-001, POS-003, POS-004, GOV-1, GOV-2 |
| API-012 | Resource paths should follow consistent REST conventions. | Validation | Should | NS-013, POS-007 |
| API-013 | Resource URLs should use path parameters for required identifiers and query parameters for filtering, sorting and pagination. | Validation | Should | NS-014, POS-007 |
| API-014 | HTTP methods should be used according to their intended purpose. | Validation | Should | NS-015, POS-007 |
| API-015 | HTTP status codes should be used according to their intended purpose. | Validation | Should | Ours, POS-015 |
| API-016 | Every parameter, request body and successful response must have a schema and an example. Examples must contain valid data that matches the schema. | Schema | Must | NS-005, NS-010, POS-010, GOV-4 |
| API-017 | Schemas should follow consistent conventions for data types and formats. | Schema | Should | NS-012, GOV-4 |
| API-018 | Parameters and schema fields should use descriptive and consistent naming conventions, in snake_case. | Schema | Should | NS-011, POS-013 |
| API-019 | Response schemas should follow one standard format across the whole spec. | Schema | Should | POS-012 |
| API-020 | The spec must define how protected operations are authenticated and any required scopes, roles or claims. | Security | Must | NS-006, POS-002, GOV-6 |
| API-021 | Error responses must not give away internal details, such as database names or stack traces. | Security | Must | GOV-5 |
| API-022 | The spec should define reusable error types and document the information consumers need to understand and resolve common errors. | Errors | Should | NS-008, POS-014, GOV-5 |
| API-023 | Error responses should use a consistent documented format based on RFC 9457 Problem Details. | Errors | Should | NS-007 (RFC updated), POS-016, GOV-5 |
| API-024 | Validation error responses should identify affected fields where applicable. | Errors | Should | NS-009, POS-018 |
| API-025 | Every operation must have a unique, meaningful `operationId`. | Clarity | Must | NS-002, POS-005 |
| API-026 | Every operation must have a summary or description that explains what the operation does and when it should be used. | Clarity | Must | NS-003, POS-006, GOV-3 |
| API-027 | The spec should use tags to group related operations. | Clarity | Should | NS-004, POS-008 |
| API-028 | Parameters and fields should have a description that says what they're for. | Clarity | Should | POS-011, GOV-4 |
| API-029 | Documentation should be written in plain English. | Clarity | Should | GOV-9 |

API-012, API-013, API-014, API-015 and API-018 are only flagged, because fixing them means changing the API itself.

## 3. Conflicts

There were 12 conflicts. Northstar was picked in all 12. In one of them, the error format, its rule was kept but the RFC it names was updated.

| Topic | Northstar | GOV.UK | Postman | Picked | Severity picked | Why |
| --- | --- | --- | --- | --- | --- | --- |
| OpenAPI version | NS-001: 3.1 or later (Must) | GOV-1: OpenAPI 3 (Should) | POS-001: any 3.x (Must) | NS-001 → API-011 | Must | DWP's own standard. Specs on 3.0 now fail and need upgrading. |
| API description | NS-001: description required (Must) | GOV-2: complete description (Should) | POS-004: description required (Should) | NS-001 → API-011 | Must | Northstar is stricter. GOV.UK's list of what to cover is kept as a Should in API-001. |
| Operation description | NS-003: a summary or a description, saying what and when (Must) | GOV-3: a short title and a description (Should) | POS-006: a description (Must) | NS-003 → API-026 | Must | Northstar's "when it should be used" is the most useful part for an agent. Trade-off: a summary on its own now passes. |
| Permissions | NS-006: authentication plus scopes, roles or claims (Must) | GOV-6: which permission each endpoint needs (Should) | POS-002: security schemes (Must) | NS-006 → API-020 | Must | Northstar is the strictest and the most specific. |
| Paths and methods | NS-013, NS-014, NS-015: three separate rules (Should) | Not covered | POS-007: one combined rule (Should) | NS-013 to NS-015 → API-012 to API-014 | Should | Three rules give clearer findings. Postman's flag-only approach is kept. |
| Field naming | NS-011: consistent naming, recommends snake_case (Should) | Not covered | POS-013: any one convention, examples in camelCase (Should) | NS-011 → API-018 | Should | DWP has chosen snake_case. The examples need changing to match. |
| Error format | NS-007: RFC 7807 (Should) | GOV-5: all errors must use the same layout (Must) | POS-016: RFC 9457 (Should) | NS-007, with RFC 9457 → API-023 | Should | RFC 9457 replaced RFC 7807 in July 2023. It adds a registry of common error types and some clarifications, but keeps the same error fields. |
| Documenting errors | NS-008: reusable error types (Should) | GOV-5: list each error and what it means (Must) | POS-014: errors listed (Should) | NS-008 → API-022 | Should | Northstar's severity. |
| Validation errors | NS-009: identify the affected fields (Should) | Not covered | POS-018: field, what was expected and what was received (Should) | NS-009 → API-024 | Should | Northstar's wording. The Good example still shows expected and received. |
| Dates and formats | NS-012: consistent types and formats (Should) | GOV-4: dates must be year first, like 2026-11-03 (Must) | Not covered | NS-012 → API-017 | Should | Northstar's severity. The tool's existing date check (GDS-002) still applies. |
| Rate limits | NS-018: describe limits and how to handle them (Should) | GOV-7: say what to do when over the limit (Must) | POS-017: on every operation they apply to (Should) | NS-018 → API-005 | Should | Northstar's severity. Postman's "every operation" check is kept as how the tool checks it. |
| Removing things | NS-020: migration guidance for breaking changes (Should) | GOV-8: mark it, give the date and what to use instead (Must) | Not covered | NS-020 → API-004 | Should | Northstar's severity. GOV.UK's date and replacement are what the tool looks for. |

## 4. Gaps

These rules come from one source only. Each one fills a gap the others don't cover, and none of them goes against Northstar.

| Rule | Only in | Why kept |
| --- | --- | --- |
| API-001: what the API is for, who it's for, how to get started and get access, and where to get help | GOV.UK | Northstar only asks for a description to exist. GOV.UK says what it should cover. |
| API-002: web addresses of the live and test API | GOV.UK | An agent needs to know where to send its calls. |
| API-003: versioning approach | Northstar | Postman only asks for the version number. |
| API-006: how long responses can be reused | GOV.UK | Neither of the other two covers caching. |
| API-007, API-008: pagination, filtering and sorting | Northstar | Neither of the other two covers lists of results. |
| API-009: batch operations | Northstar | Neither of the other two covers it. |
| API-010: show when one operation's output is another's input | Postman | It's the only rule about how operations connect. |
| API-013: path parameters for IDs, query parameters for filtering, sorting and pagination | Northstar | Postman's path rule didn't cover parameters. |
| API-015: HTTP status codes used for their intended purpose | Postman, in our words | Catches errors hidden inside a `200`, which no other rule does. [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html) defines what each code is for. |
| API-016: every parameter, request body and response must have an example | Postman | Northstar says what an example must be like, but not that one must exist. |
| API-019: one standard response format | Postman | Northstar has a page on response format but no rule for it in its table. |
| API-021: no internal details in errors | GOV.UK | A security point the others miss. It stays a Must, as GOV.UK says. |
| API-028: a description for each parameter and field | Postman | Northstar's NS-005 asks for fields to be defined, not described. GOV.UK points the same way but doesn't make it a must. |
| API-029: plain English | GOV.UK | Neither of the other two covers language. |

## 5. Open points and tool changes

**To check**

1. **Northstar's linked pages.** Northstar's pages on path naming, HTTP methods and response format are on DWP's internal site, which I can't reach. The rules use the wording from Northstar's rule table. The Good and Bad examples need checking against those pages.
2. **RFC 7807.** Ask the Northstar owners to update NS-007 to RFC 9457, so the two standards match.
3. **Response format (API-019).** Align it with Northstar's response format page once we have it.
4. **Your Confluence copy of the Postman rules** doesn't have POS-015 (errors only with `4xx` or `5xx`). That's why its POS-015 to POS-017 are POS-016 to POS-018 here.
5. **Postman's rules outside the tool** (POS-019 to POS-034) aren't part of this merge, because Northstar and GOV.UK only cover what the tool checks. They stay as they are.

**Tool changes**

1. Accept OpenAPI 3.2. It currently rejects it, and API-011 asks for 3.1 or later.
2. Fail specs on 3.0, now that API-011 is a Must for 3.1 or later.
3. Fail the pipeline only on Must findings.
4. Change the Good and Bad examples to snake_case for API-018.
5. Map the tool's existing checks to the new IDs. For example, GDS-002 (dates) goes to API-017, GDS-005 (error format) to API-023, and NCSC-004 (rate limits) to API-005. Check REC-001 (kebab-case plural paths) against Northstar's path naming page.

## 6. Sources

- Northstar rules for the uplift tool, NS-001 to NS-021 (DWP internal)
- [GOV.UK API technical and data standards](https://www.gov.uk/guidance/gds-api-technical-and-data-standards)
- [Postman, The Developer's Guide to AI-Ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf)
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
