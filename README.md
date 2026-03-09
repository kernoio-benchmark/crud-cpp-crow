# crud-cpp-crow

A minimal CRUD HTTP service built with C++ (Crow framework) and PostgreSQL (libpqxx).

## Stack

- **Language:** C++17
- **HTTP framework:** [Crow v1.2.0](https://github.com/CrowCpp/Crow)
- **Database client:** libpqxx
- **Database:** PostgreSQL 16
- **Build:** gcc:13 multi-stage → debian:bookworm-slim

## Endpoints

| Method | Path           | Description              | Status |
|--------|----------------|--------------------------|--------|
| GET    | /health        | Health check             | 200    |
| GET    | /items         | List all items           | 200    |
| POST   | /items         | Create an item           | 201    |
| GET    | /items/:id     | Get item by ID           | 200/404|
| PUT    | /items/:id     | Update item by ID        | 200/404|
| DELETE | /items/:id     | Delete item by ID        | 204/404|

## Running

```bash
docker compose up --build
```

The service listens on **port 9041** on the host.

```bash
# Health check
curl http://localhost:9041/health

# Create an item
curl -X POST http://localhost:9041/items \
  -H "Content-Type: application/json" \
  -d '{"name": "Widget", "description": "A sample item"}'

# List items
curl http://localhost:9041/items

# Get item by ID
curl http://localhost:9041/items/1

# Update item
curl -X PUT http://localhost:9041/items/1 \
  -H "Content-Type: application/json" \
  -d '{"name": "Updated Widget", "description": "New description"}'

# Delete item
curl -X DELETE http://localhost:9041/items/1
```

## Stopping

```bash
docker compose down -v
```
