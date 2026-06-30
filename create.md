# create.md — Building ShopManager from Scratch

This document walks through recreating the **ShopManager** application end-to-end: a Flask REST API (`shopmanager-api`) backed by MySQL, and a Next.js 14 dashboard (`shopmanager-nextjs`) that consumes it. Every file is given in full so the project can be rebuilt by following the steps in order.

**Stack**

| Layer    | Technology                                                      |
|----------|------------------------------------------------------------------|
| Backend  | Flask 3, SQLAlchemy, Flask-JWT-Extended, MySQL (PyMySQL driver)  |
| Frontend | Next.js 14 (App Router), TypeScript, Tailwind CSS, shadcn/ui     |
| Auth     | JWT bearer tokens, role-based access (`admin` / `staff`)         |

**Feature set:** user auth, product/inventory CRUD with low-stock flags, order creation that deducts stock atomically, a stock-movement audit log, and a KPI dashboard.

---

## Part 1 — Backend: `shopmanager-api`

### 1.1 Prerequisites

- Python 3.11+
- A running MySQL server
- A MySQL database created in advance, e.g.:
  ```sql
  CREATE DATABASE shopmanager_db;
  ```

### 1.2 Scaffold the project

```bash
mkdir shopmanager-api && cd shopmanager-api
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate

mkdir -p app/controllers app/models app/routes
touch app/__init__.py app/config.py app/extensions.py app/middleware.py app/utils.py
touch app/controllers/__init__.py app/models/__init__.py app/routes/__init__.py
touch run.py requirements.txt .env .env.example .gitignore procfile
```

Final tree:

```
shopmanager-api/
├── .env                     # local secrets (not committed)
├── .env.example
├── .gitignore
├── procfile
├── requirements.txt
├── run.py
└── app/
    ├── __init__.py
    ├── config.py
    ├── extensions.py
    ├── middleware.py
    ├── utils.py
    ├── controllers/
    │   ├── __init__.py
    │   ├── auth_controller.py
    │   ├── product_controller.py
    │   ├── order_controller.py
    │   ├── stock_log_controller.py
    │   └── dashboard_controller.py
    ├── models/
    │   ├── __init__.py
    │   ├── user_model.py
    │   ├── product_model.py
    │   ├── order_model.py
    │   ├── order_item_model.py
    │   └── stock_log_model.py
    └── routes/
        ├── __init__.py
        ├── auth_routes.py
        ├── product_routes.py
        ├── order_routes.py
        ├── stock_log_routes.py
        └── dashboard_routes.py
```

### 1.3 Dependencies

**`requirements.txt`**

```txt
blinker==1.9.0
click==8.4.2
colorama==0.4.6
email-validator==2.2.0
Flask==3.1.3
flask-cors==6.0.5
Flask-JWT-Extended==4.7.4
Flask-Migrate==4.1.0
Flask-SQLAlchemy==3.1.1
greenlet==3.5.3
itsdangerous==2.2.0
Jinja2==3.1.6
MarkupSafe==3.0.3
PyJWT==2.13.0
PyMySQL==1.2.0
python-dotenv==1.2.2
SQLAlchemy==2.0.51
typing_extensions==4.15.0
tzdata==2026.2
Werkzeug==3.1.8
```

Install:

```bash
pip install -r requirements.txt
```

### 1.4 Environment variables

**`.env.example`**

```env
DB_NAME=shopmanager_db
DB_HOST=localhost
DB_PASSWORD=root123
JWT_SECRET_KEY=secretkey
JWT_TIMEOUT=15
DB_USER=root
```

Copy it to `.env` and fill in your real MySQL credentials and a strong `JWT_SECRET_KEY`.

**`.gitignore`**

```gitignore
venv/
__pycache__/
.env
```

### 1.5 Config and extensions

**`app/config.py`** — reads env vars and builds the SQLAlchemy connection string.

```python
from datetime import timedelta
import os

from dotenv import load_dotenv

load_dotenv()

class Config:
    DB_USER = os.getenv("DB_USER", "root")
    DB_PASSWORD = os.getenv("DB_PASSWORD", "root123")
    DB_HOST = os.getenv("DB_HOST", "localhost")
    DB_NAME = os.getenv("DB_NAME", "shopmanager_db")

    SQLALCHEMY_DATABASE_URI = (
        f"mysql+pymysql://{DB_USER}:{DB_PASSWORD}@{DB_HOST}/{DB_NAME}"
    )
    SQLALCHEMY_TRACK_MODIFICATIONS = False
    JWT_SECRET_KEY = os.getenv("JWT_SECRET_KEY", "super-secret-key-change-me")
    JWT_TIMEOUT = timedelta(
        minutes=int(os.getenv("JWT_ACCESS_TOKEN_EXPIRES_MINUTES", "15"))
    )
```

**`app/extensions.py`** — shared SQLAlchemy and JWT instances (avoids circular imports).

```python
from flask_sqlalchemy import SQLAlchemy
from flask_jwt_extended import JWTManager


db = SQLAlchemy()
jwt = JWTManager()
```

**`app/utils.py`** — single timezone-aware timestamp helper used by every model.

```python
from datetime import datetime, timezone

def utc_now():
    return datetime.now(timezone.utc)
```

**`app/middleware.py`** — role-gating decorator used on admin-only routes.

```python
from functools import wraps
from flask import jsonify
from flask_jwt_extended import verify_jwt_in_request, current_user


def roles_required(*roles):
    """Decorator to restrict route access to specific user roles."""
    def decorator(fn):
        @wraps(fn)
        def wrapper(*args, **kwargs):
            verify_jwt_in_request()
            if not current_user:
                return jsonify({"error": "User not found."}), 404
            if current_user.role not in roles:
                return jsonify({"error": "Access forbidden: insufficient permissions."}), 403
            return fn(*args, **kwargs)
        return wrapper
    return decorator
```

### 1.6 Models

**`app/models/user_model.py`**

```python
from app.extensions import db
from app.utils import utc_now
from werkzeug.security import generate_password_hash, check_password_hash


class User(db.Model):
    __tablename__ = "users"

    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    username = db.Column(db.String(120), nullable=False, unique=True)
    password = db.Column(db.String(255), nullable=False)
    role = db.Column(db.String(10), default="staff")
    created_at = db.Column(db.DateTime, default=utc_now)

    orders = db.relationship("Order", back_populates="created_by_user", lazy=True)

    def set_password(self, password):
        self.password = generate_password_hash(password)

    def check_password(self, password):
        return check_password_hash(self.password, password)

    def to_dict(self):
        return {
            "id": self.id,
            "username": self.username,
            "role": self.role,
            "created_at": self.created_at.isoformat() if self.created_at else None,
        }
```

**`app/models/product_model.py`**

```python
from app.extensions import db
from app.utils import utc_now


class Product(db.Model):
    __tablename__ = "products"

    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    name = db.Column(db.String(255), nullable=False)
    sku = db.Column(db.String(100), nullable=False, unique=True)
    price = db.Column(db.Float, nullable=False)
    quantity = db.Column(db.Integer, nullable=False, default=0)
    category = db.Column(db.String(100), nullable=False)
    low_stock_threshold = db.Column(db.Integer, default=10)
    low_stock_flag = db.Column(db.Boolean, default=False)
    created_at = db.Column(db.DateTime, default=utc_now)

    order_items = db.relationship("OrderItem", back_populates="product", lazy=True)
    stock_logs = db.relationship("StockLog", back_populates="product", lazy=True)

    def update_low_stock_flag(self):
        self.low_stock_flag = self.quantity < self.low_stock_threshold

    def to_dict(self):
        return {
            "id": self.id,
            "name": self.name,
            "sku": self.sku,
            "price": self.price,
            "quantity": self.quantity,
            "category": self.category,
            "low_stock_threshold": self.low_stock_threshold,
            "low_stock_flag": self.low_stock_flag,
            "created_at": self.created_at.isoformat() if self.created_at else None,
        }
```

**`app/models/order_model.py`**

```python
from app.extensions import db
from app.utils import utc_now


class Order(db.Model):
    __tablename__ = "orders"

    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    order_number = db.Column(db.String(50), nullable=False, unique=True)
    total_amount = db.Column(db.Float, nullable=False, default=0.0)
    created_by = db.Column(db.Integer, db.ForeignKey("users.id"), nullable=False)
    created_at = db.Column(db.DateTime, default=utc_now)

    created_by_user = db.relationship("User", back_populates="orders")
    items = db.relationship("OrderItem", back_populates="order", lazy=True)

    def to_dict(self):
        return {
            "id": self.id,
            "order_number": self.order_number,
            "total_amount": self.total_amount,
            "created_by": self.created_by,
            "created_by_username": self.created_by_user.username if self.created_by_user else None,
            "created_at": self.created_at.isoformat() if self.created_at else None,
        }

    def to_dict_with_items(self):
        result = self.to_dict()
        result["items"] = [item.to_dict() for item in self.items]
        return result
```

**`app/models/order_item_model.py`**

```python
from app.extensions import db


class OrderItem(db.Model):
    __tablename__ = "order_items"

    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    order_id = db.Column(db.Integer, db.ForeignKey("orders.id"), nullable=False)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)
    quantity_sold = db.Column(db.Integer, nullable=False)
    unit_price = db.Column(db.Float, nullable=False)
    subtotal = db.Column(db.Float, nullable=False)

    order = db.relationship("Order", back_populates="items")
    product = db.relationship("Product", back_populates="order_items")

    def to_dict(self):
        return {
            "id": self.id,
            "order_id": self.order_id,
            "product_id": self.product_id,
            "product_name": self.product.name if self.product else None,
            "quantity_sold": self.quantity_sold,
            "unit_price": self.unit_price,
            "subtotal": self.subtotal,
        }
```

**`app/models/stock_log_model.py`**

```python
from app.extensions import db
from app.utils import utc_now


class StockLog(db.Model):
    __tablename__ = "stock_logs"

    id = db.Column(db.Integer, primary_key=True, autoincrement=True)
    product_id = db.Column(db.Integer, db.ForeignKey("products.id"), nullable=False)
    change_type = db.Column(db.String(20), nullable=False)  # 'sale', 'restock', 'adjustment'
    quantity_change = db.Column(db.Integer, nullable=False)  # negative = reduction
    quantity_after = db.Column(db.Integer, nullable=False)
    reference_id = db.Column(db.Integer, db.ForeignKey("orders.id"), nullable=True)
    created_at = db.Column(db.DateTime, default=utc_now)

    product = db.relationship("Product", back_populates="stock_logs")

    def to_dict(self):
        return {
            "id": self.id,
            "product_id": self.product_id,
            "product_name": self.product.name if self.product else None,
            "change_type": self.change_type,
            "quantity_change": self.quantity_change,
            "quantity_after": self.quantity_after,
            "reference_id": self.reference_id,
            "created_at": self.created_at.isoformat() if self.created_at else None,
        }
```

**`app/models/__init__.py`** — exposes every model from one place.

```python
from app.models.user_model import User
from app.models.product_model import Product
from app.models.order_model import Order
from app.models.order_item_model import OrderItem
from app.models.stock_log_model import StockLog

__all__ = ["User", "Product", "Order", "OrderItem", "StockLog"]
```

### 1.7 Controllers (business logic)

**`app/controllers/auth_controller.py`**

```python
from flask import jsonify, request
from flask_jwt_extended import create_access_token

from app.extensions import db
from app.models.user_model import User


def _validate_register_payload(data):
    errors = []

    if not data:
        return ["Request body is required."]

    username = data.get("username")
    if username is None or str(username).strip() == "":
        errors.append("username is required.")

    password = data.get("password")
    if password is None or str(password).strip() == "":
        errors.append("password is required.")
    elif len(str(password)) <= 6:
        errors.append("password must contain more than 6 characters.")

    role = data.get("role", "staff")
    if role not in ("admin", "staff"):
        errors.append("role must be 'admin' or 'staff'.")

    return errors


def _validate_login_payload(data):
    errors = []

    if not data:
        return ["Request body is required."]

    username = data.get("username")
    if username is None or str(username).strip() == "":
        errors.append("username is required.")

    password = data.get("password")
    if password is None or str(password).strip() == "":
        errors.append("password is required.")

    return errors


def register():
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Request body is required."}), 400

    errors = _validate_register_payload(data)
    if errors:
        return jsonify({"errors": errors}), 400

    try:
        existing = User.query.filter_by(username=str(data.get("username")).strip()).first()
        if existing:
            return jsonify({"error": "Username already exists."}), 409

        user = User(
            username=str(data.get("username")).strip(),
            role=data.get("role", "staff"),
        )
        user.set_password(str(data.get("password")))

        db.session.add(user)
        db.session.commit()
        return jsonify({"message": "User registered successfully.", "user": user.to_dict()}), 201
    except Exception:
        db.session.rollback()
        return jsonify({"error": "An internal server error occurred."}), 500


def login():
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Request body is required."}), 400

    errors = _validate_login_payload(data)
    if errors:
        return jsonify({"errors": errors}), 400

    try:
        username_str = str(data.get("username")).strip()
        user = User.query.filter_by(username=username_str).first()

        if not user or not user.check_password(str(data.get("password"))):
            return jsonify({"error": "Invalid username or password."}), 401

        access_token = create_access_token(identity=str(user.id))
        return jsonify({
            "message": "Login successful.",
            "access_token": access_token,
            "user": user.to_dict()
        }), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500
```

**`app/controllers/product_controller.py`**

```python
from flask import jsonify, request
from flask_jwt_extended import current_user

from app.extensions import db
from app.models.product_model import Product
from app.models.stock_log_model import StockLog


def _validate_product_payload(data, is_update=False):
    errors = []

    if not data:
        return ["Request body is required."]

    if not is_update or "name" in data:
        name = data.get("name")
        if name is None or str(name).strip() == "":
            errors.append("name is required.")

    if not is_update or "sku" in data:
        sku = data.get("sku")
        if sku is None or str(sku).strip() == "":
            errors.append("sku is required.")

    if not is_update or "price" in data:
        price = data.get("price")
        if price is None:
            errors.append("price is required.")
        else:
            try:
                if float(price) < 0:
                    errors.append("price must be a non-negative number.")
            except (ValueError, TypeError):
                errors.append("price must be a valid number.")

    if not is_update or "quantity" in data:
        quantity = data.get("quantity")
        if quantity is None:
            errors.append("quantity is required.")
        else:
            try:
                if int(quantity) < 0:
                    errors.append("quantity must be a non-negative integer.")
            except (ValueError, TypeError):
                errors.append("quantity must be a valid integer.")

    if not is_update or "category" in data:
        category = data.get("category")
        if category is None or str(category).strip() == "":
            errors.append("category is required.")

    return errors


def get_all_products():
    try:
        products = Product.query.all()
        return jsonify({"products": [p.to_dict() for p in products]}), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500


def get_product(product_id):
    try:
        product = db.session.get(Product, product_id)
        if not product:
            return jsonify({"error": "Product not found."}), 404
        return jsonify({"product": product.to_dict()}), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500


def create_product():
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Request body is required."}), 400

    errors = _validate_product_payload(data)
    if errors:
        return jsonify({"errors": errors}), 400

    try:
        existing = Product.query.filter_by(sku=str(data.get("sku")).strip()).first()
        if existing:
            return jsonify({"error": "SKU already exists."}), 409

        product = Product(
            name=str(data.get("name")).strip(),
            sku=str(data.get("sku")).strip(),
            price=float(data.get("price")),
            quantity=int(data.get("quantity")),
            category=str(data.get("category")).strip(),
            low_stock_threshold=int(data.get("low_stock_threshold", 10)),
        )
        product.update_low_stock_flag()

        db.session.add(product)
        db.session.commit()

        # Log initial stock if quantity > 0
        if product.quantity > 0:
            log = StockLog(
                product_id=product.id,
                change_type="adjustment",
                quantity_change=product.quantity,
                quantity_after=product.quantity,
            )
            db.session.add(log)
            db.session.commit()

        return jsonify({"message": "Product created successfully.", "product": product.to_dict()}), 201
    except Exception:
        db.session.rollback()
        return jsonify({"error": "An internal server error occurred."}), 500


def update_product(product_id):
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Request body is required."}), 400

    errors = _validate_product_payload(data, is_update=True)
    if errors:
        return jsonify({"errors": errors}), 400

    try:
        product = db.session.get(Product, product_id)
        if not product:
            return jsonify({"error": "Product not found."}), 404

        old_quantity = product.quantity

        if "name" in data:
            product.name = str(data["name"]).strip()
        if "sku" in data:
            existing = Product.query.filter_by(sku=str(data["sku"]).strip()).first()
            if existing and existing.id != product_id:
                return jsonify({"error": "SKU already exists."}), 409
            product.sku = str(data["sku"]).strip()
        if "price" in data:
            product.price = float(data["price"])
        if "quantity" in data:
            product.quantity = int(data["quantity"])
        if "category" in data:
            product.category = str(data["category"]).strip()
        if "low_stock_threshold" in data:
            product.low_stock_threshold = int(data["low_stock_threshold"])

        product.update_low_stock_flag()

        # Log quantity change as adjustment
        if "quantity" in data and product.quantity != old_quantity:
            change = product.quantity - old_quantity
            log = StockLog(
                product_id=product.id,
                change_type="adjustment",
                quantity_change=change,
                quantity_after=product.quantity,
            )
            db.session.add(log)

        db.session.commit()
        return jsonify({"message": "Product updated successfully.", "product": product.to_dict()}), 200
    except Exception:
        db.session.rollback()
        return jsonify({"error": "An internal server error occurred."}), 500


def delete_product(product_id):
    try:
        product = db.session.get(Product, product_id)
        if not product:
            return jsonify({"error": "Product not found."}), 404

        db.session.delete(product)
        db.session.commit()
        return jsonify({"message": "Product deleted successfully."}), 200
    except Exception:
        db.session.rollback()
        return jsonify({"error": "An internal server error occurred."}), 500
```

**`app/controllers/order_controller.py`** — validates stock for every line item *before* committing anything, then deducts stock and writes audit logs inside one transaction.

```python
from flask import jsonify, request
from flask_jwt_extended import current_user

from app.extensions import db
from app.models.order_model import Order
from app.models.order_item_model import OrderItem
from app.models.product_model import Product
from app.models.stock_log_model import StockLog


def _generate_order_number():
    last = Order.query.order_by(Order.id.desc()).first()
    next_id = (last.id + 1) if last else 1
    return f"ORD-{next_id:03d}"


def _validate_order_payload(data):
    errors = []

    if not data:
        return ["Request body is required."]

    items = data.get("items")
    if not items or not isinstance(items, list) or len(items) == 0:
        errors.append("items is required and must be a non-empty list.")
        return errors

    for i, item in enumerate(items):
        if not isinstance(item, dict):
            errors.append(f"items[{i}] must be an object.")
            continue
        if item.get("product_id") is None:
            errors.append(f"items[{i}].product_id is required.")
        quantity = item.get("quantity_sold")
        if quantity is None:
            errors.append(f"items[{i}].quantity_sold is required.")
        else:
            try:
                if int(quantity) <= 0:
                    errors.append(f"items[{i}].quantity_sold must be a positive integer.")
            except (ValueError, TypeError):
                errors.append(f"items[{i}].quantity_sold must be a valid integer.")

    return errors


def create_order():
    data = request.get_json(silent=True)
    if not data:
        return jsonify({"error": "Request body is required."}), 400

    errors = _validate_order_payload(data)
    if errors:
        return jsonify({"errors": errors}), 400

    try:
        items_data = data.get("items")

        # Check stock availability for all items first
        resolved_items = []
        for item in items_data:
            product = db.session.get(Product, int(item["product_id"]))
            if not product:
                return jsonify({"error": f"Product with id {item['product_id']} not found."}), 404
            qty_sold = int(item["quantity_sold"])
            if product.quantity < qty_sold:
                return jsonify({
                    "error": f"Insufficient stock for '{product.name}'. Available: {product.quantity}, requested: {qty_sold}."
                }), 400
            resolved_items.append((product, qty_sold))

        # Create order
        order = Order(
            order_number=_generate_order_number(),
            total_amount=0.0,
            created_by=current_user.id,
        )
        db.session.add(order)
        db.session.flush()  # get order.id before commit

        total_amount = 0.0

        for product, qty_sold in resolved_items:
            subtotal = product.price * qty_sold
            total_amount += subtotal

            # Create order item
            order_item = OrderItem(
                order_id=order.id,
                product_id=product.id,
                quantity_sold=qty_sold,
                unit_price=product.price,
                subtotal=subtotal,
            )
            db.session.add(order_item)

            # Reduce stock
            product.quantity -= qty_sold
            product.update_low_stock_flag()

            # Write stock log
            log = StockLog(
                product_id=product.id,
                change_type="sale",
                quantity_change=-qty_sold,
                quantity_after=product.quantity,
                reference_id=order.id,
            )
            db.session.add(log)

        order.total_amount = total_amount
        db.session.commit()

        return jsonify({
            "message": "Order recorded successfully.",
            "order": order.to_dict_with_items()
        }), 201
    except Exception:
        db.session.rollback()
        return jsonify({"error": "An internal server error occurred."}), 500


def get_all_orders():
    try:
        orders = Order.query.order_by(Order.created_at.desc()).all()
        return jsonify({"orders": [o.to_dict() for o in orders]}), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500


def get_order(order_id):
    try:
        order = db.session.get(Order, order_id)
        if not order:
            return jsonify({"error": "Order not found."}), 404
        return jsonify({"order": order.to_dict_with_items()}), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500
```

**`app/controllers/dashboard_controller.py`**

```python
from flask import jsonify

from app.extensions import db
from app.models.order_model import Order
from app.models.order_item_model import OrderItem
from app.models.product_model import Product

from sqlalchemy import func


def get_dashboard():
    try:
        total_revenue = db.session.query(func.sum(Order.total_amount)).scalar() or 0.0
        total_orders = db.session.query(func.count(Order.id)).scalar() or 0
        total_units_sold = db.session.query(func.sum(OrderItem.quantity_sold)).scalar() or 0
        low_stock_count = db.session.query(func.count(Product.id)).filter(Product.low_stock_flag == True).scalar() or 0

        category_breakdown = (
            db.session.query(Product.category, func.count(Product.id).label("count"))
            .group_by(Product.category)
            .all()
        )

        return jsonify({
            "dashboard": {
                "total_revenue": round(total_revenue, 2),
                "total_orders": total_orders,
                "total_units_sold": total_units_sold,
                "low_stock_items": low_stock_count,
                "category_breakdown": [
                    {"category": row.category, "product_count": row.count}
                    for row in category_breakdown
                ],
            }
        }), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500
```

**`app/controllers/stock_log_controller.py`**

```python
from flask import jsonify, request

from app.extensions import db
from app.models.stock_log_model import StockLog
from app.models.product_model import Product


def get_all_logs():
    try:
        product_id = request.args.get("product_id", type=int)
        change_type = request.args.get("change_type")

        query = StockLog.query.order_by(StockLog.created_at.desc())

        if product_id:
            query = query.filter_by(product_id=product_id)
        if change_type:
            query = query.filter_by(change_type=change_type)

        logs = query.all()
        return jsonify({"stock_logs": [log.to_dict() for log in logs]}), 200
    except Exception:
        return jsonify({"error": "An internal server error occurred."}), 500
```

**`app/controllers/__init__.py`** can be left empty — controllers are imported directly by route modules.

### 1.8 Routes (thin Blueprint wrappers)

**`app/routes/auth_routes.py`**

```python
from flask import Blueprint
from app.controllers import auth_controller as ctrl

auth_bp = Blueprint("auth", __name__, url_prefix="/api/auth")

@auth_bp.route("/register", methods=["POST"])
def register():
    return ctrl.register()

@auth_bp.route("/login", methods=["POST"])
def login():
    return ctrl.login()
```

**`app/routes/product_routes.py`** — read routes need any valid JWT; write routes are admin-only.

```python
from flask import Blueprint
from flask_jwt_extended import jwt_required

from app.controllers import product_controller as ctrl
from app.middleware import roles_required

product_bp = Blueprint("products", __name__, url_prefix="/api/products")

@product_bp.route("/", methods=["GET"])
@jwt_required()
def get_all_products():
    return ctrl.get_all_products()

@product_bp.route("/<int:product_id>", methods=["GET"])
@jwt_required()
def get_product(product_id):
    return ctrl.get_product(product_id)

@product_bp.route("/", methods=["POST"])
@roles_required("admin")
def create_product():
    return ctrl.create_product()

@product_bp.route("/<int:product_id>", methods=["PUT"])
@roles_required("admin")
def update_product(product_id):
    return ctrl.update_product(product_id)

@product_bp.route("/<int:product_id>", methods=["DELETE"])
@roles_required("admin")
def delete_product(product_id):
    return ctrl.delete_product(product_id)
```

**`app/routes/order_routes.py`**

```python
from flask import Blueprint
from flask_jwt_extended import jwt_required

from app.controllers import order_controller as ctrl

order_bp = Blueprint("orders", __name__, url_prefix="/api/orders")

@order_bp.route("/", methods=["POST"])
@jwt_required()
def create_order():
    return ctrl.create_order()

@order_bp.route("/", methods=["GET"])
@jwt_required()
def get_all_orders():
    return ctrl.get_all_orders()

@order_bp.route("/<int:order_id>", methods=["GET"])
@jwt_required()
def get_order(order_id):
    return ctrl.get_order(order_id)
```

**`app/routes/dashboard_routes.py`**

```python
from flask import Blueprint
from flask_jwt_extended import jwt_required

from app.controllers import dashboard_controller as ctrl

dashboard_bp = Blueprint("dashboard", __name__, url_prefix="/api/dashboard")

@dashboard_bp.route("/", methods=["GET"])
@jwt_required()
def get_dashboard():
    return ctrl.get_dashboard()
```

**`app/routes/stock_log_routes.py`**

```python
from flask import Blueprint
from flask_jwt_extended import jwt_required

from app.controllers import stock_log_controller as ctrl

stock_log_bp = Blueprint("stock_logs", __name__, url_prefix="/api/stock-logs")

@stock_log_bp.route("/", methods=["GET"])
@jwt_required()
def get_all_logs():
    return ctrl.get_all_logs()
```

**`app/routes/__init__.py`** — registers every Blueprint on the app.

```python
from app.routes.auth_routes import auth_bp
from app.routes.product_routes import product_bp
from app.routes.order_routes import order_bp
from app.routes.stock_log_routes import stock_log_bp
from app.routes.dashboard_routes import dashboard_bp


def register_blueprints(app):
    app.register_blueprint(auth_bp)
    app.register_blueprint(product_bp)
    app.register_blueprint(order_bp)
    app.register_blueprint(stock_log_bp)
    app.register_blueprint(dashboard_bp)
```

### 1.9 App factory and entry point

**`app/__init__.py`** — wires config, extensions, the JWT user-loader, blueprints, and friendly DB error handlers.

```python
from flask import Flask, jsonify
from app.config import Config
from app.routes import register_blueprints
from app.extensions import db, jwt
from sqlalchemy.exc import OperationalError, ProgrammingError


def create_app():
    app = Flask(__name__)
    app.config.from_object(Config)
    db.init_app(app)
    jwt.init_app(app)

    from app.models import User  # noqa: F401

    @jwt.user_lookup_loader
    def user_lookup_callback(_jwt_header, jwt_data):
        identity = jwt_data["sub"]
        return db.session.get(User, int(identity))

    register_blueprints(app)

    @app.errorhandler(OperationalError)
    def handle_operational_error(err):
        db.session.rollback()
        orig = getattr(err, "orig", None)
        code = orig.args[0] if orig and orig.args else None
        if code == 1049:
            return jsonify({"error": "Invalid database name configured."}), 500
        if code in (2003, 2002):
            return jsonify({"error": "MySQL server is not running or not reachable."}), 503
        return jsonify({"error": "Database connection failed."}), 500

    @app.errorhandler(ProgrammingError)
    def handle_programming_error(err):
        db.session.rollback()
        return jsonify({"error": "Invalid database name configured."}), 500

    @app.errorhandler(500)
    def handle_internal_error(err):
        return jsonify({"error": "An internal server error occurred."}), 500

    return app
```

**`run.py`** — creates the app, auto-creates tables on startup, and runs the dev server.

```python
from flask_cors import CORS

from app import create_app

app = create_app()

with app.app_context():
    from app.extensions import db
    db.create_all()

if __name__ == "__main__":
    app.run(debug=True, port=5000)
```

> Note: `CORS` is imported but not yet attached to `app` in this version. If the Next.js frontend runs on a different origin than the API, add `CORS(app)` right after `app = create_app()` so browser requests aren't blocked.

**`procfile`** (for Heroku-style deployment)

```
web: python run.py
```

### 1.10 Run the API

```bash
cp .env.example .env        # then edit with real DB credentials
python run.py
```

The API now listens on `http://localhost:5000` and creates all tables automatically on first run.

### 1.11 API reference

| Group       | Method | Endpoint                | Auth     | Description                  |
|-------------|--------|--------------------------|----------|------------------------------|
| Auth        | POST   | `/api/auth/login`         | None     | Login, returns JWT token     |
| Auth        | POST   | `/api/auth/register`      | None     | Register (admin or staff)    |
| Products    | GET    | `/api/products/`          | JWT      | List all products            |
| Products    | GET    | `/api/products/:id`       | JWT      | Get single product           |
| Products    | POST   | `/api/products/`          | Admin    | Create product                |
| Products    | PUT    | `/api/products/:id`       | Admin    | Update product                |
| Products    | DELETE | `/api/products/:id`       | Admin    | Delete product                |
| Orders      | POST   | `/api/orders/`            | JWT      | Create order (deducts stock) |
| Orders      | GET    | `/api/orders/`            | JWT      | List all orders               |
| Orders      | GET    | `/api/orders/:id`         | JWT      | Get order with line items    |
| Dashboard   | GET    | `/api/dashboard/`         | JWT      | KPIs + category breakdown    |
| Stock Logs  | GET    | `/api/stock-logs/`        | JWT      | Stock movement history        |

`change_type` on a stock log is one of `sale`, `restock`, `adjustment`.

---

## Part 2 — Frontend: `shopmanager-nextjs`

### 2.1 Scaffold the project

```bash
npx create-next-app@14 shopmanager-nextjs --typescript --tailwind --app --no-src-dir
cd shopmanager-nextjs

npm install axios clsx tailwind-merge lucide-react class-variance-authority \
  @radix-ui/react-alert-dialog @radix-ui/react-dialog @radix-ui/react-label \
  @radix-ui/react-select @radix-ui/react-slot

npx shadcn@latest init
# choose: dark theme, slate base color, src/ → no, aliases → yes
npx shadcn@latest add button input label card badge skeleton alert dialog \
  table select sheet alert-dialog
```

Resulting `package.json` dependencies:

```json
{
  "name": "shopmanager-nextjs",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "^14.2.0",
    "react": "^18.3.0",
    "react-dom": "^18.3.0",
    "axios": "^1.7.0",
    "clsx": "^2.1.1",
    "tailwind-merge": "^2.3.0",
    "lucide-react": "^0.383.0",
    "@radix-ui/react-alert-dialog": "^1.1.0",
    "@radix-ui/react-dialog": "^1.1.0",
    "@radix-ui/react-label": "^2.1.0",
    "@radix-ui/react-select": "^2.1.0",
    "@radix-ui/react-sheet": "^1.1.0",
    "@radix-ui/react-slot": "^1.1.0",
    "class-variance-authority": "^0.7.0"
  },
  "devDependencies": {
    "@types/node": "^20",
    "@types/react": "^18",
    "@types/react-dom": "^18",
    "tailwindcss": "^3.4.0",
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "typescript": "^5"
  }
}
```

Final tree:

```
shopmanager-nextjs/
├── .env.local.example
├── package.json
├── lib/
│   ├── api.ts
│   └── utils.ts
├── components/
│   ├── Sidebar.tsx
│   └── ui/                  # generated by shadcn (button, input, table, ...)
└── app/
    ├── layout.tsx
    ├── page.tsx
    ├── login/page.tsx
    ├── register/page.tsx
    ├── dashboard/page.tsx
    ├── products/page.tsx
    ├── orders/page.tsx
    └── stock-logs/page.tsx
```

### 2.2 Environment variable

**`.env.local.example`**

```env
# Base URL of your Flask API
NEXT_PUBLIC_API_URL=http://localhost:5000
```

Copy to `.env.local` before running.

### 2.3 Shared utilities

**`lib/utils.ts`** — the standard shadcn class-merge helper.

```ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}
```

**`lib/api.ts`** — single Axios instance: attaches the JWT to every request, auto-logs-out on `401`, and exposes typed helper functions per resource.

```ts
import axios from "axios";

const BASE_URL = process.env.NEXT_PUBLIC_API_URL || "http://localhost:5000";

const api = axios.create({
  baseURL: BASE_URL,
  headers: { "Content-Type": "application/json" },
});

// Attach JWT token to every request
api.interceptors.request.use((config) => {
  if (typeof window !== "undefined") {
    const token = localStorage.getItem("access_token");
    if (token) config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Auto-logout on 401
api.interceptors.response.use(
  (res) => res,
  (err) => {
    if (err.response?.status === 401 && typeof window !== "undefined") {
      localStorage.removeItem("access_token");
      localStorage.removeItem("user");
      window.location.href = "/login";
    }
    return Promise.reject(err);
  }
);

// ─── Auth ───────────────────────────────────────────────────────────────────
export const authApi = {
  login: (username: string, password: string) =>
    api.post("/api/auth/login", { username, password }),
  register: (username: string, password: string, role: "admin" | "staff") =>
    api.post("/api/auth/register", { username, password, role }),
};

// ─── Products ────────────────────────────────────────────────────────────────
export const productsApi = {
  getAll: () => api.get("/api/products/"),
  getOne: (id: number) => api.get(`/api/products/${id}`),
  create: (data: {
    name: string;
    sku: string;
    price: number;
    quantity: number;
    category: string;
    low_stock_threshold?: number;
  }) => api.post("/api/products/", data),
  update: (
    id: number,
    data: Partial<{
      name: string;
      sku: string;
      price: number;
      quantity: number;
      category: string;
      low_stock_threshold: number;
    }>
  ) => api.put(`/api/products/${id}`, data),
  delete: (id: number) => api.delete(`/api/products/${id}`),
};

// ─── Orders ─────────────────────────────────────────────────────────────────
export const ordersApi = {
  getAll: () => api.get("/api/orders/"),
  getOne: (id: number) => api.get(`/api/orders/${id}`),
  create: (items: { product_id: number; quantity_sold: number }[]) =>
    api.post("/api/orders/", { items }),
};

// ─── Dashboard ───────────────────────────────────────────────────────────────
export const dashboardApi = {
  get: () => api.get("/api/dashboard/"),
};

// ─── Stock Logs ──────────────────────────────────────────────────────────────
export const stockLogsApi = {
  getAll: (params?: { product_id?: number; change_type?: string }) =>
    api.get("/api/stock-logs/", { params }),
};

export default api;
```

### 2.4 Layout and navigation

**`components/Sidebar.tsx`** — sticky nav, auto-hidden on `/login` and `/register`, highlights the active route.

```tsx
"use client";

import Link from "next/link";
import { usePathname, useRouter } from "next/navigation";
import { LayoutDashboard, Package, ShoppingCart, ClipboardList, LogOut, ShoppingBag } from "lucide-react";
import { cn } from "@/lib/utils";

const NAV = [
  { href: "/dashboard", label: "Dashboard", icon: LayoutDashboard },
  { href: "/products", label: "Products", icon: Package },
  { href: "/orders", label: "Orders", icon: ShoppingCart },
  { href: "/stock-logs", label: "Stock Logs", icon: ClipboardList },
];

export default function Sidebar() {
  const pathname = usePathname();
  const router = useRouter();

  // Hide sidebar on auth pages
  if (pathname === "/login" || pathname === "/register") return null;

  const handleLogout = () => {
    localStorage.removeItem("access_token");
    localStorage.removeItem("user");
    router.push("/login");
  };

  return (
    <aside className="w-56 shrink-0 bg-slate-900 border-r border-slate-800 flex flex-col min-h-screen sticky top-0">
      {/* Brand */}
      <div className="flex items-center gap-2.5 px-4 py-5 border-b border-slate-800">
        <div className="bg-violet-600 p-1.5 rounded-md">
          <ShoppingBag className="h-4 w-4 text-white" />
        </div>
        <span className="text-white font-semibold text-sm tracking-tight">ShopManager</span>
      </div>

      {/* Nav */}
      <nav className="flex-1 py-4 px-2 space-y-0.5">
        {NAV.map(({ href, label, icon: Icon }) => {
          const active = pathname.startsWith(href);
          return (
            <Link
              key={href}
              href={href}
              className={cn(
                "flex items-center gap-2.5 px-3 py-2 rounded-lg text-sm transition-colors",
                active
                  ? "bg-violet-600/20 text-violet-300 font-medium"
                  : "text-slate-400 hover:text-white hover:bg-slate-800"
              )}
            >
              <Icon className={cn("h-4 w-4 shrink-0", active ? "text-violet-400" : "")} />
              {label}
            </Link>
          );
        })}
      </nav>

      {/* Logout */}
      <div className="p-2 border-t border-slate-800">
        <button
          onClick={handleLogout}
          className="flex items-center gap-2.5 w-full px-3 py-2 rounded-lg text-sm text-slate-400 hover:text-red-400 hover:bg-red-950/30 transition-colors"
        >
          <LogOut className="h-4 w-4" />
          Sign out
        </button>
      </div>
    </aside>
  );
}
```

**`app/layout.tsx`** — root layout, forces dark mode, wraps every page with the sidebar.

```tsx
import type { Metadata } from "next";
import { Inter } from "next/font/google";
import "./globals.css";
import Sidebar from "@/components/Sidebar";

const inter = Inter({ subsets: ["latin"] });

export const metadata: Metadata = {
  title: "ShopManager",
  description: "Inventory & sales management dashboard",
};

export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="en" className="dark">
      <body className={`${inter.className} bg-slate-950 text-white antialiased`}>
        <div className="flex min-h-screen">
          <Sidebar />
          <main className="flex-1 min-w-0 overflow-auto">{children}</main>
        </div>
      </body>
    </html>
  );
}
```

**`app/page.tsx`** — root just redirects into the app.

```tsx
import { redirect } from "next/navigation";

export default function HomePage() {
  redirect("/dashboard");
}
```

### 2.5 Auth pages

**`app/login/page.tsx`**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import axios from "axios";
import { authApi } from "@/lib/api";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Alert, AlertDescription } from "@/components/ui/alert";
import { ShoppingBag, Loader2, AlertCircle } from "lucide-react";
import Link from "next/link";

export default function LoginPage() {
  const router = useRouter();
  const [form, setForm] = useState({ username: "", password: "" });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setForm((prev) => ({ ...prev, [e.target.name]: e.target.value }));
    setError(null);
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);
    try {
      const res = await authApi.login(form.username, form.password);
      const { access_token, user } = res.data;
      localStorage.setItem("access_token", access_token);
      localStorage.setItem("user", JSON.stringify(user));
      router.push("/dashboard");
    } catch (err) {
      if (axios.isAxiosError(err)) {
        setError(err.response?.data?.error || "Login failed. Check your credentials.");
      } else {
        setError("An unexpected error occurred.");
      }
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-slate-950 flex items-center justify-center p-4">
      <div className="w-full max-w-sm">
        {/* Brand mark */}
        <div className="flex items-center justify-center gap-2 mb-8">
          <div className="bg-violet-600 p-2 rounded-lg">
            <ShoppingBag className="h-5 w-5 text-white" />
          </div>
          <span className="text-white font-semibold text-lg tracking-tight">ShopManager</span>
        </div>

        <Card className="bg-slate-900 border-slate-800 shadow-2xl">
          <CardHeader className="pb-4">
            <CardTitle className="text-white text-xl font-semibold">Sign in</CardTitle>
            <CardDescription className="text-slate-400">
              Enter your credentials to access the dashboard
            </CardDescription>
          </CardHeader>
          <CardContent>
            <form onSubmit={handleSubmit} className="space-y-4">
              {error && (
                <Alert className="bg-red-950 border-red-800 text-red-300">
                  <AlertCircle className="h-4 w-4 text-red-400" />
                  <AlertDescription>{error}</AlertDescription>
                </Alert>
              )}

              <div className="space-y-1.5">
                <Label htmlFor="username" className="text-slate-300 text-sm">
                  Username
                </Label>
                <Input
                  id="username"
                  name="username"
                  type="text"
                  autoComplete="username"
                  required
                  value={form.username}
                  onChange={handleChange}
                  placeholder="your_username"
                  className="bg-slate-800 border-slate-700 text-white placeholder:text-slate-500 focus-visible:ring-violet-500"
                />
              </div>

              <div className="space-y-1.5">
                <Label htmlFor="password" className="text-slate-300 text-sm">
                  Password
                </Label>
                <Input
                  id="password"
                  name="password"
                  type="password"
                  autoComplete="current-password"
                  required
                  value={form.password}
                  onChange={handleChange}
                  placeholder="••••••••"
                  className="bg-slate-800 border-slate-700 text-white placeholder:text-slate-500 focus-visible:ring-violet-500"
                />
              </div>

              <Button
                type="submit"
                disabled={loading}
                className="w-full bg-violet-600 hover:bg-violet-700 text-white font-medium mt-2"
              >
                {loading ? (
                  <>
                    <Loader2 className="mr-2 h-4 w-4 animate-spin" />
                    Signing in…
                  </>
                ) : (
                  "Sign in"
                )}
              </Button>
            </form>

            <p className="mt-5 text-center text-sm text-slate-500">
              No account?{" "}
              <Link href="/register" className="text-violet-400 hover:text-violet-300 font-medium">
                Register
              </Link>
            </p>
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

**`app/register/page.tsx`**

```tsx
"use client";

import { useState } from "react";
import { useRouter } from "next/navigation";
import axios from "axios";
import { authApi } from "@/lib/api";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from "@/components/ui/card";
import { Alert, AlertDescription } from "@/components/ui/alert";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import { ShoppingBag, Loader2, AlertCircle, CheckCircle2 } from "lucide-react";
import Link from "next/link";

export default function RegisterPage() {
  const router = useRouter();
  const [form, setForm] = useState({
    username: "",
    password: "",
    role: "staff" as "admin" | "staff",
  });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const [success, setSuccess] = useState(false);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setForm((prev) => ({ ...prev, [e.target.name]: e.target.value }));
    setError(null);
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);
    try {
      await authApi.register(form.username, form.password, form.role);
      setSuccess(true);
      setTimeout(() => router.push("/login"), 1500);
    } catch (err) {
      if (axios.isAxiosError(err)) {
        const data = err.response?.data;
        setError(data?.error || data?.errors?.join(", ") || "Registration failed.");
      } else {
        setError("An unexpected error occurred.");
      }
    } finally {
      setLoading(false);
    }
  };

  return (
    <div className="min-h-screen bg-slate-950 flex items-center justify-center p-4">
      <div className="w-full max-w-sm">
        <div className="flex items-center justify-center gap-2 mb-8">
          <div className="bg-violet-600 p-2 rounded-lg">
            <ShoppingBag className="h-5 w-5 text-white" />
          </div>
          <span className="text-white font-semibold text-lg tracking-tight">ShopManager</span>
        </div>

        <Card className="bg-slate-900 border-slate-800 shadow-2xl">
          <CardHeader className="pb-4">
            <CardTitle className="text-white text-xl font-semibold">Create account</CardTitle>
            <CardDescription className="text-slate-400">
              Set up a new ShopManager account
            </CardDescription>
          </CardHeader>
          <CardContent>
            <form onSubmit={handleSubmit} className="space-y-4">
              {error && (
                <Alert className="bg-red-950 border-red-800 text-red-300">
                  <AlertCircle className="h-4 w-4 text-red-400" />
                  <AlertDescription>{error}</AlertDescription>
                </Alert>
              )}
              {success && (
                <Alert className="bg-green-950 border-green-800 text-green-300">
                  <CheckCircle2 className="h-4 w-4 text-green-400" />
                  <AlertDescription>Account created! Redirecting to login…</AlertDescription>
                </Alert>
              )}

              <div className="space-y-1.5">
                <Label htmlFor="username" className="text-slate-300 text-sm">
                  Username
                </Label>
                <Input
                  id="username"
                  name="username"
                  type="text"
                  required
                  value={form.username}
                  onChange={handleChange}
                  placeholder="your_username"
                  className="bg-slate-800 border-slate-700 text-white placeholder:text-slate-500 focus-visible:ring-violet-500"
                />
              </div>

              <div className="space-y-1.5">
                <Label htmlFor="password" className="text-slate-300 text-sm">
                  Password
                  <span className="text-slate-500 font-normal ml-1">(more than 6 characters)</span>
                </Label>
                <Input
                  id="password"
                  name="password"
                  type="password"
                  required
                  value={form.password}
                  onChange={handleChange}
                  placeholder="••••••••"
                  className="bg-slate-800 border-slate-700 text-white placeholder:text-slate-500 focus-visible:ring-violet-500"
                />
              </div>

              <div className="space-y-1.5">
                <Label className="text-slate-300 text-sm">Role</Label>
                <Select
                  value={form.role}
                  onValueChange={(v) => setForm((p) => ({ ...p, role: v as "admin" | "staff" }))}
                >
                  <SelectTrigger className="bg-slate-800 border-slate-700 text-white focus:ring-violet-500">
                    <SelectValue />
                  </SelectTrigger>
                  <SelectContent className="bg-slate-800 border-slate-700 text-white">
                    <SelectItem value="staff" className="focus:bg-slate-700">
                      Staff
                    </SelectItem>
                    <SelectItem value="admin" className="focus:bg-slate-700">
                      Admin
                    </SelectItem>
                  </SelectContent>
                </Select>
              </div>

              <Button
                type="submit"
                disabled={loading || success}
                className="w-full bg-violet-600 hover:bg-violet-700 text-white font-medium mt-2"
              >
                {loading ? (
                  <>
                    <Loader2 className="mr-2 h-4 w-4 animate-spin" />
                    Creating account…
                  </>
                ) : (
                  "Create account"
                )}
              </Button>
            </form>

            <p className="mt-5 text-center text-sm text-slate-500">
              Already have an account?{" "}
              <Link href="/login" className="text-violet-400 hover:text-violet-300 font-medium">
                Sign in
              </Link>
            </p>
          </CardContent>
        </Card>
      </div>
    </div>
  );
}
```

### 2.6 Dashboard page

**`app/dashboard/page.tsx`** — KPI cards plus a category-breakdown bar chart, both fed by `GET /api/dashboard/`.

```tsx
"use client";

import { useEffect, useState } from "react";
import axios from "axios";
import { dashboardApi } from "@/lib/api";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Badge } from "@/components/ui/badge";
import { Skeleton } from "@/components/ui/skeleton";
import { Alert, AlertDescription } from "@/components/ui/alert";
import {
  DollarSign,
  ShoppingCart,
  Package,
  AlertTriangle,
  TrendingUp,
  AlertCircle,
} from "lucide-react";

interface DashboardData {
  total_revenue: number;
  total_orders: number;
  total_units_sold: number;
  low_stock_items: number;
  category_breakdown: { category: string; product_count: number }[];
}

function StatCard({
  title,
  value,
  icon: Icon,
  accent,
  sub,
}: {
  title: string;
  value: string | number;
  icon: React.ElementType;
  accent: string;
  sub?: string;
}) {
  return (
    <Card className="bg-slate-900 border-slate-800">
      <CardContent className="p-5">
        <div className="flex items-start justify-between">
          <div>
            <p className="text-slate-400 text-sm mb-1">{title}</p>
            <p className="text-white text-2xl font-bold tracking-tight">{value}</p>
            {sub && <p className="text-slate-500 text-xs mt-1">{sub}</p>}
          </div>
          <div className={`p-2.5 rounded-lg ${accent}`}>
            <Icon className="h-5 w-5 text-white" />
          </div>
        </div>
      </CardContent>
    </Card>
  );
}

export default function DashboardPage() {
  const [data, setData] = useState<DashboardData | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    dashboardApi
      .get()
      .then((res) => setData(res.data.dashboard))
      .catch((err) => {
        if (axios.isAxiosError(err)) {
          setError(err.response?.data?.error || "Failed to load dashboard.");
        } else {
          setError("Failed to load dashboard.");
        }
      })
      .finally(() => setLoading(false));
  }, []);

  if (loading) {
    return (
      <div className="p-6 space-y-6">
        <Skeleton className="h-8 w-48 bg-slate-800" />
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          {[...Array(4)].map((_, i) => (
            <Skeleton key={i} className="h-28 bg-slate-800 rounded-xl" />
          ))}
        </div>
        <Skeleton className="h-64 bg-slate-800 rounded-xl" />
      </div>
    );
  }

  if (error) {
    return (
      <div className="p-6">
        <Alert className="bg-red-950 border-red-800 text-red-300 max-w-lg">
          <AlertCircle className="h-4 w-4 text-red-400" />
          <AlertDescription>{error}</AlertDescription>
        </Alert>
      </div>
    );
  }

  const maxCount = Math.max(...(data?.category_breakdown.map((c) => c.product_count) ?? [1]));

  return (
    <div className="p-6 space-y-6 max-w-6xl">
      <div>
        <h1 className="text-white text-2xl font-bold tracking-tight">Dashboard</h1>
        <p className="text-slate-400 text-sm mt-0.5">Store overview at a glance</p>
      </div>

      {/* KPI cards */}
      <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
        <StatCard
          title="Total Revenue"
          value={`$${data?.total_revenue.toLocaleString("en-US", { minimumFractionDigits: 2 })}`}
          icon={DollarSign}
          accent="bg-violet-600"
          sub="All-time sales"
        />
        <StatCard
          title="Total Orders"
          value={data?.total_orders ?? 0}
          icon={ShoppingCart}
          accent="bg-sky-600"
          sub="Completed orders"
        />
        <StatCard
          title="Units Sold"
          value={data?.total_units_sold ?? 0}
          icon={TrendingUp}
          accent="bg-emerald-600"
          sub="Across all products"
        />
        <StatCard
          title="Low Stock Alerts"
          value={data?.low_stock_items ?? 0}
          icon={AlertTriangle}
          accent={data?.low_stock_items ? "bg-amber-600" : "bg-slate-600"}
          sub={data?.low_stock_items ? "Needs restocking" : "All stocked up"}
        />
      </div>

      {/* Category breakdown */}
      <Card className="bg-slate-900 border-slate-800">
        <CardHeader className="pb-2">
          <CardTitle className="text-white text-base font-semibold flex items-center gap-2">
            <Package className="h-4 w-4 text-violet-400" />
            Products by Category
          </CardTitle>
        </CardHeader>
        <CardContent className="pt-2">
          {data?.category_breakdown.length === 0 ? (
            <p className="text-slate-500 text-sm py-6 text-center">No categories yet.</p>
          ) : (
            <div className="space-y-3">
              {data?.category_breakdown.map((cat) => (
                <div key={cat.category} className="flex items-center gap-3">
                  <span className="text-slate-300 text-sm w-32 truncate shrink-0">
                    {cat.category}
                  </span>
                  <div className="flex-1 h-2 bg-slate-800 rounded-full overflow-hidden">
                    <div
                      className="h-full bg-violet-500 rounded-full transition-all duration-500"
                      style={{ width: `${(cat.product_count / maxCount) * 100}%` }}
                    />
                  </div>
                  <Badge
                    variant="secondary"
                    className="bg-slate-800 text-slate-300 border-slate-700 shrink-0 tabular-nums"
                  >
                    {cat.product_count}
                  </Badge>
                </div>
              ))}
            </div>
          )}
        </CardContent>
      </Card>
    </div>
  );
}
```

### 2.7 Products page (full CRUD)

**`app/products/page.tsx`** — table with add/edit dialog and delete confirmation; low-stock items get an amber badge.

```tsx
"use client";

import { useEffect, useState, useCallback } from "react";
import axios from "axios";
import { productsApi } from "@/lib/api";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Badge } from "@/components/ui/badge";
import { Skeleton } from "@/components/ui/skeleton";
import { Alert, AlertDescription } from "@/components/ui/alert";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "@/components/ui/alert-dialog";
import {
  Plus,
  Pencil,
  Trash2,
  Loader2,
  AlertCircle,
  Package,
  AlertTriangle,
} from "lucide-react";

interface Product {
  id: number;
  name: string;
  sku: string;
  price: number;
  quantity: number;
  category: string;
  low_stock_threshold: number;
  low_stock_flag: boolean;
  created_at: string;
}

const emptyForm = {
  name: "",
  sku: "",
  price: "",
  quantity: "",
  category: "",
  low_stock_threshold: "10",
};

type ProductForm = typeof emptyForm;

function ProductFormDialog({
  open,
  onClose,
  onSave,
  initial,
  mode,
}: {
  open: boolean;
  onClose: () => void;
  onSave: (data: ProductForm) => Promise<void>;
  initial?: ProductForm;
  mode: "create" | "edit";
}) {
  const [form, setForm] = useState<ProductForm>(initial ?? emptyForm);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    if (open) {
      setForm(initial ?? emptyForm);
      setError(null);
    }
  }, [open, initial]);

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    setForm((p) => ({ ...p, [e.target.name]: e.target.value }));
    setError(null);
  };

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    setLoading(true);
    setError(null);
    try {
      await onSave(form);
      onClose();
    } catch (err) {
      if (axios.isAxiosError(err)) {
        const d = err.response?.data;
        setError(d?.error || d?.errors?.join(", ") || "Save failed.");
      } else {
        setError("An unexpected error occurred.");
      }
    } finally {
      setLoading(false);
    }
  };

  const fields: { name: keyof ProductForm; label: string; type: string; placeholder: string }[] = [
    { name: "name", label: "Product Name", type: "text", placeholder: "Running Shoes" },
    { name: "sku", label: "SKU", type: "text", placeholder: "SKU-001" },
    { name: "price", label: "Price ($)", type: "number", placeholder: "29.99" },
    { name: "quantity", label: "Quantity", type: "number", placeholder: "100" },
    { name: "category", label: "Category", type: "text", placeholder: "Footwear" },
    { name: "low_stock_threshold", label: "Low Stock Threshold", type: "number", placeholder: "10" },
  ];

  return (
    <Dialog open={open} onOpenChange={(o) => !o && onClose()}>
      <DialogContent className="bg-slate-900 border-slate-800 text-white max-w-md">
        <DialogHeader>
          <DialogTitle>{mode === "create" ? "Add product" : "Edit product"}</DialogTitle>
          <DialogDescription className="text-slate-400">
            {mode === "create"
              ? "Fill in the details to add a new product."
              : "Update the product details below."}
          </DialogDescription>
        </DialogHeader>
        <form onSubmit={handleSubmit} className="space-y-3 py-2">
          {error && (
            <Alert className="bg-red-950 border-red-800 text-red-300">
              <AlertCircle className="h-4 w-4 text-red-400" />
              <AlertDescription>{error}</AlertDescription>
            </Alert>
          )}
          {fields.map((f) => (
            <div key={f.name} className="space-y-1">
              <Label className="text-slate-300 text-sm">{f.label}</Label>
              <Input
                name={f.name}
                type={f.type}
                value={form[f.name]}
                onChange={handleChange}
                placeholder={f.placeholder}
                required={f.name !== "low_stock_threshold"}
                min={f.type === "number" ? "0" : undefined}
                step={f.name === "price" ? "0.01" : "1"}
                className="bg-slate-800 border-slate-700 text-white placeholder:text-slate-500 focus-visible:ring-violet-500"
              />
            </div>
          ))}
          <DialogFooter className="pt-2">
            <Button
              type="button"
              variant="outline"
              onClick={onClose}
              className="border-slate-700 text-slate-300 hover:bg-slate-800"
            >
              Cancel
            </Button>
            <Button
              type="submit"
              disabled={loading}
              className="bg-violet-600 hover:bg-violet-700 text-white"
            >
              {loading ? <Loader2 className="h-4 w-4 animate-spin" /> : mode === "create" ? "Add product" : "Save changes"}
            </Button>
          </DialogFooter>
        </form>
      </DialogContent>
    </Dialog>
  );
}

export default function ProductsPage() {
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [dialogOpen, setDialogOpen] = useState(false);
  const [editProduct, setEditProduct] = useState<Product | null>(null);
  const [deleteId, setDeleteId] = useState<number | null>(null);
  const [deleting, setDeleting] = useState(false);

  const fetchProducts = useCallback(async () => {
    setLoading(true);
    try {
      const res = await productsApi.getAll();
      setProducts(res.data.products);
    } catch {
      setError("Failed to load products.");
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchProducts();
  }, [fetchProducts]);

  const handleCreate = async (form: ProductForm) => {
    await productsApi.create({
      name: form.name,
      sku: form.sku,
      price: parseFloat(form.price),
      quantity: parseInt(form.quantity),
      category: form.category,
      low_stock_threshold: parseInt(form.low_stock_threshold),
    });
    fetchProducts();
  };

  const handleUpdate = async (form: ProductForm) => {
    if (!editProduct) return;
    await productsApi.update(editProduct.id, {
      name: form.name,
      sku: form.sku,
      price: parseFloat(form.price),
      quantity: parseInt(form.quantity),
      category: form.category,
      low_stock_threshold: parseInt(form.low_stock_threshold),
    });
    fetchProducts();
  };

  const handleDelete = async () => {
    if (deleteId === null) return;
    setDeleting(true);
    try {
      await productsApi.delete(deleteId);
      fetchProducts();
    } catch {
      setError("Failed to delete product.");
    } finally {
      setDeleting(false);
      setDeleteId(null);
    }
  };

  const openEdit = (p: Product) => {
    setEditProduct(p);
    setDialogOpen(true);
  };

  return (
    <div className="p-6 space-y-5 max-w-6xl">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-white text-2xl font-bold tracking-tight">Products</h1>
          <p className="text-slate-400 text-sm mt-0.5">Manage your inventory</p>
        </div>
        <Button
          onClick={() => { setEditProduct(null); setDialogOpen(true); }}
          className="bg-violet-600 hover:bg-violet-700 text-white gap-1.5"
        >
          <Plus className="h-4 w-4" />
          Add product
        </Button>
      </div>

      {error && (
        <Alert className="bg-red-950 border-red-800 text-red-300">
          <AlertCircle className="h-4 w-4 text-red-400" />
          <AlertDescription>{error}</AlertDescription>
        </Alert>
      )}

      <div className="rounded-xl border border-slate-800 bg-slate-900 overflow-hidden">
        <Table>
          <TableHeader>
            <TableRow className="border-slate-800 hover:bg-transparent">
              {["Name", "SKU", "Category", "Price", "Stock", "Status", ""].map((h) => (
                <TableHead key={h} className="text-slate-400 font-medium text-xs uppercase tracking-wide">
                  {h}
                </TableHead>
              ))}
            </TableRow>
          </TableHeader>
          <TableBody>
            {loading
              ? [...Array(5)].map((_, i) => (
                  <TableRow key={i} className="border-slate-800">
                    {[...Array(7)].map((__, j) => (
                      <TableCell key={j}>
                        <Skeleton className="h-4 bg-slate-800" />
                      </TableCell>
                    ))}
                  </TableRow>
                ))
              : products.length === 0
              ? (
                  <TableRow className="border-slate-800">
                    <TableCell colSpan={7} className="py-16 text-center">
                      <Package className="h-8 w-8 text-slate-600 mx-auto mb-2" />
                      <p className="text-slate-500 text-sm">No products yet. Add your first product.</p>
                    </TableCell>
                  </TableRow>
                )
              : products.map((p) => (
                  <TableRow key={p.id} className="border-slate-800 hover:bg-slate-800/50">
                    <TableCell className="text-white font-medium">{p.name}</TableCell>
                    <TableCell className="text-slate-400 font-mono text-sm">{p.sku}</TableCell>
                    <TableCell>
                      <Badge variant="secondary" className="bg-slate-800 text-slate-300 border-slate-700">
                        {p.category}
                      </Badge>
                    </TableCell>
                    <TableCell className="text-slate-200 tabular-nums">
                      ${p.price.toFixed(2)}
                    </TableCell>
                    <TableCell className="text-slate-200 tabular-nums">{p.quantity}</TableCell>
                    <TableCell>
                      {p.low_stock_flag ? (
                        <Badge className="bg-amber-950 text-amber-400 border-amber-800 gap-1">
                          <AlertTriangle className="h-3 w-3" />
                          Low stock
                        </Badge>
                      ) : (
                        <Badge className="bg-emerald-950 text-emerald-400 border-emerald-800">
                          In stock
                        </Badge>
                      )}
                    </TableCell>
                    <TableCell className="text-right">
                      <div className="flex gap-1 justify-end">
                        <Button
                          size="icon"
                          variant="ghost"
                          onClick={() => openEdit(p)}
                          className="h-8 w-8 text-slate-400 hover:text-white hover:bg-slate-700"
                        >
                          <Pencil className="h-3.5 w-3.5" />
                        </Button>
                        <Button
                          size="icon"
                          variant="ghost"
                          onClick={() => setDeleteId(p.id)}
                          className="h-8 w-8 text-slate-400 hover:text-red-400 hover:bg-red-950"
                        >
                          <Trash2 className="h-3.5 w-3.5" />
                        </Button>
                      </div>
                    </TableCell>
                  </TableRow>
                ))}
          </TableBody>
        </Table>
      </div>

      {/* Create / Edit dialog */}
      <ProductFormDialog
        open={dialogOpen}
        onClose={() => setDialogOpen(false)}
        onSave={editProduct ? handleUpdate : handleCreate}
        mode={editProduct ? "edit" : "create"}
        initial={
          editProduct
            ? {
                name: editProduct.name,
                sku: editProduct.sku,
                price: String(editProduct.price),
                quantity: String(editProduct.quantity),
                category: editProduct.category,
                low_stock_threshold: String(editProduct.low_stock_threshold),
              }
            : undefined
        }
      />

      {/* Delete confirm */}
      <AlertDialog open={deleteId !== null} onOpenChange={(o) => !o && setDeleteId(null)}>
        <AlertDialogContent className="bg-slate-900 border-slate-800 text-white">
          <AlertDialogHeader>
            <AlertDialogTitle>Delete product?</AlertDialogTitle>
            <AlertDialogDescription className="text-slate-400">
              This action cannot be undone. The product and its stock history will be removed.
            </AlertDialogDescription>
          </AlertDialogHeader>
          <AlertDialogFooter>
            <AlertDialogCancel className="border-slate-700 text-slate-300 hover:bg-slate-800">
              Cancel
            </AlertDialogCancel>
            <AlertDialogAction
              onClick={handleDelete}
              disabled={deleting}
              className="bg-red-700 hover:bg-red-800 text-white"
            >
              {deleting ? <Loader2 className="h-4 w-4 animate-spin" /> : "Delete"}
            </AlertDialogAction>
          </AlertDialogFooter>
        </AlertDialogContent>
      </AlertDialog>
    </div>
  );
}
```

### 2.8 Orders page

**`app/orders/page.tsx`** — order list, a "new order" dialog with dynamic line items and a live estimated total, and a slide-over detail view.

```tsx
"use client";

import { useEffect, useState, useCallback } from "react";
import axios from "axios";
import { ordersApi, productsApi } from "@/lib/api";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Badge } from "@/components/ui/badge";
import { Skeleton } from "@/components/ui/skeleton";
import { Alert, AlertDescription } from "@/components/ui/alert";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import {
  Sheet,
  SheetContent,
  SheetDescription,
  SheetHeader,
  SheetTitle,
} from "@/components/ui/sheet";
import { Plus, Loader2, AlertCircle, ShoppingCart, Minus, Trash2 } from "lucide-react";

interface OrderItem {
  id: number;
  product_id: number;
  product_name: string;
  quantity_sold: number;
  unit_price: number;
  subtotal: number;
}

interface Order {
  id: number;
  order_number: string;
  total_amount: number;
  created_by: number;
  created_by_username: string;
  created_at: string;
  items?: OrderItem[];
}

interface Product {
  id: number;
  name: string;
  price: number;
  quantity: number;
  sku: string;
}

interface OrderLineItem {
  product_id: string;
  quantity_sold: string;
}

export default function OrdersPage() {
  const [orders, setOrders] = useState<Order[]>([]);
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [createOpen, setCreateOpen] = useState(false);
  const [selectedOrder, setSelectedOrder] = useState<Order | null>(null);
  const [detailLoading, setDetailLoading] = useState(false);

  // New order form state
  const [lineItems, setLineItems] = useState<OrderLineItem[]>([{ product_id: "", quantity_sold: "1" }]);
  const [createLoading, setCreateLoading] = useState(false);
  const [createError, setCreateError] = useState<string | null>(null);

  const fetchOrders = useCallback(async () => {
    setLoading(true);
    try {
      const res = await ordersApi.getAll();
      setOrders(res.data.orders);
    } catch {
      setError("Failed to load orders.");
    } finally {
      setLoading(false);
    }
  }, []);

  useEffect(() => {
    fetchOrders();
    productsApi.getAll().then((r) => setProducts(r.data.products)).catch(() => {});
  }, [fetchOrders]);

  const addLine = () =>
    setLineItems((p) => [...p, { product_id: "", quantity_sold: "1" }]);

  const removeLine = (i: number) =>
    setLineItems((p) => p.filter((_, idx) => idx !== i));

  const updateLine = (i: number, field: keyof OrderLineItem, val: string) =>
    setLineItems((p) => p.map((item, idx) => (idx === i ? { ...item, [field]: val } : item)));

  const handleCreateOrder = async (e: React.FormEvent) => {
    e.preventDefault();
    setCreateLoading(true);
    setCreateError(null);
    try {
      const items = lineItems.map((l) => ({
        product_id: parseInt(l.product_id),
        quantity_sold: parseInt(l.quantity_sold),
      }));
      await ordersApi.create(items);
      setCreateOpen(false);
      setLineItems([{ product_id: "", quantity_sold: "1" }]);
      fetchOrders();
    } catch (err) {
      if (axios.isAxiosError(err)) {
        const d = err.response?.data;
        setCreateError(d?.error || d?.errors?.join(", ") || "Failed to create order.");
      } else {
        setCreateError("An unexpected error occurred.");
      }
    } finally {
      setCreateLoading(false);
    }
  };

  const openOrderDetail = async (order: Order) => {
    setSelectedOrder(order);
    if (!order.items) {
      setDetailLoading(true);
      try {
        const res = await ordersApi.getOne(order.id);
        setSelectedOrder(res.data.order);
      } catch {
        // keep existing
      } finally {
        setDetailLoading(false);
      }
    }
  };

  const orderTotal = lineItems.reduce((sum, l) => {
    const p = products.find((pr) => pr.id === parseInt(l.product_id));
    return sum + (p ? p.price * parseInt(l.quantity_sold || "0") : 0);
  }, 0);

  return (
    <div className="p-6 space-y-5 max-w-6xl">
      <div className="flex items-center justify-between">
        <div>
          <h1 className="text-white text-2xl font-bold tracking-tight">Orders</h1>
          <p className="text-slate-400 text-sm mt-0.5">Record and track sales orders</p>
        </div>
        <Button
          onClick={() => setCreateOpen(true)}
          className="bg-violet-600 hover:bg-violet-700 text-white gap-1.5"
        >
          <Plus className="h-4 w-4" />
          New order
        </Button>
      </div>

      {error && (
        <Alert className="bg-red-950 border-red-800 text-red-300">
          <AlertCircle className="h-4 w-4 text-red-400" />
          <AlertDescription>{error}</AlertDescription>
        </Alert>
      )}

      <div className="rounded-xl border border-slate-800 bg-slate-900 overflow-hidden">
        <Table>
          <TableHeader>
            <TableRow className="border-slate-800 hover:bg-transparent">
              {["Order #", "Total", "Created by", "Date", ""].map((h) => (
                <TableHead key={h} className="text-slate-400 font-medium text-xs uppercase tracking-wide">
                  {h}
                </TableHead>
              ))}
            </TableRow>
          </TableHeader>
          <TableBody>
            {loading
              ? [...Array(5)].map((_, i) => (
                  <TableRow key={i} className="border-slate-800">
                    {[...Array(5)].map((__, j) => (
                      <TableCell key={j}>
                        <Skeleton className="h-4 bg-slate-800" />
                      </TableCell>
                    ))}
                  </TableRow>
                ))
              : orders.length === 0
              ? (
                  <TableRow className="border-slate-800">
                    <TableCell colSpan={5} className="py-16 text-center">
                      <ShoppingCart className="h-8 w-8 text-slate-600 mx-auto mb-2" />
                      <p className="text-slate-500 text-sm">No orders yet. Record your first sale.</p>
                    </TableCell>
                  </TableRow>
                )
              : orders.map((o) => (
                  <TableRow key={o.id} className="border-slate-800 hover:bg-slate-800/50">
                    <TableCell>
                      <Badge variant="outline" className="border-violet-700 text-violet-300 font-mono">
                        {o.order_number}
                      </Badge>
                    </TableCell>
                    <TableCell className="text-white font-semibold tabular-nums">
                      ${o.total_amount.toFixed(2)}
                    </TableCell>
                    <TableCell className="text-slate-300">{o.created_by_username}</TableCell>
                    <TableCell className="text-slate-400 text-sm">
                      {new Date(o.created_at).toLocaleString()}
                    </TableCell>
                    <TableCell className="text-right">
                      <Button
                        size="sm"
                        variant="ghost"
                        onClick={() => openOrderDetail(o)}
                        className="text-slate-400 hover:text-white hover:bg-slate-700 text-xs"
                      >
                        View
                      </Button>
                    </TableCell>
                  </TableRow>
                ))}
          </TableBody>
        </Table>
      </div>

      {/* Create Order Dialog */}
      <Dialog open={createOpen} onOpenChange={(o) => !o && setCreateOpen(false)}>
        <DialogContent className="bg-slate-900 border-slate-800 text-white max-w-lg">
          <DialogHeader>
            <DialogTitle>New order</DialogTitle>
            <DialogDescription className="text-slate-400">
              Add line items to record a sale. Stock will be deducted automatically.
            </DialogDescription>
          </DialogHeader>
          <form onSubmit={handleCreateOrder} className="space-y-4 py-2">
            {createError && (
              <Alert className="bg-red-950 border-red-800 text-red-300">
                <AlertCircle className="h-4 w-4 text-red-400" />
                <AlertDescription>{createError}</AlertDescription>
              </Alert>
            )}

            <div className="space-y-2">
              {lineItems.map((line, i) => {
                const selProduct = products.find((p) => p.id === parseInt(line.product_id));
                return (
                  <div key={i} className="flex gap-2 items-end">
                    <div className="flex-1 space-y-1">
                      {i === 0 && <Label className="text-slate-300 text-sm">Product</Label>}
                      <Select
                        value={line.product_id}
                        onValueChange={(v) => updateLine(i, "product_id", v)}
                      >
                        <SelectTrigger className="bg-slate-800 border-slate-700 text-white focus:ring-violet-500">
                          <SelectValue placeholder="Select product" />
                        </SelectTrigger>
                        <SelectContent className="bg-slate-800 border-slate-700 text-white">
                          {products.map((p) => (
                            <SelectItem key={p.id} value={String(p.id)} className="focus:bg-slate-700">
                              {p.name}{" "}
                              <span className="text-slate-400 text-xs">
                                (${p.price.toFixed(2)} · {p.quantity} left)
                              </span>
                            </SelectItem>
                          ))}
                        </SelectContent>
                      </Select>
                    </div>
                    <div className="w-20 space-y-1">
                      {i === 0 && <Label className="text-slate-300 text-sm">Qty</Label>}
                      <Input
                        type="number"
                        min="1"
                        max={selProduct?.quantity}
                        value={line.quantity_sold}
                        onChange={(e) => updateLine(i, "quantity_sold", e.target.value)}
                        className="bg-slate-800 border-slate-700 text-white focus-visible:ring-violet-500"
                      />
                    </div>
                    {i === 0 && <div className="w-7" />}
                    {i > 0 && (
                      <Button
                        type="button"
                        size="icon"
                        variant="ghost"
                        onClick={() => removeLine(i)}
                        className="h-9 w-9 text-slate-400 hover:text-red-400 hover:bg-red-950 shrink-0"
                      >
                        <Trash2 className="h-3.5 w-3.5" />
                      </Button>
                    )}
                  </div>
                );
              })}
            </div>

            <Button
              type="button"
              variant="outline"
              size="sm"
              onClick={addLine}
              className="border-slate-700 text-slate-300 hover:bg-slate-800 gap-1.5"
            >
              <Plus className="h-3.5 w-3.5" />
              Add item
            </Button>

            {orderTotal > 0 && (
              <div className="flex items-center justify-between pt-2 border-t border-slate-800">
                <span className="text-slate-400 text-sm">Estimated total</span>
                <span className="text-white font-bold tabular-nums">${orderTotal.toFixed(2)}</span>
              </div>
            )}

            <DialogFooter>
              <Button
                type="button"
                variant="outline"
                onClick={() => setCreateOpen(false)}
                className="border-slate-700 text-slate-300 hover:bg-slate-800"
              >
                Cancel
              </Button>
              <Button
                type="submit"
                disabled={createLoading}
                className="bg-violet-600 hover:bg-violet-700 text-white"
              >
                {createLoading ? <Loader2 className="h-4 w-4 animate-spin" /> : "Place order"}
              </Button>
            </DialogFooter>
          </form>
        </DialogContent>
      </Dialog>

      {/* Order Detail Sheet */}
      <Sheet open={!!selectedOrder} onOpenChange={(o) => !o && setSelectedOrder(null)}>
        <SheetContent className="bg-slate-900 border-slate-800 text-white w-full sm:max-w-md">
          <SheetHeader>
            <SheetTitle className="text-white">
              {selectedOrder?.order_number}
            </SheetTitle>
            <SheetDescription className="text-slate-400">
              Placed by {selectedOrder?.created_by_username} ·{" "}
              {selectedOrder && new Date(selectedOrder.created_at).toLocaleString()}
            </SheetDescription>
          </SheetHeader>

          <div className="mt-6 space-y-4">
            {detailLoading ? (
              <div className="space-y-3">
                {[...Array(3)].map((_, i) => (
                  <Skeleton key={i} className="h-14 bg-slate-800 rounded-lg" />
                ))}
              </div>
            ) : (
              <>
                <div className="space-y-2">
                  {selectedOrder?.items?.map((item) => (
                    <div key={item.id} className="bg-slate-800 rounded-lg p-3 flex justify-between">
                      <div>
                        <p className="text-white text-sm font-medium">{item.product_name}</p>
                        <p className="text-slate-400 text-xs mt-0.5">
                          {item.quantity_sold} × ${item.unit_price.toFixed(2)}
                        </p>
                      </div>
                      <p className="text-white font-semibold tabular-nums">
                        ${item.subtotal.toFixed(2)}
                      </p>
                    </div>
                  ))}
                </div>
                <div className="flex justify-between items-center pt-3 border-t border-slate-700">
                  <span className="text-slate-300 font-medium">Total</span>
                  <span className="text-white text-lg font-bold tabular-nums">
                    ${selectedOrder?.total_amount.toFixed(2)}
                  </span>
                </div>
              </>
            )}
          </div>
        </SheetContent>
      </Sheet>
    </div>
  );
}
```

### 2.9 Stock logs page

**`app/stock-logs/page.tsx`** — filterable audit trail of every stock movement (`sale`, `restock`, `adjustment`).

```tsx
"use client";

import { useEffect, useState, useCallback } from "react";
import { stockLogsApi, productsApi } from "@/lib/api";
import { Badge } from "@/components/ui/badge";
import { Skeleton } from "@/components/ui/skeleton";
import { Alert, AlertDescription } from "@/components/ui/alert";
import { Button } from "@/components/ui/button";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "@/components/ui/select";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@/components/ui/table";
import { AlertCircle, ClipboardList, ArrowDown, ArrowUp, SlidersHorizontal } from "lucide-react";

interface StockLog {
  id: number;
  product_id: number;
  product_name: string;
  change_type: string;
  quantity_change: number;
  quantity_after: number;
  reference_id: number | null;
  created_at: string;
}

interface Product {
  id: number;
  name: string;
}

const CHANGE_TYPES = ["sale", "restock", "adjustment"];

function ChangeTypeBadge({ type }: { type: string }) {
  const styles: Record<string, string> = {
    sale: "bg-red-950 text-red-400 border-red-800",
    restock: "bg-emerald-950 text-emerald-400 border-emerald-800",
    adjustment: "bg-sky-950 text-sky-400 border-sky-800",
  };
  return (
    <Badge className={`${styles[type] ?? "bg-slate-800 text-slate-400 border-slate-700"} capitalize`}>
      {type}
    </Badge>
  );
}

export default function StockLogsPage() {
  const [logs, setLogs] = useState<StockLog[]>([]);
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);
  const [filterProductId, setFilterProductId] = useState<string>("");
  const [filterType, setFilterType] = useState<string>("");

  const fetchLogs = useCallback(async () => {
    setLoading(true);
    try {
      const params: { product_id?: number; change_type?: string } = {};
      if (filterProductId) params.product_id = parseInt(filterProductId);
      if (filterType) params.change_type = filterType;
      const res = await stockLogsApi.getAll(params);
      setLogs(res.data.stock_logs);
    } catch {
      setError("Failed to load stock logs.");
    } finally {
      setLoading(false);
    }
  }, [filterProductId, filterType]);

  useEffect(() => {
    fetchLogs();
  }, [fetchLogs]);

  useEffect(() => {
    productsApi.getAll().then((r) => setProducts(r.data.products)).catch(() => {});
  }, []);

  const clearFilters = () => {
    setFilterProductId("");
    setFilterType("");
  };

  const hasFilters = filterProductId || filterType;

  return (
    <div className="p-6 space-y-5 max-w-6xl">
      <div>
        <h1 className="text-white text-2xl font-bold tracking-tight">Stock Logs</h1>
        <p className="text-slate-400 text-sm mt-0.5">Full history of inventory movements</p>
      </div>

      {error && (
        <Alert className="bg-red-950 border-red-800 text-red-300">
          <AlertCircle className="h-4 w-4 text-red-400" />
          <AlertDescription>{error}</AlertDescription>
        </Alert>
      )}

      {/* Filters */}
      <div className="flex flex-wrap gap-3 items-end">
        <div className="flex items-center gap-1.5 text-slate-400 text-sm">
          <SlidersHorizontal className="h-4 w-4" />
          <span>Filter by</span>
        </div>

        <Select value={filterProductId} onValueChange={setFilterProductId}>
          <SelectTrigger className="w-48 bg-slate-900 border-slate-700 text-white focus:ring-violet-500">
            <SelectValue placeholder="All products" />
          </SelectTrigger>
          <SelectContent className="bg-slate-800 border-slate-700 text-white">
            {products.map((p) => (
              <SelectItem key={p.id} value={String(p.id)} className="focus:bg-slate-700">
                {p.name}
              </SelectItem>
            ))}
          </SelectContent>
        </Select>

        <Select value={filterType} onValueChange={setFilterType}>
          <SelectTrigger className="w-40 bg-slate-900 border-slate-700 text-white focus:ring-violet-500">
            <SelectValue placeholder="All types" />
          </SelectTrigger>
          <SelectContent className="bg-slate-800 border-slate-700 text-white">
            {CHANGE_TYPES.map((t) => (
              <SelectItem key={t} value={t} className="focus:bg-slate-700 capitalize">
                {t}
              </SelectItem>
            ))}
          </SelectContent>
        </Select>

        {hasFilters && (
          <Button
            variant="ghost"
            size="sm"
            onClick={clearFilters}
            className="text-slate-400 hover:text-white hover:bg-slate-800"
          >
            Clear filters
          </Button>
        )}
      </div>

      <div className="rounded-xl border border-slate-800 bg-slate-900 overflow-hidden">
        <Table>
          <TableHeader>
            <TableRow className="border-slate-800 hover:bg-transparent">
              {["Product", "Type", "Change", "Stock after", "Order ref", "Date"].map((h) => (
                <TableHead key={h} className="text-slate-400 font-medium text-xs uppercase tracking-wide">
                  {h}
                </TableHead>
              ))}
            </TableRow>
          </TableHeader>
          <TableBody>
            {loading
              ? [...Array(6)].map((_, i) => (
                  <TableRow key={i} className="border-slate-800">
                    {[...Array(6)].map((__, j) => (
                      <TableCell key={j}>
                        <Skeleton className="h-4 bg-slate-800" />
                      </TableCell>
                    ))}
                  </TableRow>
                ))
              : logs.length === 0
              ? (
                  <TableRow className="border-slate-800">
                    <TableCell colSpan={6} className="py-16 text-center">
                      <ClipboardList className="h-8 w-8 text-slate-600 mx-auto mb-2" />
                      <p className="text-slate-500 text-sm">No stock movements found.</p>
                    </TableCell>
                  </TableRow>
                )
              : logs.map((log) => (
                  <TableRow key={log.id} className="border-slate-800 hover:bg-slate-800/50">
                    <TableCell className="text-white font-medium">{log.product_name}</TableCell>
                    <TableCell>
                      <ChangeTypeBadge type={log.change_type} />
                    </TableCell>
                    <TableCell>
                      <span
                        className={`flex items-center gap-1 font-mono text-sm font-semibold tabular-nums ${
                          log.quantity_change > 0 ? "text-emerald-400" : "text-red-400"
                        }`}
                      >
                        {log.quantity_change > 0 ? (
                          <ArrowUp className="h-3.5 w-3.5" />
                        ) : (
                          <ArrowDown className="h-3.5 w-3.5" />
                        )}
                        {log.quantity_change > 0 ? `+${log.quantity_change}` : log.quantity_change}
                      </span>
                    </TableCell>
                    <TableCell className="text-slate-300 tabular-nums">{log.quantity_after}</TableCell>
                    <TableCell>
                      {log.reference_id ? (
                        <span className="text-slate-400 text-sm font-mono">#{log.reference_id}</span>
                      ) : (
                        <span className="text-slate-600 text-sm">—</span>
                      )}
                    </TableCell>
                    <TableCell className="text-slate-400 text-sm">
                      {new Date(log.created_at).toLocaleString()}
                    </TableCell>
                  </TableRow>
                ))}
          </TableBody>
        </Table>
      </div>

      {!loading && logs.length > 0 && (
        <p className="text-slate-500 text-xs text-right">{logs.length} records</p>
      )}
    </div>
  );
}
```

### 2.10 Run the frontend

```bash
cp .env.local.example .env.local   # edit NEXT_PUBLIC_API_URL if needed
npm run dev
```

The app runs on `http://localhost:3000` and redirects `/` → `/dashboard` (which then redirects to `/login` if no token is present, since `lib/api.ts` clears storage and forces a redirect on any `401`).

---

## Part 3 — Running the full stack together

1. Start MySQL and ensure `shopmanager_db` exists.
2. In `shopmanager-api/`: activate the venv, `python run.py` (port 5000).
3. In `shopmanager-nextjs/`: `npm run dev` (port 3000).
4. Visit `http://localhost:3000/register`, create an **admin** account first (needed for product CRUD), then log in.
5. Add a few products, place an order, and check the Dashboard and Stock Logs pages update accordingly.

**Data model summary**

```ts
User      { id, username, role: "admin" | "staff", created_at }
Product   { id, name, sku, price, quantity, category, low_stock_threshold, low_stock_flag, created_at }
Order     { id, order_number, total_amount, created_by, created_by_username, created_at, items? }
OrderItem { id, product_id, product_name, quantity_sold, unit_price, subtotal }
StockLog  { id, product_id, product_name, change_type, quantity_change, quantity_after, reference_id, created_at }
```

**Key design decisions**

- Dark theme throughout (`slate-950` background, `slate-900` cards, `violet-600` accent).
- JWT stored in `localStorage`; attached via an Axios request interceptor; any `401` clears storage and redirects to `/login`.
- The sidebar self-hides on `/login` and `/register` via `usePathname()`.
- Role enforcement happens server-side (`roles_required("admin")`); the frontend simply surfaces whatever error the API returns.
- Every mutation re-fetches its list afterward rather than mutating local state optimistically, so the UI always reflects the server's truth.
- Stock changes are always paired with a `StockLog` row, giving a full audit trail for `sale`, `restock`, and `adjustment` events.
