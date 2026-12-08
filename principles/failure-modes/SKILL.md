---
name: failure-modes
description: >-
  Eliminates unbounded work and silent external failures with timeouts,
  idempotent retries, and explicit failure codes. Use during /hm-prep,
  /hm-cook, or when a change calls a network, queue, or datastore.
disable-model-invocation: true
---

# failure modes

eliminate the ways this change fails in production before you add behavior around it.

## when

the change calls a network, a queue, a job, a disk, or a third party, or it can loop, query, or accept a payload.

## do

1. Put a bound on the loop, the query (`limit`), the payload, and the queue.
2. Give every external call a timeout. retry only when the operation is idempotent, with jittered backoff, then stop and return `{ code, message }`. read `patterns/external-calls.md`.
3. A retried mutation uses an idempotency key or a natural unique constraint. running it twice leaves the same end state.
4. Name the signal that this failed: the log field, metric, or alert. "we will check later" fails the check.
5. The feature degrades when its dependency is down. unrelated routes still serve.

## fail

- an unbounded `select`, retry, or in-memory list.
- a `catch` that logs and continues, or returns `null`.
- a production path with no way to see the failure.
