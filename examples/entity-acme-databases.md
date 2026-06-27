---
title: Acme Databases
type: entity
tags: [example, company, distributed-databases]
sources: [source-example-acme-tunable-consistency]
related: [[concept-eventual-consistency]], [[topic-distributed-databases]]
created: 2026-01-15
updated: 2026-01-15
---

# Acme Databases

> Fabricated example. Acme Databases is fictional. This page exists to demonstrate the entity-page format.

**Type:** company
**Tags:** distributed-databases, oltp, multi-region

## Summary
Acme Databases is a fictional vendor selling a globally distributed OLTP database with tunable consistency. The product targets workloads that want predictable low-latency reads across regions but cannot tolerate the strong-consistency tax everywhere. Acme's pitch is that per-query consistency is a better default than a single system-wide setting.

## Key Facts
- Sells a multi-region distributed database with per-query consistency modes ([[source-example-acme-tunable-consistency]]).
- Five consistency levels: linearizable, sequential, bounded-staleness, eventual, read-your-writes.
- Default bounded-staleness window: 200ms ([[source-example-acme-tunable-consistency]]).
- Positions explicitly against single-mode systems that force global consistency-latency trade-offs.

## Connections
- [[concept-eventual-consistency]] — Acme's eventual mode is one of five offered levels.
- [[topic-distributed-databases]] — Acme is one entrant in the broader space.

## Open Questions
- What does Acme's replication protocol look like under the hood? Paxos, Raft, something custom?
- How does pricing scale with replication factor and region count?
- Real-world adoption — who runs Acme in production at scale?
