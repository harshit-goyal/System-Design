# CAP Theorem

The CAP theorem states that in the presence of a network partition, a distributed system can provide only two of the following three guarantees: Consistency, Availability, and Partition Tolerance.

## Trade-offs
- **CP Systems**: prioritize Consistency and Partition tolerance.
- **AP Systems**: prioritize Availability and Partition tolerance.

```mermaid
graph TD
    C[Consistency] --- P[Partition Tolerance]
    P --- A[Availability]
    A --- C
```
