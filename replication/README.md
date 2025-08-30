# Database Replication

Replication copies data across multiple servers to improve availability and read throughput.

## Strategies
- **Master-Slave**: writes go to a master; reads can be served from replicas.
- **Multi-Master**: multiple nodes accept writes and resolve conflicts.

```mermaid
graph LR
    Master-->Replica1
    Master-->Replica2
```
