## POS-001 · Must

The spec must be a valid OpenAPI 3.x document.

Source: [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5)

**Good**

```yaml
openapi: 3.1.0
info:
  title: Books API
  description: Find, add and update books.
  version: 1.2.0
security:
  - bearerAuth: []
paths:
  /health:
    get:
      operationId: checkHealth
      description: Checks that the API is up and running.
      security: []
      responses:
        '204':
          description: The API is up and running
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

**Bad**

```yaml
swagger: '2.0'
info:
  title: Books API
  description: Find, add and update books.
  version: 1.2.0
security:
  - bearerAuth: []
paths:
  /health:
    get:
      operationId: checkHealth
      description: Checks that the API is up and running.
      security: []
      responses:
        '204':
          description: The API is up and running
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

## POS-002 · Must

The spec must define its security schemes (how to authenticate) and which ones each operation needs.

Source: [Section 1, page 4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
security:
  - bearerAuth: []
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

**Bad**

```yaml
info:
  description: Send your token in the Authorization header.
```

## POS-003 · Should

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

## POS-004 · Should

The spec should say what the API is for in `info.description`.

Source: [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10)

**Good**

```yaml
info:
  title: Books API
  version: 1.2.0
  description: Find, add and update books.
```

**Bad**

```yaml
info:
  title: Books API
  version: 1.2.0
```

## POS-005 · Must

Every operation must have a unique, meaningful `operationId`.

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

## POS-006 · Must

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

## POS-007 · Should

Paths should describe resources, not actions, and use the correct HTTP methods.

Source: [Section 4, pages 6–7](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6)

**Good**

```yaml
paths:
  /books/{bookId}:
    put:
      operationId: updateBook
      description: Updates a book's details.
```

**Bad**

```yaml
paths:
  /books/{bookId}/update-book:
    post:
      operationId: updateBook
      description: Updates a book's details.
```

## POS-008 · Should

The spec should use tags to group related operations.

Source: [Section 8, page 10](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=10)

**Good**

```yaml
tags:
  - name: Books
    description: Find, add and update books
  - name: Authors
    description: Find authors and their books
paths:
  /books/{bookId}:
    get:
      tags:
        - Books
```

**Bad**

```yaml
paths:
  /books/{bookId}:
    get:
      operationId: getBook
```

## POS-009 · Could

The spec could show when one operation's output is another's input.

Source: [Section 3, page 5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=5)

**Good**

```yaml
post:
  operationId: createBook
  responses:
    '201':
      description: The book was added
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Book'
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
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Book'
```

## POS-010 · Must

Every parameter must have a schema and a realistic example. Every request body and successful response, except a `204`, must have a content type, a schema and a realistic example.

Source: [Section 1 (pages 3–4), section 3 (page 5), section 5 (page 8), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

```yaml
paths:
  /books/{bookId}:
    put:
      operationId: updateBook
      description: Updates a book's details.
      parameters:
        - name: bookId
          in: path
          required: true
          description: The book's unique ID
          schema:
            type: string
            format: uuid
          example: 3f2b8c1e-5d4a-4e7b-9c21-7d4e5f6a8b90
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/Book'
      responses:
        '200':
          description: The updated book
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Book'
components:
  schemas:
    Book:
      type: object
      properties:
        id:
          type: string
          format: uuid
          readOnly: true
          description: The book's unique ID, set by the API
          examples:
            - 3f2b8c1e-5d4a-4e7b-9c21-7d4e5f6a8b90
        title:
          type: string
          description: The book's title
          examples:
            - Pride and Prejudice
        author:
          type: string
          description: The author's full name
          examples:
            - Jane Austen
        pages:
          type: integer
          minimum: 1
          description: How many pages the book has
          examples:
            - 432
```

**Bad**

```yaml
paths:
  /books/{bookId}:
    put:
      operationId: updateBook
      description: Updates a book's details.
      parameters:
        - name: bookId
          in: path
          required: true
          description: The book's unique ID
          schema:
            type: string
      requestBody:
        content:
          application/json:
            schema:
              type: object
              example:
                title: string
                pages: 0
      responses:
        '200':
          description: OK
```

## POS-011 · Should

Parameters and fields should have a description that says what they're for.

Source: [Section 1, page 4](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
paths:
  /books:
    get:
      operationId: listBooks
      description: Lists books, one page at a time.
      parameters:
        - name: author
          in: query
          required: false
          description: Only return books by this author. Use the author's full name, not their ID.
          schema:
            type: string
          example: Jane Austen
```

**Bad**

```yaml
paths:
  /books:
    get:
      operationId: listBooks
      description: Lists books, one page at a time.
      parameters:
        - name: author
          in: query
          required: false
          schema:
            type: string
          example: Jane Austen
```

## POS-012 · Should

Response schemas should follow one standard format across the whole spec.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

```yaml
components:
  schemas:
    BookList:
      type: object
      properties:
        items:
          type: array
          description: The books on this page
          items:
            $ref: '#/components/schemas/Book'
        nextPageToken:
          type: string
          description: Send this as pageToken to get the next page. Not included on the last page.
          examples:
            - eyJvZmZzZXQiOjIwfQ
    AuthorList:
      type: object
      properties:
        items:
          type: array
          description: The authors on this page
          items:
            $ref: '#/components/schemas/Author'
        nextPageToken:
          type: string
          description: Send this as pageToken to get the next page. Not included on the last page.
          examples:
            - eyJvZmZzZXQiOjIwfQ
```

**Bad**

```yaml
components:
  schemas:
    BookList:
      type: object
      properties:
        items:
          type: array
          description: The books on this page
          items:
            $ref: '#/components/schemas/Book'
        nextPageToken:
          type: string
          description: Send this as pageToken to get the next page. Not included on the last page.
          examples:
            - eyJvZmZzZXQiOjIwfQ
    AuthorList:
      type: object
      properties:
        data:
          type: array
          description: The authors on this page
          items:
            $ref: '#/components/schemas/Author'
        total:
          type: integer
          description: How many authors there are in total
          examples:
            - 42
```

## POS-013 · Should

Field names should follow one naming convention, and the same thing should always have the same name.

Source: [Section 4 (pages 6–7), section 5 (page 8)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=6)

**Good**

```yaml
components:
  schemas:
    Author:
      type: object
      properties:
        id:
          type: string
          format: uuid
          description: The author's unique ID
          examples:
            - 9b1d2c3e-4f5a-4b6c-8d7e-1f2a3b4c5d6e
        firstName:
          type: string
          description: The author's first name
          examples:
            - Jane
        lastName:
          type: string
          description: The author's last name
          examples:
            - Austen
```

**Bad**

```yaml
components:
  schemas:
    Author:
      type: object
      properties:
        author_id:
          type: string
          format: uuid
          description: The author's unique ID
          examples:
            - 9b1d2c3e-4f5a-4b6c-8d7e-1f2a3b4c5d6e
        firstName:
          type: string
          description: The author's first name
          examples:
            - Jane
        LastName:
          type: string
          description: The author's last name
          examples:
            - Austen
```

## POS-014 · Should

The spec should list the errors each operation can return, each with a description and a schema.

Source: [Section 1 (page 3), section 3 (page 5), section 6 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=3)

**Good**

```yaml
responses:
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
  '401':
    description: Unauthorized
  '404':
    description: Not Found
```

## POS-015 · Should

The spec should use one consistent format for all error responses, preferably RFC 9457.

Source: [Section 5, page 8](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=8)

**Good**

```yaml
components:
  schemas:
    Problem:
      type: object
      properties:
        type:
          type: string
          format: uri-reference
          description: A link that identifies the type of error
        title:
          type: string
          description: A short summary of the error
        status:
          type: integer
          description: The HTTP status code
        detail:
          type: string
          description: What went wrong in this case
```

**Bad**

```yaml
components:
  schemas:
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

## POS-016 · Should

The spec should document rate limits on every operation they apply to.

Source: [Section 1 (page 4), section 7 (page 9)](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
paths:
  /books:
    get:
      operationId: listBooks
      responses:
        '429':
          $ref: '#/components/responses/TooManyRequests'
  /books/{bookId}:
    get:
      operationId: getBook
      responses:
        '429':
          $ref: '#/components/responses/TooManyRequests'
components:
  responses:
    TooManyRequests:
      description: Too many requests. The limit is 100 requests per minute per client.
      headers:
        Retry-After:
          description: Seconds to wait before trying again
          schema:
            type: integer
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
```

**Bad**

```yaml
paths:
  /books:
    get:
      operationId: listBooks
      responses:
        '200':
          description: A page of books
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookList'
  /books/{bookId}:
    get:
      operationId: getBook
      responses:
        '429':
          $ref: '#/components/responses/TooManyRequests'
components:
  responses:
    TooManyRequests:
      description: Too many requests. The limit is 100 requests per minute per client.
      headers:
        Retry-After:
          description: Seconds to wait before trying again
          schema:
            type: integer
      content:
        application/problem+json:
          schema:
            $ref: '#/components/schemas/Problem'
```

## POS-017 · Could

Validation errors (`400` or `422` responses) could name the field, what was expected and what was received.

Source: [Section 2, pages 4–5](https://voyager.postman.com/pdf/developers-guide-to-ai-ready-apis.pdf#page=4)

**Good**

```yaml
responses:
  '400':
    description: The request has invalid fields
    content:
      application/problem+json:
        schema:
          $ref: '#/components/schemas/Problem'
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
responses:
  '400':
    description: Bad request
    content:
      application/json:
        example:
          error: Invalid request
```