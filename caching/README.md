# Caching

Caching stores frequently accessed data in fast storage to reduce latency and database load.

## Types
- **Client-side**: browser or app-level caching.
- **Server-side**: in-memory stores like Redis or Memcached.

```mermaid
graph LR
    Client-->Cache[Cache]
    Cache--hit-->Client
    Cache--miss-->DB[(Database)]
```
