# AsynapRous - Asynchronous Web Framework with Proxy & Channel Management

## Overview

AsynapRous is a lightweight, Python-based asynchronous web framework that includes a reverse proxy server with advanced connection pooling and channel management. This implementation provides concurrent client handling, efficient backend connection reuse, and intelligent load balancing.

## Recent Implementation

### Channel Management & Proxy Enhancement (April 2026)

A comprehensive update has been implemented to provide production-ready proxy and backend services with connection pooling, multi-threading, and load balancing capabilities.

## Key Components

### 1. Channel Management (`daemon/channel.py`) - NEW

The channel management system provides efficient connection pooling and lifecycle management.

#### **Channel Class**
Represents a single connection to a backend server.

```python
from daemon.channel import Channel

channel = Channel(host="192.168.56.103", port=9000)
if channel.connect():
    response = channel.send_request(http_request)
    channel.close()
```

**Features:**
- Socket connection creation and management
- Request forwarding with error handling
- Idle timeout detection (configurable)
- Connection state tracking (active, idle, connected)
- Automatic closure and cleanup

#### **ChannelPool Class**
Thread-safe pool for managing multiple backend connections.

```python
from daemon.channel import get_channel_pool

# Get or create the global channel pool
pool = get_channel_pool(max_pool_size=20, idle_timeout=300)

# Get a channel (reuses existing or creates new)
channel = pool.get_channel("192.168.56.103", 9000)
response = channel.send_request(request)

# Release back to pool for reuse
pool.release_channel(channel)

# Cleanup stale connections
pool.cleanup_stale_channels()

# Get statistics
stats = pool.get_pool_stats()
print(stats)  # {"192.168.56.103:9000": {"idle": 3, "active": 2, "total": 5}}
```

**Configuration Parameters:**
- `max_pool_size` (int): Maximum connections per backend (default: 10)
- `idle_timeout` (int): Seconds before closing idle connections (default: 300 = 5 minutes)

**Benefits:**
- Reduces overhead of connection creation
- Reuses connections across requests
- Thread-safe operations
- Automatic stale connection cleanup
- Per-backend pool management

---

### 2. Proxy Server (`daemon/proxy.py`) - Enhanced

The proxy server now supports multi-threading, connection pooling, and load balancing.

#### **Features**

**Multi-threading Support**
```python
# Each client connection handled in a separate thread
# Allows concurrent request handling
```

**Load Balancing**
- **Round-robin**: Distributes requests evenly across backends
- **Random**: Random backend selection
- Configurable per hostname

**Connection Pooling**
- Automatic reuse of backend connections
- Configurable pool size and timeout
- Graceful handling of pool exhaustion

**Usage:**
```python
from daemon import create_proxy

routes = {
    "app1.local": (["192.168.56.103:9001", "192.168.56.104:9001"], "round-robin"),
    "app2.local": (["192.168.56.103:9002"], "round-robin"),
    "192.168.56.103:8080": (["192.168.56.103:9000"], "round-robin"),
}

create_proxy("0.0.0.0", 8080, routes)
```

**Error Handling**
- 400 Bad Request - No Host header
- 404 Not Found - Hostname not in routes
- 500 Internal Server Error - Server errors
- 502 Bad Gateway - Backend connection failure
- 503 Service Unavailable - Connection pool exhausted

---

### 3. Backend Server (`daemon/backend.py`) - Enhanced

The backend now supports multi-threaded client connections.

#### **Features**

**Multi-threading**
```python
# Default mode spawns daemon threads for each client
# Allows handling multiple concurrent requests
```

**Multiple Async Modes**
- `threading` - Default multi-threaded mode
- `callback` - Event-driven architecture
- `coroutine` - Async/await with asyncio

**Usage:**
```python
from daemon import create_backend

routes = {
    ("GET", "/hello"): hello_handler,
    ("POST", "/api/data"): post_handler,
}

create_backend("127.0.0.1", 9000, routes)
```

---

### 4. Request Processing (`daemon/request.py`) - Enhanced

The request object now properly handles hooks and cookies.

#### **Features**

```python
from daemon.request import Request

req = Request()
req.prepare(http_request_string, routes)

# Access parsed data
print(req.method)      # "GET"
print(req.path)        # "/api/users"
print(req.headers)     # {"host": "app1.local", "cookie": "..."}
print(req.body)        # Request body content
print(req.hook)        # Matched route handler function
print(req.cookies)     # {"session": "abc123", ...}
```

---

### 5. HTTP Adapter (`daemon/httpadapter.py`) - Enhanced

The HTTP adapter now properly invokes route handlers.

#### **Features**

**Synchronous Handler Execution**
```python
@app.route('/hello', methods=['GET'])
def hello(headers, body):
    return {"message": "Hello, world!"}
```

**Error Responses**
- Automatic JSON formatting for handler results
- Proper HTTP status code responses
- Exception handling with 500 errors

---

## Architecture

```
┌─────────────────────────────────────────┐
│       Client Connections                │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│    Proxy Server (Port 8080)             │
│  - Multi-threaded request handling      │
│  - Load balancing (round-robin/random)  │
│  - Request routing by hostname          │
└────────────┬────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────┐
│    Channel Pool                         │
│  - Connection reuse                     │
│  - Thread-safe operations               │
│  - Idle timeout management              │
└────────────┬────────────────────────────┘
             │
      ┌──────┴──────┬──────────┐
      ▼             ▼          ▼
   Backend1    Backend2    Backend3
   (9001)      (9002)      (9003)
```

## Configuration

### Proxy Configuration (`config/proxy.conf`)

```
host "app1.local" {
    proxy_pass http://192.168.56.103:9001;
    dist_policy round-robin
}

host "app2.local" {
    proxy_pass http://192.168.56.103:9002;
    proxy_pass http://192.168.56.103:9003;
    dist_policy round-robin
}
```

### Runtime Configuration

```python
# Backend
python start_backend.py --server-ip 127.0.0.1 --server-port 9000

# Proxy
python start_proxy.py --proxy-ip 0.0.0.0 --proxy-port 8080
```

### Pool Configuration

Edit `daemon/proxy.py` in `run_proxy()` function:

```python
# Initialize the global channel pool for backend connections
channel_pool = get_channel_pool(max_pool_size=20, idle_timeout=300)
```

**Parameters:**
- `max_pool_size=20` - Maximum 20 connections per backend
- `idle_timeout=300` - Close idle connections after 5 minutes

## Usage Examples

### Starting a Backend Server

```python
from daemon.asynaprous import AsynapRous

app = AsynapRous()

@app.route('/api/users', methods=['GET'])
def get_users(headers, body):
    return {"users": ["alice", "bob", "charlie"]}

@app.route('/api/users', methods=['POST'])
def create_user(headers, body):
    return {"status": "created"}

app.prepare_address("127.0.0.1", 9000)
app.run()
```

### Starting a Proxy Server

```bash
python start_proxy.py --proxy-ip 0.0.0.0 --proxy-port 8080
```

### Testing the Proxy

```bash
# Request to app1.local (routed to 9001)
curl -H "Host: app1.local" http://localhost:8080/api/users

# Request to app2.local (routed to 9002 or 9003 with load balancing)
curl -H "Host: app2.local" http://localhost:8080/api/data
```

## Performance Characteristics

### Connection Pooling Impact

**Without Pooling (Old)**
- New socket connection for each request: ~10-50ms
- High resource usage under load
- Potential connection exhaustion

**With Pooling (New)**
- Reused connections: ~1-5ms
- Lower resource utilization
- Graceful pool exhaustion handling
- Configurable timeouts prevent stale connections

### Multi-threading Impact

**Single-threaded**
- Sequential request handling
- Limited concurrent clients
- Higher latency for multiple requests

**Multi-threaded**
- Concurrent client handling
- Better utilization of multi-core systems
- Lower average latency

## Files Modified/Created

### New Files
- `daemon/channel.py` - Channel and ChannelPool classes

### Enhanced Files
- `daemon/proxy.py` - Added multi-threading, load balancing, pooling
- `daemon/backend.py` - Added multi-threading support
- `daemon/request.py` - Enhanced hook management and cookie parsing
- `daemon/httpadapter.py` - Added hook handler invocation

## Implementation Details

### Thread Safety

All pool operations are protected by threading.Lock():
```python
with self.lock:
    # Thread-safe pool operations
    channel = pool.get_channel(host, port)
```

### Error Recovery

The system gracefully handles:
- Backend connection failures (returns 502)
- Pool exhaustion (waits up to 30 seconds)
- Stale connections (automatic cleanup)
- Malformed requests (returns 400/500)

### Resource Cleanup

```python
# Automatic cleanup on proxy shutdown
channel_pool.close_all()

# Manual cleanup of stale connections
channel_pool.cleanup_stale_channels()
```

## Logging

All major operations are logged with prefix tags:

```
[Proxy] Listening on IP 0.0.0.0 port 8080
[Proxy] Accepted connection from ('192.168.1.100', 54321)
[Proxy] Resolving hostname: app1.local
[Proxy] Round-robin: Selected 192.168.56.103:9001 from 1
[Proxy] Hostname app1.local forwarded to 192.168.56.103:9001
[Channel] Connected to 192.168.56.103:9001
[ChannelPool] Reused channel to 192.168.56.103:9001
[Channel] Closed connection to 192.168.56.103:9001
[HttpAdapter] Invoking hook for route (GET, /api/users)
```

## Troubleshooting

### Issue: Connection Pool Exhausted (503 Service Unavailable)

**Cause**: Too many concurrent requests, pool size too small
**Solution**: 
- Increase `max_pool_size` in `run_proxy()`
- Check for slow backends causing connection holdups
- Monitor with `pool.get_pool_stats()`

### Issue: Stale Connections (502 Bad Gateway)

**Cause**: Backend connection died, stale connection not detected fast enough
**Solution**:
- Reduce `idle_timeout` value
- Implement health checks for backends
- Monitor connection errors in logs

### Issue: Round-robin Not Distributing Evenly

**Cause**: Pool reuse skips some backends
**Solution**:
- Use `"random"` policy for true randomness
- Implement least-connections policy in future

## Future Enhancements

1. **Advanced Load Balancing**
   - Least connections algorithm
   - Weighted round-robin
   - IP hash consistency

2. **Health Checking**
   - Backend availability monitoring
   - Circuit breaker pattern
   - Automatic failover

3. **Monitoring & Metrics**
   - Request latency tracking
   - Connection pool statistics
   - Backend health status

4. **Async Support**
   - Full async/await handler support
   - Async pool cleanup
   - Non-blocking I/O

## License

Copyright (C) 2026 pdnguyen of HCMC University of Technology VNU-HCM.
All rights reserved. This file is part of the CO3093/CO3094 course.
Released under MIT License Agreement.

## References

- Python `socket` module: Network socket interface
- Python `threading` module: Concurrent thread handling
- Python `queue` module: Thread-safe queue management
- HTTP/1.1 Protocol: Request/response format
