---
title: Distributed Databases
type: topic
tags: [example, distributed-systems, databases]
sources: [source-example-acme-tunable-consistency]
related: [[entity-acme-databases]], [[concept-eventual-consistency]]
created: 2026-01-15
updated: 2026-01-15
---

# Distributed Databases

## Overview
Distributed databases spread data across multiple machines (and increasingly, regions) to scale beyond what a single node can hold or serve, while tolerating node failures. The central design tension is between consistency, availability, and latency — formalized by CAP and refined by PACELC. Modern systems differentiate themselves on how they navigate that tension: which guarantees are offered, which are tunable per query, and how the underlying replication protocol enables both.

## Key Claims (with citations)
- Per-query consistency is a more useful abstraction than a single system-wide setting for most workloads ([[source-example-acme-tunable-consistency]]).
- Bounded-staleness with a configurable window is the most common middle-ground default in newer systems ([[source-example-acme-tunable-consistency]]).
- The cost of linearizability over eventual consistency on the read path can exceed an order of magnitude in p99 latency on geographically distributed clusters ([[source-example-acme-tunable-consistency]]).

## Major Entities in this Space
- [[entity-acme-databases]] — multi-region OLTP with five consistency levels.

*(Add other vendors as you ingest sources covering them.)*

## Open Debates
- Strong consistency by default vs. tunable consistency by default — which is the better baseline for general-purpose systems?
- Whether application developers can reliably reason about per-query consistency choices, or whether the cognitive overhead pushes them toward "just always linearizable."
- How CRDTs and similar conflict-free data structures change the calculus — do they make eventual consistency more practical for a wider range of workloads?

## Evolution Over Time
*(Track shifts in the space as you ingest more sources — e.g., movement toward serverless distributed DBs, rise of consensus protocols beyond Paxos/Raft, convergence on bounded-staleness defaults.)*

## Sources
- [[source-example-acme-tunable-consistency]]
