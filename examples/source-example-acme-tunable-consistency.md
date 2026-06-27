---
title: "Source: Acme Databases — Tunable Consistency Modes"
type: source-summary
tags: [example, distributed-databases, consistency]
sources: [raw/articles/acme-blog-tunable-consistency.md]
related: [[entity-acme-databases]], [[concept-eventual-consistency]], [[topic-distributed-databases]]
created: 2026-01-15
updated: 2026-01-15
---

# Source: Acme Databases — Tunable Consistency Modes

> Fabricated example. Acme Databases is a fictional company. This page exists to demonstrate the source-summary format. Do not cite as real evidence.

**Type:** article
**Date ingested:** 2026-01-15
**Original file:** [[raw/articles/acme-blog-tunable-consistency.md]]
**Vintage:** current

## Key Takeaways
- Acme's new release exposes a per-query consistency knob with five settings: linearizable, sequential, bounded-staleness, eventual, and read-your-writes.
- Bounded-staleness defaults to 200ms; customers can override per workload.
- Internal benchmarks show p99 read latency dropping from 47ms (linearizable) to 6ms (eventual) on a 12-node cluster.
- Acme positions the feature against single-mode systems that force a global trade-off between consistency and latency.

## Connections
- Company: [[entity-acme-databases]]
- Concept: [[concept-eventual-consistency]]
- Topic: [[topic-distributed-databases]]

## Quotes / Notable Passages
> "Most workloads don't need linearizability everywhere. They need it for the 3% of operations where it matters and would happily trade it elsewhere for an order-of-magnitude latency win." — Acme engineering blog

> "Bounded staleness with a tunable window is the sweet spot for the read-heavy analytical workloads we see in 70% of deployments." — Acme engineering blog
