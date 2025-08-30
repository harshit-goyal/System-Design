# Load Balancing

Load balancers distribute incoming client requests across multiple servers to ensure no single server becomes a bottleneck.

## Key Concepts
- **Round Robin** – cycles through servers in order.
- **Least Connections** – selects server with fewest active connections.
- **Health Checks** – ensure traffic is sent only to healthy instances.

```mermaid
graph LR
    Clients-->LB[Load Balancer]
    LB-->S1[Server 1]
    LB-->S2[Server 2]
    LB-->S3[Server 3]
```
