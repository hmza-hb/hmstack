---
name: boring-defaults
description: >-
  Keeps the core stack on tools the repo already uses, and rejects new
  infrastructure without a measured bottleneck. Use during /hm-prep,
  /hm-cook, or when a task is about to add a service, queue, or library.
disable-model-invocation: true
---

# boring defaults

proven tools for the core path. spend a new tool only on a bottleneck you measured.

## when

prep, whenever a dependency, service, queue, cache, or framework is tempting.

## do

1. Use what the repo already runs: its database, http stack, test runner, and language standard library.
2. A new package replaces more than ~50 lines you would otherwise own, or it is already imported. prep wrote that sentence.
3. Stay one deployable unit. read `patterns/start-monolithic.md`. a split names the pain that forced it: scale numbers, team boundary, or a hard failure domain.
4. A cache, bus, or plugin loader is a feature the task asked for, or it is absent.

## fail

- a new database, framework, or service to try the tool.
- microservices on the first version of a feature.
- a dependency added with no caller in this change.
