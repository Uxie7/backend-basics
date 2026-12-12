# 02 - REST Principles

REST (Representational State Transfer) is an architectural style defined by Roy Fielding in his 2000 doctoral dissertation. It describes how distributed systems such as the web can be designed around **resources**, **representations**, and **uniform operations**.

| Term | Meaning | Example |
|---|---|---|
| Resource | Any named concept in the system | A user, an order |
| URI | The identifier/address of a resource | `/users/42` |
| Representation | A serialized view of a resource's state | JSON body of the user |
| Operation | A standard HTTP method applied to a resource | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |

---

## 1. The Six Constraints

| Constraint | Meaning | Practical consequence |
|---|---|---|
| Client-server | UI concerns are separated from data/storage concerns | Frontend and backend evolve and deploy independently |
| Stateless | Every request contains all information needed to process it | No server-side session needed; any instance can serve any request |
| Cacheable | Responses declare whether they may be cached | `Cache-Control`, `ETag`, `Last-Modified` |
| Uniform interface | One consistent way to interact with all resources | Resource URIs, standard methods, self-descriptive messages |
| Layered system | Client cannot tell whether it talks to the origin or an intermediary | Load balancers, API gateways, CDNs |
| Code on demand (optional) | Server may send executable code to the client | Rare; JavaScript delivery is the usual example |

### Statelessness in practice

```http
GET /orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

The token travels with every request; the server does not remember who the client is between calls. Benefits: horizontal scaling, simple failover, easier testing. Cost: slightly larger requests and the need to validate credentials each time.

### Caching in practice

```http
HTTP/1.1 200 OK
ETag: "v7-a91f"
Cache-Control: max-age=60
```

On the next request the client sends `If-None-Match: "v7-a91f"`; if unchanged, the server replies `304 Not Modified` with no body, saving bandwidth.

---

## 2. Uniform Interface: Four Sub-Constraints

| Sub-constraint | Meaning |
|---|---|
| Resource identification | Each resource has a stable URI |
| Manipulation through representations | The client changes state by sending a representation (JSON) |
| Self-descriptive messages | Each message states how to process it (`Content-Type`, method, status code) |
| HATEOAS | Responses include links to related actions and resources |

HATEOAS example:

```json
{
  "id": 7,
  "status": "pending",
  "_links": {
    "self":   { "href": "/orders/7" },
    "cancel": { "href": "/orders/7/cancel", "method": "POST" },
    "items":  { "href": "/orders/7/items" }
  }
}
```

Most production APIs skip full HATEOAS. Interviewers mostly want to know that it exists and what it is for.

---

## 3. Richardson Maturity Model

A common way to describe how "RESTful" an API is.

| Level | Description | Example |
|---|---|---|
| 0 | Single endpoint, HTTP as a tunnel (RPC style) | `POST /api` with `{"action": "getUser"}` |
| 1 | Separate resources | `/users/42`, `/orders/7` |
| 2 | Correct HTTP methods and status codes | `DELETE /users/42` -> `204` |
| 3 | Hypermedia controls (HATEOAS) | Responses contain links |

Most real-world "REST" APIs sit at Level 2, which is a perfectly acceptable target.

---

## 4. Resource Modelling

| Guideline | Good | Avoid |
|---|---|---|
| Nouns for resources | `/invoices` | `/getInvoices` |
| Collection plus item | `/invoices`, `/invoices/9` | `/invoice?id=9` as the primary pattern |
| Relationships as nesting | `/users/42/orders` | `/getUserOrders?user=42` |
| Limit nesting depth | `/orders/7/items` | `/users/42/orders/7/items/3/reviews` |
| Actions as sub-resources | `POST /orders/7/cancel` | `POST /cancelOrder` |

Request/response symmetry: the same JSON shape that `GET` returns should generally be acceptable (minus read-only fields) for `PUT`.

---

## 5. Content Negotiation

The client states what it can send and receive; the server honors or rejects it.

| Header | Direction | Purpose |
|---|---|---|
| `Content-Type` | Request and response | Format of the body being sent (`application/json`) |
| `Accept` | Request | Formats the client can handle |
| Status `415 Unsupported Media Type` | Response | Server cannot read the request format |
| Status `406 Not Acceptable` | Response | Server cannot produce an acceptable format |

---

## 6. REST vs CRUD API vs RPC vs GraphQL

| Aspect | CRUD API | REST API | RPC-style API | GraphQL |
|---|---|---|---|---|
| Unit of design | Operations on data | Resources | Procedures/actions | Typed graph/schema |
| Endpoints | Any that do CRUD | Many, resource-based | Many, verb-based (`/createUser`) | Usually one (`/graphql`) |
| Over-fetching | Common | Common | Common | Client chooses fields |
| Caching | Depends | Natural via HTTP | Harder | Harder (single POST endpoint) |
| Best fit | Simple data services | Public and general web APIs | Internal actions, commands | Complex, nested, client-driven data needs |

---

## 7. Common Misconceptions

| Misconception | Reality |
|---|---|
| REST requires JSON | REST is format-agnostic; JSON is the convention |
| REST requires HTTP | It is usually implemented over HTTP, but the style is protocol-independent |
| Any JSON-over-HTTP API is REST | Only if it follows the constraints; many are RPC-style |
| Stateless means no data is stored | Resource state is stored; only *client session* state is kept off the server |
| `PUT` and `POST` are interchangeable | They differ in idempotency and who chooses the resource URI |

---

## 8. Checklist for a RESTful Endpoint

```text
[ ] URI identifies a resource (noun, plural)
[ ] Method matches the intent (GET/POST/PUT/PATCH/DELETE)
[ ] Request/response bodies are JSON with proper Content-Type
[ ] Status codes are accurate (201, 204, 400, 404, 409, 422)
[ ] No client session state held on the server
[ ] List endpoints are paginated
[ ] Errors use a consistent structure
```

---

## Summary

| Question | Short answer |
|---|---|
| What is REST? | An architectural style that models an API as resources manipulated through standard HTTP methods |
| Why stateless? | Scalability and simplicity: any server instance can handle any request |
| Most important constraints? | Stateless, uniform interface, client-server, cacheable |
| What is HATEOAS? | Responses carry links that tell the client what it can do next |
