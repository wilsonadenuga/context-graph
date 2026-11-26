# Postman AI-Ready API Rules: developer examples (draft v0.2)

Nov 26, 2026 · @Tunmii

Each rule the uplift tool checks has a Good and a Bad OpenAPI example below. The rule wording and severity are the same as on the [rules page](https://claude.ai/artifact/Bx3PJCCuMChWJ3Gc4YkSJw).

The examples use OpenAPI 3.1. Put together, the Good examples make one valid OpenAPI 3.1 spec. The severity levels and examples are proposed, not defined by Postman.

## POS-001 · Must

The spec must be a valid OpenAPI 3.x document.

Source: [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5)

**Good**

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

**Bad**

```yaml
swagger: '2.0'
info:
  title: User Preferences API
  version: 1.2.0
```

## POS-002 · Should

Every operation should have a unique, meaningful `operationId`.

Source: [Section 1 (page 4), section 3 (page 5), section 4 (pages 6–7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
get:
  operationId: getUserPreferences
```

**Bad**

```yaml
get:
  operationId: op1
```

## POS-003 · Must

The spec must define its security schemes (how to authenticate) and which ones each operation needs.

Source: [Section 1, page 4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
security:
  - bearerAuth: []
```

**Bad**

```yaml
info:
  description: Send your token in the Authorization header.
```

## POS-004 · Should

Every parameter should have a type and a description. If the value must look a certain way, like a date or a UUID, the spec should say so using `format` or `pattern`.

Source: [Section 1, pages 3–4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

```yaml
- name: userId
  in: path
  required: true
  description: The user's unique ID
  schema:
    type: string
    format: uuid
```

**Bad**

```yaml
- name: userId
  in: path
  required: true
  schema:
    type: string
```

## POS-005 · Should

The spec should define the content type and a schema with typed properties for every request and successful response.

Source: [Section 1 (pages 3–4), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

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

**Bad**

```yaml
'200':
  description: OK
```

## POS-006 · Could

Schemas could include realistic examples.

Source: [Section 1 (page 3), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

```yaml
theme:
  type: string
  examples:
    - dark
```

**Bad**

```yaml
theme:
  type: string
```

## POS-007 · Should

The spec should list the errors each operation can return, each with a description and a schema.

Source: [Section 1 (page 3), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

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

**Bad**

```yaml
'200':
  description: The user's preferences
```

## POS-008 · Should

The spec should use one consistent format for all error responses, preferably RFC 9457.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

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

**Bad**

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

## POS-009 · Could

Validation errors could name the field, what was expected and what was received. They must not echo back personal data.

Source: [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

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

**Bad**

```yaml
'400':
  description: Bad request
  content:
    application/json:
      example:
        error: Invalid request
```

## POS-010 · Could

The spec could show when one operation's output is another's input.

Source: [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5)

**Good**

```yaml
'201':
  description: The user was created
  links:
    getUser:
      operationId: getUser
      parameters:
        userId: $response.body#/id
```

**Bad**

```yaml
'201':
  description: The user was created
```

## POS-011 · Must

Every operation must have a description that clearly says what the operation does.

Source: [Section 1 (page 4), section 4 (pages 6–7), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
get:
  operationId: getUserPreferences
  description: Gets the saved preferences for one user, found by their user ID.
```

**Bad**

```yaml
get:
  operationId: getUserPreferences
  description: User endpoint
```

## POS-012 · Should

The spec should document rate limits.

Source: [Section 1 (page 4), section 7 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
'429':
  description: Too many requests. The limit is 100 requests per minute per client.
```

**Bad**

```yaml
'429':
  description: Too many requests
```

## POS-013 · Should

The spec should clearly state which API version it describes.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

```yaml
info:
  title: User Preferences API
  version: 1.2.0
servers:
  - url: https://api.example.gov.uk/v1
```

**Bad**

```yaml
info:
  title: User Preferences API
  version: latest
servers:
  - url: https://api.example.gov.uk
```

## POS-014 · Could

The spec could include a clear description of the API and tags that group related operations.

Source: [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10)

**Good**

```yaml
info:
  title: User Preferences API
  version: 1.2.0
  description: Read and change a user's saved preferences.
tags:
  - name: Preferences
    description: A user's saved settings
```

**Bad**

```yaml
info:
  title: User Preferences API
  version: 1.2.0
```

## POS-015 · Should

Response schemas should follow one standard format across the whole spec.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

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

**Bad**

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