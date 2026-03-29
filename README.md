# 🏭 Multi-Vendor Inventory System

A production-ready FastAPI backend for managing product inventory with multi-vendor support, stock tracking, and purchase order workflows.

---

## 📐 Architecture Overview

```
multi-vendor-inventory/
├── app/
│   ├── api/v1/endpoints/     # Route handlers (stocks, vendors, purchase_orders)
│   ├── core/                 # Config, security, exceptions
│   ├── db/                   # Database session, base model
│   ├── models/               # SQLAlchemy ORM models
│   ├── schemas/              # Pydantic request/response schemas
│   ├── services/             # Business logic layer
│   └── repositories/         # Data access layer (Repository pattern)
├── tests/
│   ├── unit/                 # Unit tests per service
│   └── integration/          # End-to-end API tests
├── scripts/
│   └── seed.py               # Database seeding script
├── docker-compose.yml
├── Dockerfile
├── alembic.ini
└── requirements.txt
```

---

## 🧩 Domain Model

```
StockItem ←──── StockVendor (association table) ────→ Vendor
    │                                                      │
    └──────────── PurchaseOrder ───────────────────────────┘
                       │
                  PurchaseOrderItem
```

- **StockItem**: Central product registry with SKU, name, quantity
- **Vendor**: Supplier with contact info and approval status
- **StockVendor**: Many-to-many link between StockItem and Vendor (with vendor price per item)
- **PurchaseOrder**: Order placed to a vendor for specific stock items
- **PurchaseOrderItem**: Line items within an order

---

## 🚀 Features

- ✅ Stock item CRUD with quantity tracking
- ✅ Vendor CRUD with approval workflow
- ✅ Link/unlink vendors to stock items (many-to-many)
- ✅ Create purchase orders with vendor selection (only linked vendors allowed)
- ✅ Order status transitions: DRAFT → SUBMITTED → APPROVED/REJECTED → COMPLETED
- ✅ Low-stock alerts (configurable threshold)
- ✅ Pagination, filtering, and search on all list endpoints
- ✅ Global exception handling with structured error responses
- ✅ Async SQLAlchemy with PostgreSQL via asyncpg
- ✅ Alembic migrations
- ✅ Docker + Docker Compose setup
- ✅ Full test suite (pytest + pytest-asyncio)

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| Framework | FastAPI |
| ORM | SQLAlchemy 2.0 (async) |
| Database | PostgreSQL (via asyncpg) |
| Validation | Pydantic v2 |
| Migrations | Alembic |
| Testing | pytest, pytest-asyncio, httpx |
| Containerization | Docker, Docker Compose |

---

## 🏃 Running Locally

### Prerequisites
- Docker & Docker Compose

### Steps

```bash
# Clone the repo
git clone <repo-url>
cd multi-vendor-inventory

# Start all services
docker-compose up --build

# Run migrations
docker-compose exec app alembic upgrade head

# Seed sample data (optional)
docker-compose exec app python scripts/seed.py
```

API available at: `http://localhost:8000`  
Swagger Docs: `http://localhost:8000/docs`  
ReDoc: `http://localhost:8000/redoc`

---

## 🔑 Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `postgresql+asyncpg://...` | Async PostgreSQL URL |
| `DB_POOL_SIZE` | `10` | Connection pool size |
| `DEBUG` | `false` | Enable debug mode |
| `LOW_STOCK_THRESHOLD` | `10` | Alert threshold for low stock |

---

## 📡 API Endpoints

### Stock Items
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/stocks` | List all stock items (paginated) |
| POST | `/api/v1/stocks` | Create a stock item |
| GET | `/api/v1/stocks/{id}` | Get stock item detail |
| PUT | `/api/v1/stocks/{id}` | Update stock item |
| DELETE | `/api/v1/stocks/{id}` | Delete stock item |
| GET | `/api/v1/stocks/{id}/vendors` | Get vendors linked to this item |
| POST | `/api/v1/stocks/{id}/vendors/{vendor_id}` | Link a vendor to a stock item |
| DELETE | `/api/v1/stocks/{id}/vendors/{vendor_id}` | Unlink a vendor |
| GET | `/api/v1/stocks/low-stock` | List items below threshold |

### Vendors
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/vendors` | List all vendors |
| POST | `/api/v1/vendors` | Create a vendor |
| GET | `/api/v1/vendors/{id}` | Get vendor detail |
| PUT | `/api/v1/vendors/{id}` | Update vendor |
| DELETE | `/api/v1/vendors/{id}` | Delete vendor |
| PATCH | `/api/v1/vendors/{id}/approve` | Approve a vendor |

### Purchase Orders
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/orders` | List all orders (paginated) |
| POST | `/api/v1/orders` | Create a purchase order |
| GET | `/api/v1/orders/{id}` | Get order detail |
| PATCH | `/api/v1/orders/{id}/submit` | Submit order for approval |
| PATCH | `/api/v1/orders/{id}/approve` | Approve order |
| PATCH | `/api/v1/orders/{id}/reject` | Reject order |
| PATCH | `/api/v1/orders/{id}/complete` | Mark order as completed (updates stock) |

---

## 🧪 Running Tests

```bash
# Inside container
docker-compose exec app pytest tests/ -v

# With coverage
docker-compose exec app pytest tests/ --cov=app --cov-report=term-missing
```

---

## 🗂️ Design Decisions

1. **Repository Pattern**: Separates DB queries from business logic, making services testable in isolation.
2. **Service Layer**: All business rules live in services — e.g., vendor eligibility check before order creation.
3. **Async-first**: All DB calls are async using SQLAlchemy 2.0 + asyncpg for maximum throughput.
4. **Versioned API**: All routes are under `/api/v1/` for forward compatibility.
5. **Idempotent stock updates**: `complete_order` is guarded to prevent double-stock-crediting.
6. **Soft deletes**: Vendors use `is_active` flag; hard delete only if no linked orders.
