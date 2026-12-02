# Unified API Documentation Standard (draft v0.1)

Dec 2, 2026 · @Tunmii

## 1. How the rules were combined

The three rule sets come down to **30 rules: 7 Must, 22 Should and 1 Could**. Where they disagree, Northstar wins, because it's DWP's own standard and the one DWP teams already answer to. Where Northstar says nothing, GOV.UK comes next as the cross-government standard, then Postman's guide.

| Order | Source | Rules | Short name used below |
| --- | --- | --- | --- |
| 1 | Northstar, DWP's engineering standards | NS-001 to NS-021 | NS |
| 2 | [GOV.UK API technical and data standards](https://www.gov.uk/guidance/gds-api-technical-and-data-standards) | Rules 1 to 9 on the GOV.UK rules page | GOV |
| 3 | [Postman, The Developer's Guide to AI-Ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf) | POS-001 to POS-018 | POS |

There is one exception. Northstar asks for RFC 7807, which has been replaced by [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html), so the standard uses RFC 9457 (see Conflicts).

Severity works as before: Must fails the pipeline, Should is a warning, and Could is a suggestion.

## 2. The unified rules

Related rules sit next to each other. **Wording from** is the source whose words the rule uses, and **Also covers** lists the matching rules in the other two sources.

| ID | Rule | Severity | Wording from | Also covers |
| --- | --- | --- | --- | --- |
| API-001 | The spec must use OpenAPI 3.1 or later and include API metadata, including title, version and description. | Must | NS-001 | POS-001, POS-003, POS-004, GOV-1, GOV-2 |
| API-002 | The API description should say what the API does, who it's for, how to get started and get access, and where to get help. | Should | GOV-2 | GOV-6 |
| API-003 | The spec should list the web address of the live API and of any test version. | Should | GOV-1 | |
| API-004 | The spec must define how protected operations are authenticated and any required scopes, roles or claims. | Must | NS-006 | POS-002, GOV-6 |
| API-005 | Every operation must have a unique, meaningful `operationId`. | Must | NS-002 | POS-005 |
| API-006 | Every operation must have a summary or description that explains what the operation does and when it should be used. | Must | NS-003 | POS-006, GOV-3 |
| API-007 | The spec should use tags to group related operations. | Should | NS-004 | POS-008 |
| API-008 | Resource paths should follow consistent REST conventions. | Should | NS-013 | POS-007 |
| API-009 | Resource URLs should use path parameters for required identifiers and query parameters for filtering, sorting and pagination. | Should | NS-014 | POS-007 |
| API-010 | HTTP methods should be used according to their intended purpose. | Should | NS-015 | POS-007 |
| API-011 | The spec could show when one operation's output is another's input. | Could | POS-009 | |
| API-012 | The spec must document parameters, request bodies, responses and schemas. | Must | NS-005 | POS-010, GOV-4 |
| API-013 | Every parameter, request body and successful response must have an example. Examples must contain valid data and conform to the documented schema. | Must | NS-010 and POS-010 | GOV-4 |
| API-014 | Parameters and fields should have a description that says what they're for. | Should | POS-011 | GOV-4 |
| API-015 | Parameters and schema fields should use descriptive and consistent naming conventions, in snake_case. | Should | NS-011 | POS-013 |
| API-016 | Schemas should follow consistent conventions for data types and formats. | Should | NS-012 | GOV-4 |
| API-017 | Response schemas should follow one standard format across the whole spec. | Should | POS-012 | |
| API-018 | Operations that return multiple resources should document pagination behaviour where supported. | Should | NS-016 | |
| API-019 | Operations that return multiple resources should document the available filtering and sorting parameters and their effect on results. | Should | NS-017 | |
| API-020 | Documentation for batch operations should explain whether requests succeed as a single unit or can succeed and fail on a per-item basis. | Should | NS-021 | |
| API-021 | The spec should define reusable error types and document the information consumers need to understand and resolve common errors. | Should | NS-008 | POS-014, GOV-5 |
| API-022 | Errors should only be returned with a `4xx` or `5xx` code. | Should | POS-015 | |
| API-023 | Error responses should use a consistent documented format based on RFC 9457 Problem Details. | Should | NS-007 (RFC updated) | POS-016, GOV-5 |
| API-024 | Error responses must not give away internal details, such as database names or stack traces. | Must | GOV-5 | |
| API-025 | Validation error responses should identify affected fields where applicable. | Should | NS-009 | POS-018 |
| API-026 | Documentation should describe rate limits, how they are applied and how consumers should handle rate-limit responses. | Should | NS-018 | POS-017, GOV-7 |
| API-027 | The spec should say how long responses can be reused (cached). | Should | GOV-7 | |
| API-028 | Documentation should describe the API versioning approach. | Should | NS-019 | GOV-2 |
| API-029 | Documentation should provide migration guidance for breaking changes where applicable. | Should | NS-020 | GOV-8 |
| API-030 | Documentation should be written in plain English. | Should | GOV-9 | |

API-008, API-009, API-010 and API-015 are only flagged, because fixing them means changing the API itself.

## 3. Conflicts

There were 12 conflicts. Northstar was picked in all 12. In one of them, the error format, its rule was kept but the RFC it names was updated.

| Topic | Northstar | GOV.UK | Postman | Picked | Severity picked | Why |
| --- | --- | --- | --- | --- | --- | --- |
| OpenAPI version | NS-001: 3.1 or later (Must) | GOV-1: OpenAPI 3 (Should) | POS-001: any 3.x (Must) | NS-001 → API-001 | Must | DWP's own standard. Specs on 3.0 now fail and need upgrading. |
| API description | NS-001: description required (Must) | GOV-2: complete description (Should) | POS-004: description required (Should) | NS-001 → API-001 | Must | Northstar is stricter. GOV.UK's list of what to cover is kept as a Should in API-002. |
| Operation description | NS-003: a summary or a description, saying what and when (Must) | GOV-3: a short title and a description (Should) | POS-006: a description (Must) | NS-003 → API-006 | Must | Northstar's "when it should be used" is the most useful part for an agent. Trade-off: a summary on its own now passes. |
| Permissions | NS-006: authentication plus scopes, roles or claims (Must) | GOV-6: which permission each endpoint needs (Should) | POS-002: security schemes (Must) | NS-006 → API-004 | Must | Northstar is the strictest and the most specific. |
| Paths and methods | NS-013, NS-014, NS-015: three separate rules (Should) | Not covered | POS-007: one combined rule (Should) | NS-013 to NS-015 → API-008 to API-010 | Should | Three rules give clearer findings. Postman's flag-only approach is kept. |
| Field naming | NS-011: consistent naming, recommends snake_case (Should) | Not covered | POS-013: any one convention, examples in camelCase (Should) | NS-011 → API-015 | Should | DWP has chosen snake_case. The examples need changing to match. |
| Error format | NS-007: RFC 7807 (Should) | GOV-5: all errors must use the same layout (Must) | POS-016: RFC 9457 (Should) | NS-007, with RFC 9457 → API-023 | Should | RFC 9457 replaced RFC 7807 in July 2023. It adds a registry of common error types and some clarifications, but keeps the same error fields. |
| Documenting errors | NS-008: reusable error types (Should) | GOV-5: list each error and what it means (Must) | POS-014: errors listed (Should) | NS-008 → API-021 | Should | Northstar's severity. |
| Validation errors | NS-009: identify the affected fields (Should) | Not covered | POS-018: field, what was expected and what was received (Should) | NS-009 → API-025 | Should | Northstar's wording. The Good example still shows expected and received. |
| Dates and formats | NS-012: consistent types and formats (Should) | GOV-4: dates must be year first, like 2026-11-03 (Must) | Not covered | NS-012 → API-016 | Should | Northstar's severity. The tool's existing date check (GDS-002) still applies. |
| Rate limits | NS-018: describe limits and how to handle them (Should) | GOV-7: say what to do when over the limit (Must) | POS-017: on every operation they apply to (Should) | NS-018 → API-026 | Should | Northstar's severity. Postman's "every operation" check is kept as how the tool checks it. |
| Removing things | NS-020: migration guidance for breaking changes (Should) | GOV-8: mark it, give the date and what to use instead (Must) | Not covered | NS-020 → API-029 | Should | Northstar's severity. GOV.UK's date and replacement are what the tool looks for. |

## 4. Gaps

These rules come from one source only. Each one fills a gap the others don't cover, and none of them goes against Northstar.

| Rule | Only in | Why kept |
| --- | --- | --- |
| API-002: what the API is for, who it's for, how to get started and get access, and where to get help | GOV.UK | Northstar only asks for a description to exist. GOV.UK says what it should cover. |
| API-003: web addresses of the live and test API | GOV.UK | An agent needs to know where to send its calls. |
| API-009: path parameters for IDs, query parameters for filtering, sorting and pagination | Northstar | Postman's path rule didn't cover parameters. |
| API-011: show when one operation's output is another's input | Postman | It's the only rule about how operations connect. |
| API-013: every parameter and response must have an example | Postman | Northstar only says what an example must be like, not that one must exist. Northstar's sentence is kept word for word. |
| API-014: a description for each parameter and field | Postman | Northstar's NS-005 asks for fields to be defined, not described. GOV.UK points the same way but doesn't make it a must. |
| API-017: one standard response format | Postman | Northstar has a page on response format but no rule for it in its table. |
| API-018, API-019: pagination, filtering and sorting | Northstar | Neither of the other two covers lists of results. |
| API-020: batch operations | Northstar | Neither of the other two covers it. |
| API-022: errors only with `4xx` or `5xx` codes | Postman | Stops failures hiding inside a `200`. |
| API-024: no internal details in errors | GOV.UK | A security point the others miss. It stays a Must, as GOV.UK says. |
| API-027: how long responses can be reused | GOV.UK | Neither of the other two covers caching. |
| API-028: versioning approach | Northstar | Postman only asks for the version number. |
| API-030: plain English | GOV.UK | Neither of the other two covers language. |

## 5. Open points and tool changes

**To check**

1. **Northstar's linked pages.** Northstar's pages on path naming, HTTP methods and response format are on DWP's internal site, which I can't reach. The rules use the wording from Northstar's rule table. The Good and Bad examples need checking against those pages.
2. **RFC 7807.** Ask the Northstar owners to update NS-007 to RFC 9457, so the two standards match.
3. **Response format (API-017).** Align it with Northstar's response format page once we have it.
4. **Your Confluence copy of the Postman rules** doesn't have POS-015 (errors only with `4xx` or `5xx`). That's why its POS-015 to POS-017 are POS-016 to POS-018 here.
5. **Postman's rules outside the tool** (POS-019 to POS-034) aren't part of this merge, because Northstar and GOV.UK only cover what the tool checks. They stay as they are.

**Tool changes**

1. Accept OpenAPI 3.2. It currently rejects it, and API-001 asks for 3.1 or later.
2. Fail specs on 3.0, now that API-001 is a Must for 3.1 or later.
3. Fail the pipeline only on Must findings.
4. Change the Good and Bad examples to snake_case for API-015.
5. Map the tool's existing checks to the new IDs. For example, GDS-002 (dates) goes to API-016, GDS-005 (error format) to API-023, and NCSC-004 (rate limits) to API-026. Check REC-001 (kebab-case plural paths) against Northstar's path naming page.

## 6. Sources

- Northstar rules for the uplift tool, NS-001 to NS-021 (DWP internal)
- [GOV.UK API technical and data standards](https://www.gov.uk/guidance/gds-api-technical-and-data-standards)
- [Postman, The Developer's Guide to AI-Ready APIs](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf)
- [RFC 9457, Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)