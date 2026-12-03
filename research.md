

| ID | Rule | Severity | Sources |
| --- | --- | --- | --- |
| API-001 | The spec must be valid OpenAPI 3.1 or later. | Must | NS-001, POS-001, POS-003, GOV-1 |
| API-002 | The API description must say what the API does and who it's for. | Must | NS-001, POS-004, GOV-2 |
| API-003 | The spec should give a contact for help, in `info.contact`. | Should | GOV-2 |
| API-004 | The spec should list the web address of the live API and of any test version, in `servers`. | Should | GOV-1 |
| API-005 | Deprecated operations should say what to use instead and when they will be removed. | Should | NS-020, GOV-8 |
| API-006 | The spec must define how protected operations are authenticated. | Must | NS-006, POS-002 |
| API-007 | The spec must state any scopes, roles or claims an operation needs. | Must | NS-006, GOV-6 |
| API-008 | Every operation must have an `operationId` that says what it does. | Must | NS-002, POS-005 |
| API-009 | The spec should use tags to group related operations. | Should | NS-004, POS-008 |
| API-010 | Every operation must have a summary or description that says what it does and when to use it. | Must | NS-003, POS-006, GOV-3 |
| API-011 | Parameters, fields, reusable schemas and responses should have a description that says what they're for. | Should | POS-011, GOV-4, NS design guide |
| API-012 | Descriptions should spell out acronyms the first time they're used. | Should | GOV-9 |
| API-013 | Every parameter, request body and successful response body must have a schema. | Must | NS-005, GOV-4 |
| API-014 | Request body schemas must list their required fields. | Must | NS design guide |
| API-015 | Every parameter, request body and successful response body must have an example. | Must | POS-010 |
| API-016 | Examples must match their schema. | Must | NS-010 |
| API-017 | Fields should use the right format for their value, like `date`, `date-time`, `uuid` or `email`. | Should | NS-012, GOV-4 |
| API-018 | A field that appears in more than one place should have the same type and format each time. | Should | NS-012 |
| API-019 | The spec should include the API's validation rules for request fields and parameters, like `maxLength`, `minimum`, `maximum` or `enum`. | Should | NS design guide |
| API-020 | Schemas, parameters and responses used in more than one place should be defined once in `components` and reused. | Should | NS-008 |
| API-021 | Field and parameter names should use snake_case. | Could | NS-011, POS-013 |
| API-022 | Paths should be lowercase plural nouns in kebab-case. | Could | NS-013, POS-007 |
| API-023 | IDs should go in the path, and filters, sorting and paging in the query. | Could | NS-014, POS-007 |
| API-024 | Operations should use the right HTTP method for what they do: `GET` to read, `POST` to create, `PUT` or `PATCH` to update, and `DELETE` to remove. | Should | NS-015, POS-007 |
| API-025 | Status codes should match the result: `2xx` for success, `4xx` for caller errors and `5xx` for server errors. | Should | Ours, POS-015 |
| API-026 | Error responses should use the RFC 9457 Problem Details format. | Should | NS-007 (RFC updated), POS-016, GOV-5 |
| API-027 | Each operation should list the errors it can return. | Should | POS-014, GOV-5 |
| API-028 | Each documented error should say what it means and how to fix it. | Should | NS-008, GOV-5 |
| API-029 | Validation errors should name each field that failed and say why. | Should | NS-009, POS-018 |
| API-030 | Error responses must not give away internal details, such as database names or stack traces. | Must | GOV-5 |
| API-031 | The API description should say what the rate limits are. | Should | NS-018, GOV-7 |
| API-032 | Rate-limited operations should document a `429` response with a `Retry-After` header. | Should | NS-018, POS-017, GOV-7 |
| API-033 | If a list is paginated, the response should show how to get the next page. | Should | NS-016 |
| API-034 | Operations that return lists should say how to filter and sort the results. | Should | NS-017 |
| API-035 | A batch operation's description should say how the batch is processed. | Should | NS-021 |
| API-036 | The spec could use `links` to show which operation to call next with a value it returns. | Could | POS-009 |
