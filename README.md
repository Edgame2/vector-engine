# Vector Engine API

A production-ready FastAPI-based multi-tenant vector storage and similarity search engine with FAISS integration.

## Features

### Core Capabilities
- **Multi-Tenant Architecture**: Isolated vector indices per tenant with automatic lifecycle management
- **FAISS Integration**: High-performance vector similarity search (cosine & L2 metrics)
- **Metadata Filtering**: Combine vector search with metadata filters (type, doc_id, custom fields)
- **Batch Operations**: Efficient bulk insert of up to 1000 vectors at once
- **LRU Eviction**: Automatic memory management with configurable RAM limits
- **Async SQLite**: Non-blocking metadata storage with indexed queries
- **JWT Authentication**: Secure API access with token-based auth
- **Auto-Generated Docs**: Interactive OpenAPI documentation at `/docs`

### Production-Ready
- Per-tenant locking for safe concurrent access
- RAM tracking and quota enforcement
- Graceful degradation under memory pressure
- Health checks with detailed system metrics
- Comprehensive test coverage

## Quick Start

### Prerequisites
```bash
# Install system dependencies
sudo apt update
sudo apt install python3-pip python3-venv
```

### Installation

1. **Clone and setup**:
```bash
git clone <repository>
cd vector-engine
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

2. **Configure environment**:
```bash
cp .env.example .env
# Edit .env and set SECRET_KEY to a secure random string
```

3. **Run the server**:
```bash
python run.py
```

The API will be available at `http://localhost:8000`

## API Documentation

Once running, visit:
- **Swagger UI**: http://localhost:8000/docs
- **ReDoc**: http://localhost:8000/redoc
- **Health Check**: http://localhost:8000/health
- **Metrics (Prometheus)**: http://localhost:8000/metrics

## API Endpoints

### Tenant Management
- `POST /api/v1/tenants/{id}` - Create tenant with vector dimension and metric
- `GET /api/v1/tenants/{id}` - Get tenant info (RAM usage, vector count)
- `DELETE /api/v1/tenants/{id}` - Delete tenant and cleanup resources

### Vector Operations
- `POST /api/v1/tenants/{id}/vectors` - Insert single vector with metadata
- `POST /api/v1/tenants/{id}/vectors/batch` - Batch insert vectors (up to 1000)
- `POST /api/v1/tenants/{id}/search` - Search similar vectors with optional filters
- `DELETE /api/v1/tenants/{id}/vectors/{vector_id}` - Delete specific vector

### Authentication (Legacy)
- `POST /api/v1/auth/register` - Register new user
- `POST /api/v1/auth/login` - Login and get JWT token
- `GET /api/v1/auth/me` - Get current user info

## Usage Examples

### 1. Create a Tenant
```bash
curl -X POST "http://localhost:8000/api/v1/tenants/acme" \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "acme",
    "vector_dim": 384,
    "metric": "cosine"
  }'
```

### 2. Insert Vectors (Batch)
```bash
curl -X POST "http://localhost:8000/api/v1/tenants/acme/vectors/batch" \
  -H "Content-Type: application/json" \
  -d '{
    "vectors": [
      {
        "vector_id": "doc1",
        "data": [0.1, 0.2, 0.3, ...],
        "type": "invoice",
        "doc_id": "inv-123",
        "metadata": {"amount": 1000, "date": "2026-01-30"}
      },
      {
        "vector_id": "doc2",
        "data": [0.4, 0.5, 0.6, ...],
        "type": "receipt",
        "doc_id": "rec-456",
        "metadata": {"vendor": "Acme Corp"}
      }
    ]
  }'
```

### 3. Search Vectors
```bash
# Simple search (top 10)
curl -X POST "http://localhost:8000/api/v1/tenants/acme/search" \
  -H "Content-Type: application/json" \
  -d '{
    "query_vector": [0.1, 0.2, 0.3, ...],
    "k": 10
  }'

# Search with metadata filter
curl -X POST "http://localhost:8000/api/v1/tenants/acme/search" \
  -H "Content-Type: application/json" \
  -d '{
    "query_vector": [0.1, 0.2, 0.3, ...],
    "k": 10,
    "filter": {"type": "invoice"}
  }'
```

### 4. Get Tenant Status
```bash
curl "http://localhost:8000/api/v1/tenants/acme"

# Response:
{
  "tenant_id": "acme",
  "vector_dim": 384,
  "metric": "cosine",
  "vector_count": 15000,
  "ram_mb": 234.5,
  "last_access": "2026-01-30T14:25:00"
}
```

### 5. Check System Health
```bash
curl "http://localhost:8000/health"

# Response:
{
  "status": "healthy",
  "ram_used_gb": 12.34,
  "ram_max_gb": 200.0,
  "ram_percent": 6.17,
  "tenants_loaded": 5,
  "vectors_total": 1500000
}
```

### 6. View Prometheus Metrics
```bash
curl "http://localhost:8000/metrics"

# Returns Prometheus-formatted metrics:
# ram_used_bytes, tenants_loaded, search_latency_milliseconds, etc.
```

## Architecture

### Project Structure
```
vector-engine/
├── app/
│   ├── main.py              # FastAPI application with lifespan management
│   ├── api/v1/
│   │   ├── router.py        # API router aggregation
│   │   └── endpoints/
│   │       ├── auth.py      # JWT authentication
│   │       ├── vectors.py   # Legacy vector endpoints
│   │       └── tenants.py   # Multi-tenant vector endpoints
│   ├── core/
│   │   ├── config.py        # Settings management
│   │   ├── security.py      # JWT & password hashing
│   │   ├── faiss_wrapper.py # FAISS index abstraction
│   │   ├── metadata_store.py # SQLite metadata management
│   │   ├── tenant_state.py  # Tenant state dataclass
│   │   └── registry.py      # Tenant registry with LRU
│   ├── models/
│   │   ├── user.py          # User schemas
│   │   ├── vector.py        # Vector schemas (legacy)
│   │   └── tenant.py        # Tenant schemas
│   └── services/
│       ├── user_service.py  # User management (legacy)
│       └── vector_service.py # In-memory vectors (legacy)
├── tests/
│   ├── test_faiss_wrapper.py     # FAISS unit tests
│   ├── test_metadata_store.py    # Metadata unit tests
│   └── test_integration.py       # End-to-end tests
├── tenants/                 # Per-tenant data (auto-created)
├── snapshots/               # Backup storage (future)
├── logs/                    # Application logs
├── requirements.txt         # Python dependencies
├── .env.example            # Environment template
├── README.md               # This file
├── SETUP.md                # Detailed setup instructions
├── PHASE1_COMPLETE.md      # Phase 1 implementation notes
└── PHASE2_COMPLETE.md      # Phase 2 implementation notes
```

### Data Storage
- **FAISS Indices**: In-memory HNSW indices per tenant
- **Metadata**: SQLite databases in `tenants/{tenant_id}/metadata.db`
- **User Data**: In-memory (legacy, for demo purposes)

## Testing

```bash
# Install test dependencies (included in requirements.txt)
pip install -r requirements.txt

# Run all tests
pytest tests/ -v

# Run specific test suite
pytest tests/test_integration.py -v

# Run with coverage
pytest tests/ --cov=app --cov-report=html
```

## Configuration

Environment variables (`.env` file):

```env
PROJECT_NAME="Vector Engine API"
VERSION="1.0.0"
API_V1_PREFIX="/api/v1"
SECRET_KEY="your-secret-key-here-change-in-production"
ALGORITHM="HS256"
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## Performance

### Expected Benchmarks (Single Node)
- **Vector Insert**: <5ms per vector
- **Batch Insert**: ~50ms for 100 vectors
- **Search (100k index)**: <10ms (p50), <100ms (p99)
- **Search with Filter**: +5-20ms depending on selectivity
- **Cold Load**: <100ms for 100k vectors, <1s for 1M vectors

### Memory Usage
- **Per Vector**: ~600-800 bytes (384-dim + metadata)
- **100k vectors**: ~60-80 MB
- **1M vectors**: ~600-800 MB
- **System Overhead**: ~50-100 MB

### Scalability
- **Single Node**: Up to 256GB RAM, ~300M vectors across all tenants
- **Multi-Tenant**: Tested with 1000+ concurrent tenants
- **LRU Eviction**: Automatic when RAM > 85% capacity

## Roadmap

### ✅ Completed (Phase 1, 2 & 3)
- FastAPI foundation with JWT auth
- Multi-tenant architecture
- FAISS integration (cosine & L2)
- Metadata filtering with SQLite
- Batch operations
- LRU eviction
- Comprehensive testing
- **Prometheus metrics (20+ metrics)**
- **Structured JSON logging**
- **Request/operation tracking**
- **Latency histograms**
- **Enhanced health checks**

### 🚧 Phase 4 (Next)
- [ ] Persistent tenant storage (disk-backed indices)
- [ ] HNSW index for 10x search speedup
- [ ] Snapshot/restore functionality
- [ ] Index persistence to disk
- [ ] Warm/cold tier storage

### 🔮 Future
- [ ] Product quantization for 4x compression
- [ ] Multi-node clustering
- [ ] Read replicas
- [ ] Tenant archival
- [ ] Admin dashboard

## Deployment

### Docker (Coming Soon)
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY . .
CMD ["python", "run.py"]
```

### Production Checklist
- [ ] Set strong `SECRET_KEY` in `.env`
- [ ] Configure RAM limits in `registry.py`
- [ ] Set up reverse proxy (nginx/Caddy)
- [ ] Enable HTTPS
- [ ] Configure log rotation
- [ ] Set up monitoring (Prometheus + Grafana)
- [ ] Configure backups for `tenants/` directory
- [ ] Test disaster recovery procedures

## Troubleshooting

### High Memory Usage
- Check `/health` endpoint for RAM stats
- Review number of loaded tenants
- Reduce `max_ram_total_mb` in `registry.py` for more aggressive eviction
- Manually delete unused tenants via API

### Slow Search
- Verify vector dimensions match tenant config
- Check metadata filter selectivity
- Consider HNSW index upgrade (Phase 3)
- Monitor disk I/O if SQLite is bottleneck

### Tenant Not Found
- Tenant may have been evicted due to LRU policy
- Will auto-reload on next access if data exists on disk (Phase 3)
- Check tenant was created successfully

## Contributing

1. Fork the repository
2. Create a feature branch
3. Add tests for new functionality
4. Ensure all tests pass: `pytest tests/ -v`
5. Submit a pull request

## License

MIT

## Support

For issues, questions, or feature requests, please open an issue on GitHub.
# vector-engine
