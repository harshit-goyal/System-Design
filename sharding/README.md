# Database Sharding

Sharding splits a dataset across multiple databases to handle large volumes and improve performance.

## Approaches
- **Range-Based**: shards by a value range such as user ID.
- **Hash-Based**: shards by hashing the shard key.

```mermaid
graph LR
    Client-->Router[Shard Router]
    Router-->Shard1[(Shard 1)]
    Router-->Shard2[(Shard 2)]
```
