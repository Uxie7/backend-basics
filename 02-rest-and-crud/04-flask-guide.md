# 04 - Flask Guide

Flask is a lightweight WSGI micro-framework for Python. It ships with routing, request/response handling, and templating (Jinja2), and leaves everything else (ORM, validation, auth) to extensions.

| Aspect | Flask |
|---|---|
| Interface | WSGI (synchronous) |
| Validation | Manual or via libraries (Pydantic, Marshmallow) |
| API docs | Via extensions (`flask-smorest`, `flasgger`) |
| Install | `pip install flask flask-sqlalchemy` |
| Dev server | `flask --app app run --debug` |
| Production server | `gunicorn -w 4 "app:create_app()"` |

---

## 1. Minimal CRUD API (in-memory)

```python
from flask import Flask, jsonify, request

app = Flask(__name__)
items, next_id = {}, 1


@app.post("/items")
def create_item():
    global next_id
    data = request.get_json(silent=True) or {}
    if "name" not in data:
        return jsonify(error="name is required"), 400
    item = {"id": next_id, "name": data["name"]}
    items[next_id] = item
    next_id += 1
    return jsonify(item), 201, {"Location": f"/items/{item['id']}"}


@app.get("/items")
def list_items():
    return jsonify(list(items.values()))


@app.get("/items/<int:item_id>")
def get_item(item_id):
    item = items.get(item_id)
    if item is None:
        return jsonify(error="Item not found"), 404
    return jsonify(item)


@app.put("/items/<int:item_id>")
def replace_item(item_id):
    if item_id not in items:
        return jsonify(error="Item not found"), 404
    data = request.get_json(silent=True) or {}
    if "name" not in data:
        return jsonify(error="name is required"), 400
    items[item_id] = {"id": item_id, "name": data["name"]}
    return jsonify(items[item_id])


@app.patch("/items/<int:item_id>")
def update_item(item_id):
    item = items.get(item_id)
    if item is None:
        return jsonify(error="Item not found"), 404
    item.update({k: v for k, v in (request.get_json(silent=True) or {}).items() if k != "id"})
    return jsonify(item)


@app.delete("/items/<int:item_id>")
def delete_item(item_id):
    if items.pop(item_id, None) is None:
        return jsonify(error="Item not found"), 404
    return "", 204
```

---

## 2. Request and Response API

| Need | Code |
|---|---|
| JSON body | `request.get_json(silent=True)` (returns `None` instead of raising on bad JSON) |
| Query string | `request.args.get("page", 1, type=int)` |
| Headers | `request.headers.get("Authorization")` |
| Path variable | `@app.get("/items/<int:item_id>")` |
| Form / file upload | `request.form`, `request.files["file"]` |
| JSON response with status | `return jsonify(data), 201` |
| Custom headers | `return jsonify(data), 201, {"Location": "/items/1"}` |
| Abort with error | `abort(404)` |

---

## 3. Application Factory and Blueprints

The factory pattern avoids global state, supports multiple configs, and makes testing easier.

```python
# app/__init__.py
from flask import Flask
from .extensions import db
from .routes.items import items_bp

def create_app(config=None):
    app = Flask(__name__)
    app.config["SQLALCHEMY_DATABASE_URI"] = "sqlite:///app.db"
    if config:
        app.config.update(config)
    db.init_app(app)
    app.register_blueprint(items_bp)
    with app.app_context():
        db.create_all()
    return app
```

```python
# app/extensions.py
from flask_sqlalchemy import SQLAlchemy
db = SQLAlchemy()
```

Suggested layout:

```text
app/
  __init__.py        # create_app
  extensions.py      # db, cors, limiter objects
  models.py          # SQLAlchemy models
  schemas.py         # validation (Pydantic/Marshmallow)
  routes/
    items.py         # Blueprint
tests/
  test_items.py
run.py
```

---

## 4. CRUD with SQLAlchemy

```python
# app/models.py
from .extensions import db

class Item(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    name = db.Column(db.String(100), nullable=False)
    price = db.Column(db.Float, default=0.0)

    def to_dict(self):
        return {"id": self.id, "name": self.name, "price": self.price}
```

```python
# app/routes/items.py
from flask import Blueprint, jsonify, request, abort
from ..extensions import db
from ..models import Item

items_bp = Blueprint("items", __name__, url_prefix="/api/v1/items")


@items_bp.post("")
def create():
    data = request.get_json(silent=True) or {}
    if not data.get("name"):
        return jsonify(error="name is required"), 400
    item = Item(name=data["name"], price=data.get("price", 0))
    db.session.add(item)
    db.session.commit()
    return jsonify(item.to_dict()), 201


@items_bp.get("")
def list_items():
    page = request.args.get("page", 1, type=int)
    size = min(request.args.get("size", 10, type=int), 100)
    q = Item.query.order_by(Item.id).paginate(page=page, per_page=size, error_out=False)
    return jsonify(data=[i.to_dict() for i in q.items], page=page, total=q.total)


@items_bp.get("/<int:item_id>")
def get_one(item_id):
    return jsonify(db.get_or_404(Item, item_id).to_dict())


@items_bp.patch("/<int:item_id>")
def update(item_id):
    item = db.get_or_404(Item, item_id)
    data = request.get_json(silent=True) or {}
    for field in ("name", "price"):
        if field in data:
            setattr(item, field, data[field])
    db.session.commit()
    return jsonify(item.to_dict())


@items_bp.delete("/<int:item_id>")
def delete(item_id):
    item = db.get_or_404(Item, item_id)
    db.session.delete(item)
    db.session.commit()
    return "", 204
```

---

## 5. Validation with Pydantic

Flask does not validate bodies by default. Pydantic keeps the rules declarative:

```python
from pydantic import BaseModel, Field, ValidationError

class ItemIn(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    price: float = Field(ge=0, default=0)

@items_bp.post("")
def create():
    try:
        payload = ItemIn.model_validate(request.get_json(silent=True) or {})
    except ValidationError as e:
        return jsonify(error={"code": "VALIDATION_ERROR", "details": e.errors()}), 422
    item = Item(**payload.model_dump())
    db.session.add(item)
    db.session.commit()
    return jsonify(item.to_dict()), 201
```

---

## 6. Error Handling and Hooks

```python
from werkzeug.exceptions import HTTPException

@app.errorhandler(HTTPException)
def handle_http_error(e):
    return jsonify(error={"code": e.name.upper().replace(" ", "_"), "message": e.description}), e.code

@app.errorhandler(Exception)
def handle_unexpected(e):
    app.logger.exception("Unhandled error")
    return jsonify(error={"code": "INTERNAL_ERROR", "message": "Something went wrong"}), 500
```

Request hooks (the basis of Flask middleware-style behavior):

```python
import time
from flask import g, request

@app.before_request
def start_timer():
    g.start = time.perf_counter()

@app.after_request
def log_request(response):
    ms = (time.perf_counter() - g.start) * 1000
    app.logger.info("%s %s -> %s (%.1f ms)", request.method, request.path, response.status_code, ms)
    return response
```

CORS and rate limiting are covered in `06-middleware-security`.

---

## 7. Testing with the Flask Test Client

```python
import pytest
from app import create_app

@pytest.fixture
def client():
    app = create_app({"TESTING": True, "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:"})
    return app.test_client()

def test_create_and_get(client):
    res = client.post("/api/v1/items", json={"name": "pen", "price": 5})
    assert res.status_code == 201
    item_id = res.get_json()["id"]
    assert client.get(f"/api/v1/items/{item_id}").status_code == 200

def test_missing_item_returns_404(client):
    assert client.get("/api/v1/items/999").status_code == 404
```

---

## 8. Common Extensions

| Need | Extension |
|---|---|
| ORM | Flask-SQLAlchemy |
| Migrations | Flask-Migrate (Alembic) |
| CORS | flask-cors |
| JWT auth | Flask-JWT-Extended |
| Rate limiting | Flask-Limiter |
| OpenAPI docs | flask-smorest, flasgger |
| Caching | Flask-Caching |

---

## Summary

| Question | Short answer |
|---|---|
| What is Flask? | A minimal WSGI micro-framework; you choose the components around it |
| Why the application factory? | Clean configuration, no import-time global state, easy testing |
| How do you split routes? | Blueprints, one per feature area |
| How do you validate input? | Pydantic or Marshmallow in the handler; Flask does not do it automatically |
