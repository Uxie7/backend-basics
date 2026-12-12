# 03 - OpenAPI and Swagger

An API is only as usable as its documentation. **OpenAPI** is a standard, machine-readable way to describe a REST API, so the same description can drive interactive docs, client libraries, mock servers, validation, and tests.

---

## 1. OpenAPI vs Swagger

| Term | What it is |
|---|---|
| OpenAPI Specification (OAS) | The standard format (YAML or JSON) for describing HTTP APIs; maintained by the OpenAPI Initiative. Current versions: 3.0.x and 3.1.x |
| Swagger | The original name of the spec (Swagger 2.0 became OpenAPI 3.0), and today the name of a family of tools from SmartBear |
| Swagger UI | Interactive, browser-based documentation that lets you read and try endpoints |
| Swagger Editor | Browser editor for writing and validating OpenAPI documents |
| Swagger Codegen / OpenAPI Generator | Generate client SDKs and server stubs from a spec |
| ReDoc | Alternative documentation renderer with a three-panel layout |

Short version: **OpenAPI is the specification; Swagger is the tooling** (and the old name).

### What a spec enables

| Use | Benefit |
|---|---|
| Interactive documentation | Try endpoints from the browser |
| Client SDK generation | Typed clients in many languages without hand-writing them |
| Mock servers | Frontend can build against the API before the backend exists |
| Request and response validation | Reject or detect non-conforming data |
| Contract and fuzz testing | Generate tests from the spec |
| Linting and governance | Enforce naming and design rules across teams |
| Breaking-change detection | Compare versions in CI |

---

## 2. Anatomy of an OpenAPI Document

```yaml
openapi: 3.1.0

info:
  title: Items API
  version: 1.0.0
  description: Manage items. Authenticate with a bearer token.

servers:
  - url: https://api.example.com/v1
    description: Production
  - url: http://localhost:8000
    description: Local development

tags:
  - name: items
    description: Operations on items

paths:
  /items:
    get:
      tags: [items]
      summary: List items
      operationId: listItems
      parameters:
        - name: limit
          in: query
          schema: { type: integer, minimum: 1, maximum: 100, default: 20 }
        - name: cursor
          in: query
          schema: { type: string }
      responses:
        "200":
          description: A page of items
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ItemPage"
    post:
      tags: [items]
      summary: Create an item
      operationId: createItem
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/ItemCreate"
            example: { name: "Pen", price: 10.5 }
      responses:
        "201":
          description: Created
          headers:
            Location:
              schema: { type: string }
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Item"
        "401": { $ref: "#/components/responses/Unauthorized" }
        "422": { $ref: "#/components/responses/ValidationError" }

  /items/{itemId}:
    parameters:
      - name: itemId
        in: path
        required: true
        schema: { type: integer }
    get:
      tags: [items]
      summary: Get an item
      operationId: getItem
      responses:
        "200":
          description: The item
          content:
            application/json:
              schema: { $ref: "#/components/schemas/Item" }
        "404": { $ref: "#/components/responses/NotFound" }
    delete:
      tags: [items]
      summary: Delete an item
      operationId: deleteItem
      security:
        - bearerAuth: []
      responses:
        "204": { description: Deleted }
        "404": { $ref: "#/components/responses/NotFound" }

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

  schemas:
    ItemCreate:
      type: object
      required: [name]
      additionalProperties: false
      properties:
        name: { type: string, minLength: 1, maxLength: 100 }
        price: { type: number, minimum: 0, default: 0 }
    Item:
      allOf:
        - $ref: "#/components/schemas/ItemCreate"
        - type: object
          required: [id]
          properties:
            id: { type: integer, readOnly: true }
    ItemPage:
      type: object
      properties:
        data:
          type: array
          items: { $ref: "#/components/schemas/Item" }
        next_cursor: { type: [string, "null"] }
    Error:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message]
          properties:
            code: { type: string }
            message: { type: string }
            details: { type: array, items: { type: object } }
            request_id: { type: string }

  responses:
    Unauthorized:
      description: Missing or invalid credentials
      content:
        application/json:
          schema: { $ref: "#/components/schemas/Error" }
    NotFound:
      description: Resource not found
      content:
        application/json:
          schema: { $ref: "#/components/schemas/Error" }
    ValidationError:
      description: Request validation failed
      content:
        application/json:
          schema: { $ref: "#/components/schemas/Error" }
```

| Section | Purpose |
|---|---|
| `openapi` | Spec version |
| `info` | Title, version, description, contact, license |
| `servers` | Base URLs (production, staging, local) |
| `paths` | Each URL, its HTTP methods, parameters, bodies, and responses |
| `components` | Reusable schemas, parameters, responses, and security schemes referenced with `$ref` |
| `security` | Which authentication schemes apply globally or per operation |
| `tags` | Groups operations in the UI |
| `operationId` | Unique operation name; used as function names in generated clients |

Parameter locations (`in`): `path`, `query`, `header`, `cookie`. Reusing definitions through `components` and `$ref` keeps the document consistent.

---

## 3. FastAPI: Automatic OpenAPI

FastAPI builds the spec from your route signatures and Pydantic models.

| URL | Content |
|---|---|
| `/docs` | Swagger UI (interactive) |
| `/redoc` | ReDoc |
| `/openapi.json` | The raw OpenAPI document |

### Making the generated docs good

```python
from fastapi import FastAPI, HTTPException, status
from pydantic import BaseModel, Field

tags_metadata = [
    {"name": "items", "description": "Create, read, update, and delete items."},
    {"name": "auth", "description": "Login and token management."},
]

app = FastAPI(
    title="Items API",
    version="1.0.0",
    summary="Inventory items service",
    description="Manage items. Most endpoints require a bearer token obtained from `/auth/login`.",
    openapi_tags=tags_metadata,
    contact={"name": "API Support", "email": "support@example.com"},
)


class ErrorResponse(BaseModel):
    error: dict


class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100, description="Display name", examples=["Pen"])
    price: float = Field(default=0, ge=0, description="Unit price in INR", examples=[10.5])

    model_config = {"json_schema_extra": {"examples": [{"name": "Pen", "price": 10.5}]}}


class Item(ItemCreate):
    id: int


@app.post(
    "/items",
    response_model=Item,
    status_code=status.HTTP_201_CREATED,
    tags=["items"],
    summary="Create an item",
    description="Creates an item and returns it with its generated `id`.",
    responses={
        409: {"model": ErrorResponse, "description": "An item with this name already exists"},
        422: {"model": ErrorResponse, "description": "Validation failed"},
    },
)
def create_item(payload: ItemCreate):
    """The docstring is also used as the endpoint description if `description` is not set."""
    ...
```

| Feature | Effect in the docs |
|---|---|
| `response_model` | Documents (and filters) the response schema |
| `status_code` | Default success code shown |
| `responses={...}` | Documents additional error responses |
| `tags`, `summary`, `description` | Grouping and readable text |
| `Field(description=..., examples=...)` | Per-field documentation and sample values |
| `deprecated=True` | Marks an endpoint deprecated |
| `OAuth2PasswordBearer`, `HTTPBearer` | Adds an **Authorize** button with the security scheme |
| `include_in_schema=False` | Hides a route from the docs |

Operational notes:

```python
app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)       # disable docs in production if the API is private
```

Export the spec for tooling and CI:

```bash
curl http://localhost:8000/openapi.json -o openapi.json
```

Customizing the generated schema (add servers, security, vendor extensions):

```python
from fastapi.openapi.utils import get_openapi

def custom_openapi():
    if app.openapi_schema:
        return app.openapi_schema
    schema = get_openapi(title=app.title, version=app.version, routes=app.routes)
    schema["servers"] = [{"url": "https://api.example.com"}]
    app.openapi_schema = schema
    return schema

app.openapi = custom_openapi
```

---

## 4. Flask

Flask does not generate OpenAPI by itself. Common options:

| Library | Approach |
|---|---|
| `flask-smorest` | Marshmallow schemas plus blueprints produce OpenAPI 3 and Swagger UI |
| `apiflask` | Flask-compatible framework with Pydantic-like schema support and automatic OpenAPI |
| `flask-restx` | Namespaces, models, and Swagger UI (Swagger 2.0 output) |
| `flasgger` | Writes the spec from YAML in docstrings |
| `spectree` | Pydantic-based validation and OpenAPI generation for Flask, Falcon, and others |

Minimal `flask-smorest` shape (check the library docs for current configuration keys):

```python
from flask import Flask
from flask.views import MethodView
from flask_smorest import Api, Blueprint
import marshmallow as ma

app = Flask(__name__)
app.config.update(
    API_TITLE="Items API", API_VERSION="v1", OPENAPI_VERSION="3.0.3",
    OPENAPI_URL_PREFIX="/", OPENAPI_SWAGGER_UI_PATH="/docs",
    OPENAPI_SWAGGER_UI_URL="https://cdn.jsdelivr.net/npm/swagger-ui-dist/",
)
api = Api(app)
blp = Blueprint("items", "items", url_prefix="/items", description="Operations on items")


class ItemSchema(ma.Schema):
    id = ma.fields.Int(dump_only=True)
    name = ma.fields.Str(required=True, validate=ma.validate.Length(min=1, max=100))
    price = ma.fields.Float(load_default=0)


@blp.route("/")
class Items(MethodView):
    @blp.response(200, ItemSchema(many=True))
    def get(self):
        return list_items()

    @blp.arguments(ItemSchema)
    @blp.response(201, ItemSchema)
    def post(self, data):
        return create_item(data)


api.register_blueprint(blp)
```

---

## 5. Express (swagger-jsdoc and swagger-ui-express)

```javascript
const swaggerJsdoc = require("swagger-jsdoc");
const swaggerUi = require("swagger-ui-express");

const spec = swaggerJsdoc({
  definition: {
    openapi: "3.0.3",
    info: { title: "Items API", version: "1.0.0" },
    components: { securitySchemes: { bearerAuth: { type: "http", scheme: "bearer", bearerFormat: "JWT" } } },
  },
  apis: ["./routes/*.js"],                        // files containing @openapi comments
});

app.use("/docs", swaggerUi.serve, swaggerUi.setup(spec));
app.get("/openapi.json", (req, res) => res.json(spec));
```

```javascript
// routes/items.js
/**
 * @openapi
 * /items/{id}:
 *   get:
 *     summary: Get an item
 *     tags: [items]
 *     parameters:
 *       - in: path
 *         name: id
 *         required: true
 *         schema: { type: integer }
 *     responses:
 *       200:
 *         description: The item
 *       404:
 *         description: Not found
 */
router.get("/:id", getItem);
```

For TypeScript, schema-first approaches such as `zod-to-openapi`, `tsoa`, or NestJS decorators generate the spec from types.

---

## 6. Design-First vs Code-First

| | Design-first | Code-first |
|---|---|---|
| Process | Write the OpenAPI document, review it, then implement | Write code; generate the spec from it |
| Strengths | Agree on the contract early; frontend and backend work in parallel; mock server available immediately | Spec never drifts from the code; low effort |
| Weaknesses | Risk of the spec and implementation diverging unless validated | Contract is shaped by implementation details; weaker upfront review |
| Typical fit | Public APIs, multiple teams, long-lived contracts | Internal services, FastAPI-style projects |

In both, keep the spec in version control, review changes to it in pull requests, and validate it in CI.

---

## 7. Tooling Around the Spec

| Task | Tool and command |
|---|---|
| Lint the spec against style rules | `spectral lint openapi.yaml` |
| Preview or edit | Swagger Editor, Redocly, VS Code OpenAPI extensions |
| Mock server from the spec | `prism mock openapi.yaml` (Stoplight Prism) |
| Generate a client SDK | `openapi-generator-cli generate -i openapi.yaml -g python -o client` |
| Generate TypeScript types | `npx openapi-typescript http://localhost:8000/openapi.json -o schema.d.ts` |
| Fuzz and contract test the live API | `schemathesis run http://localhost:8000/openapi.json` |
| Detect breaking changes between versions | `oasdiff breaking old.yaml new.yaml` |
| Import into a client | Postman and Insomnia import OpenAPI files as collections |
| Publish developer docs | Redoc, Redocly, Stoplight, Readme, or hosted Swagger UI |

CI example:

```yaml
- run: npx @stoplight/spectral-cli lint openapi.yaml
- run: oasdiff breaking origin-openapi.yaml openapi.yaml --fail-on ERR
```

---

## 8. Writing Documentation People Can Use

| Practice | Reason |
|---|---|
| Describe every endpoint, parameter, and field in plain language, including units, formats, and constraints | The schema alone does not explain meaning |
| Provide realistic request and response examples | Fastest way to understand an API |
| Document every error response with its code and when it occurs | Clients must handle them |
| Document authentication clearly: how to obtain tokens, scopes, expiry, refresh | Most common integration blocker |
| State pagination, filtering, sorting, and rate-limit rules | Avoids misuse and support questions |
| Include a quick-start with a working `curl` | Gets developers to a first success quickly |
| Mark deprecated endpoints and publish removal dates | Gives clients time to migrate |
| Keep a changelog and version the API | Communicates change |
| Use consistent names and `operationId`s | Generated SDK method names read well |
| Never include real secrets or personal data in examples | Docs are often public |
| Keep docs and behavior in sync with automated checks | Stale docs are worse than none |

Quick-start example for a docs page:

```bash
# 1. Obtain a token
curl -X POST https://api.example.com/v1/auth/login -d "username=demo&password=demo-pass"

# 2. Create an item
curl -X POST https://api.example.com/v1/items \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Pen", "price": 10.5}'
```

---

## 9. Other Documentation Layers

| Layer | Audience | Examples |
|---|---|---|
| API reference (OpenAPI) | Integrators | Swagger UI, Redoc |
| Guides and tutorials | New users | "Create your first order", webhooks guide |
| README | Contributors | Setup, run, test, configuration |
| Architecture docs and ADRs (architecture decision records) | Engineers | Why PostgreSQL, why JWT |
| Runbooks | On-call engineers | How to respond to alerts, roll back, rotate secrets |
| Code comments and docstrings | Maintainers | Why, not what |

---

## Summary

| Question | Short answer |
|---|---|
| OpenAPI vs Swagger? | OpenAPI is the specification; Swagger is the older name of the spec and the family of tools (Swagger UI, Editor, Codegen) |
| How does FastAPI document itself? | It generates an OpenAPI schema from routes and Pydantic models, served at `/openapi.json`, with Swagger UI at `/docs` and ReDoc at `/redoc` |
| What goes in `components`? | Reusable schemas, responses, parameters, and security schemes referenced via `$ref` |
| Design-first vs code-first? | Design-first writes the contract before the code; code-first generates the contract from the code |
| What can you generate from a spec? | Docs, client SDKs, server stubs, mock servers, tests, and breaking-change reports |
| How do you document Flask or Express? | Flask: `flask-smorest`, `apiflask`, `spectree`; Express: `swagger-jsdoc` with `swagger-ui-express` |
| How do you catch breaking changes? | Diff specs in CI (for example `oasdiff`) and enforce versioning rules |
