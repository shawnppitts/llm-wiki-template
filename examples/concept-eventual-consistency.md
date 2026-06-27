---
title: Eventual Consistency
type: concept
tags: [example, distributed-systems, consistency-models]
sources: [source-example-acme-tunable-consistency]
related: [[entity-acme-databases]], [[topic-distributed-databases]]
created: 2026-01-15
updated: 2026-01-15
---

# Eventual Consistency

## Definition
A consistency model in which, given no new updates to a data item, all replicas will eventually return the last updated value. Reads may temporarily see stale data; writes are not coordinated synchronously across replicas.

## Why It Matters
Strong consistency (linearizability, sequential consistency) requires coordination that scales poorly with replica count, geographic distance, and partition probability. Eventual consistency drops that coordination, buying dramatically lower latency and higher availability in exchange for the application having to tolerate temporarily stale reads. The CAP and PACELC theorems formalize the trade.

## How It Works
- Writes are accepted by any replica and propagated asynchronously to others (via gossip, anti-entropy, or vector-clock-driven reconciliation).
- Reads return whatever the contacted replica currently has, which may be stale.
- Conflicts (concurrent writes to the same key from different replicas) are resolved by application-defined merge rules, last-write-wins, or CRDT semantics.
- A "convergence window" — the time after which all replicas hold the same value absent new writes — varies by system but is typically milliseconds to seconds.

## Evidence / Examples
- Acme Databases offers eventual consistency as one of five tunable modes, with internal benchmarks showing ~8× p99 read latency improvement vs. linearizable on a 12-node cluster ([[source-example-acme-tunable-consistency]]).
- DNS is the canonical real-world eventual-consistency system: record changes propagate over TTL windows, and clients tolerate the lag.

## Tensions and Counterarguments
- Application complexity: handling stale reads, write conflicts, and convergence semantics pushes work to the application layer that strong consistency would absorb in the database.
- Bounded staleness (a middle ground) is often a better fit than pure eventual consistency in practice, since it bounds the worst-case staleness while preserving most of the latency win.
- Read-your-writes guarantees on top of eventual consistency are a common minimum bar; pure eventual consistency without session guarantees is rarely shipped as the only mode.

## Related Concepts
- [[entity-acme-databases]] — one vendor implementing tunable consistency.
- [[topic-distributed-databases]] — the broader space.
