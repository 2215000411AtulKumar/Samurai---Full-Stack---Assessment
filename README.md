# Activity Feed + Notification System

A production-grade, local-runnable Activity Feed and Notification System inspired by GitHub/LinkedIn.

## 🚀 Quick Start

### Option 1: Docker Compose (Recommended)

```bash
# Clone and start all services
docker compose up -d

# View logs
docker compose logs -f api

# Stop services
docker compose down
```

### Option 2: Local Development

```bash
# Install dependencies
pip install -r requirements.txt

# Start PostgreSQL and Redis (or use Docker)
docker run -d --name postgres -p 5432:5432 -e POSTGRES_PASSWORD=postgres postgres:15
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Initialize database
python -c "from app.core.database import init_db; import asyncio; asyncio.run(init_db())"

# Run the application
uvicorn app.main:app --host 0.0.0.0 --port 8080 --reload
```

## 📡 API Endpoints

### Event Ingestion
```bash
POST /events
Content-Type: application/json

{
  "actor_id": "user_123",
  "verb": "created",
  "object_type": "issue",
  "object_id": "issue_456",
  "target_user_ids": ["user_789", "user_101"],
  "idempotency_key": "unique_key_123"
}
```

### Feed Retrieval
```bash
GET /feed?user_id=user_123&cursor=base64encoded&limit=20
```

### Notifications (Polling)
```bash
GET /notifications?user_id=user_123&since=2024-01-15T10:00:00Z
```

### Notifications (Real-time SSE)
```bash
GET /notifications/stream?user_id=user_123
# Returns SSE stream of notifications
```

### Analytics
```bash
GET /top?window=1m    # Last minute (real-time)
GET /top?window=5m    # Last 5 minutes
GET /top?window=1h    # Last hour
```

## 🧪 Load Testing

### Run Load Tests

```bash
# Using the built-in load testing script
python load_test.py

# Or using ab (Apache Bench)
ab -c 200 -n 2000 -T application/json -p payload.json http://localhost:8080/events
```

### Test Parameters

- **Concurrency levels**: 200, 600, 1000, 1400, 1800
- **Stored events**: 100k, 300k, 500k, 700k, 900k
- **Endpoints tested**:
  - `POST /events` - Event ingestion
  - `GET /feed` - Feed retrieval
  - `GET /notifications` - Notification polling

## 📊 Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENTS                                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────────┐
│                      API GATEWAY                                 │
└───────────────────────────┬─────────────────────────────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
   ┌──────────┐      ┌──────────┐      ┌──────────┐
   │PostgreSQL│      │  Redis   │      │  App     │
   │  :5432   │      │  :6379   │      │  :8080   │
   └──────────┘      └──────────┘      └──────────┘
```

### Key Components

1. **FastAPI** - Async web framework for high performance
2. **PostgreSQL** - Primary data store with optimized indexes
3. **Redis** - Caching and real-time analytics counters
4. **SSE** - Server-Sent Events for real-time notifications

### Design Decisions

- **Fanout-on-Write**: Pre-compute feeds for fast reads
- **Cursor-based Pagination**: No duplicates, no skips, efficient with large datasets
- **Sliding Window Analytics**: Real-time counts with Redis ring buffer
- **Idempotent Events**: Safe retries with idempotency keys

## 📁 Project Structure

```
samurai_assessment/
├── app/
│   ├── main.py           # FastAPI application
│   ├── models/
│   │   └── database.py   # SQLAlchemy models
│   ├── schemas/
│   │   └── schemas.py    # Pydantic schemas
│   ├── core/
│   │   ├── config.py     # Configuration loader
│   │   └── database.py   # DB connection management
│   └── services/
│       ├── event_service.py
│       ├── feed_service.py
│       ├── notification_service.py
│       └── analytics_service.py
├── docs/
│   └── ARCHITECTURE.md   # Detailed architecture document
├── config.yaml           # Application configuration
├── docker-compose.yml    # Docker services
├── Dockerfile            # API container
├── requirements.txt      # Python dependencies
└── load_test.py          # Load testing script
```

## ⚙️ Configuration

All configuration is managed via `config.yaml`:

```yaml
database:
  host: "localhost"
  port: 5432
  username: "postgres"
  password: "postgres"
  name: "activity_feed"
  pool_size: 20

redis:
  host: "localhost"
  port: 6379
  cache_ttl: 3600

app:
  host: "0.0.0.0"
  port: 8080
```

## 🔧 Scaling Considerations

### 10× Traffic Scaling
- Add more API instances behind load balancer
- Use PostgreSQL read replicas
- Implement Redis Cluster
- Add message queue for async processing

### 10× Events Scaling (200M → 2B)
- Shard by user_id hash
- Partition events table by time
- Archive old events to cold storage
- Trim user feeds to fixed size

## 📈 Performance Targets

| Endpoint | P95 Latency | Target |
|----------|-------------|--------|
| POST /events | < 50ms | Idempotency + insert |
| GET /feed | < 100ms | Cache hit |
| GET /notifications | < 50ms | Index scan |
| GET /top | < 500ms | Aggregated query |

## 🛡️ Reliability Features

- **At-least-once delivery** for notifications
- **Idempotent event creation** with client-provided keys
- **Cursor-based pagination** for stable results
- **Graceful degradation** under load

## 📝 License

MIT
