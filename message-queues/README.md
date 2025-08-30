# Message Queues

Message queues decouple producers and consumers, enabling asynchronous communication and fault tolerance.

## Benefits
- **Buffering**: smooths out spikes in workload.
- **Retry Logic**: messages can be retried on failure.

```mermaid
graph LR
    Producer-->Queue[Message Queue]
    Queue-->Consumer
```
