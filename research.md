## POS-001 · Must

The spec must be a valid OpenAPI 3.x document.

Source: [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5)

**Good**

```yaml
openapi: 3.1.0
info:
  title: Books API
  version: 1.2.0
paths:
  /books:
    get:
      operationId: listBooks
      description: Lists books, one page at a time.
      responses:
        '200':
          description: A page of books
```

**Bad**

```yaml
swagger: '2.0'
info:
  title: Books API
  version: 1.2.0
paths:
  /books:
    get:
      operationId: listBooks
      description: Lists books, one page at a time.
      responses:
        '200':
          description: A page of books
```

## POS-002 · Should

Every operation should have a unique, meaningful `operationId`.

Source: [Section 1 (page 4), section 3 (page 5), section 4 (pages 6–7)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
/books/{bookId}:
  get:
    operationId: getBook
```

**Bad**

```yaml
/books/{bookId}:
  get:
    operationId: getUsingGET_1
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
      bearerFormat: JWT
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
- name: bookId
  in: path
  required: true
  description: The book's unique ID
  schema:
    type: string
    format: uuid
```

**Bad**

```yaml
- name: bookId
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
  description: The book
  content:
    application/json:
      schema:
        type: object
        properties:
          title:
            type: string
          author:
            type: string
          pages:
            type: integer
            minimum: 1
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
Book:
  type: object
  properties:
    title:
      type: string
    author:
      type: string
    pages:
      type: integer
      minimum: 1
  examples:
    - title: Pride and Prejudice
      author: Jane Austen
      pages: 432
```

**Bad**

```yaml
Book:
  type: object
  properties:
    title:
      type: string
    author:
      type: string
    pages:
      type: integer
      minimum: 1
```

## POS-007 · Should

The spec should list the errors each operation can return, each with a description and a schema.

Source: [Section 1 (page 3), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

```yaml
responses:
  '200':
    description: The book
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Book'
  '401':
    description: The access token is missing or not valid
    content:
      application/problem+json:
        schema:
          $ref: '#/components/schemas/Problem'
  '404':
    description: No book with this ID
    content:
      application/problem+json:
        schema:
          $ref: '#/components/schemas/Problem'
```

**Bad**

```yaml
responses:
  '200':
    description: The book
    content:
      application/json:
        schema:
          $ref: '#/components/schemas/Book'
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
      format: uri-reference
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
        type: https://api.example.com/problems/validation-error
        title: Invalid request
        status: 400
        errors:
          - pointer: '#/pages'
            detail: Pages must be a whole number above 0
            expected: a whole number above 0
            received: -5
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
post:
  operationId: createBook
  responses:
    '201':
      description: The book was added
      links:
        getBook:
          operationId: getBook
          parameters:
            bookId: $response.body#/id
```

**Bad**

```yaml
post:
  operationId: createBook
  responses:
    '201':
      description: The book was added
```

## POS-011 · Must

Every operation must have a description that clearly says what the operation does.

Source: [Section 1 (page 4), section 4 (pages 6–7), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
get:
  operationId: getBook
  description: Gets one book by its ID.
```

**Bad**

```yaml
get:
  operationId: getBook
  description: Book endpoint
```

## POS-012 · Should

The spec should document rate limits.

Source: [Section 1 (page 4), section 7 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
'429':
  description: Too many requests. The limit is 100 requests per minute per client.
  headers:
    Retry-After:
      description: Seconds to wait before trying again
      schema:
        type: integer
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
  title: Books API
  version: 1.2.0
servers:
  - url: https://api.example.com/v1
```

**Bad**

```yaml
info:
  title: Books API
  version: latest
servers:
  - url: https://api.example.com
```

## POS-014 · Could

The spec could include a clear description of the API and tags that group related operations.

Source: [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10)

**Good**

```yaml
info:
  title: Books API
  version: 1.2.0
  description: Find, add and update books.
tags:
  - name: Books
    description: Find, add and update books
paths:
  /books/{bookId}:
    get:
      tags:
        - Books
```

**Bad**

```yaml
info:
  title: Books API
  version: 1.2.0
paths:
  /books/{bookId}:
    get:
      operationId: getBook
```

## POS-015 · Should

Response schemas should follow one standard format across the whole spec.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

```yaml
BookList:
  type: object
  properties:
    items:
      type: array
      items:
        $ref: '#/components/schemas/Book'
    nextPageToken:
      type: string
AuthorList:
  type: object
  properties:
    items:
      type: array
      items:
        $ref: '#/components/schemas/Author'
    nextPageToken:
      type: string
```

**Bad**

```yaml
BookList:
  type: object
  properties:
    items:
      type: array
      items:
        $ref: '#/components/schemas/Book'
    nextPageToken:
      type: string
AuthorList:
  type: object
  properties:
    data:
      type: array
      items:
        $ref: '#/components/schemas/Author'
    total:
      type: integer
```