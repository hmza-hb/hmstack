# anti

checked in `/hm-taste`, after the visual pass. a hit is a defect. fix it or quote the line and say why it stays.

## always

- data and state transitions exist before the logic that uses them.
- invariants live in types and database constraints. an `if` is not the only guard.
- untrusted input is parsed into a domain type at the boundary.
- duplicate a shape twice. abstract it on the third copy, not the first.
- execution is traceable. a reader can walk the path without a framework tour.
- code that changes together lives together.
- a mutation, job, or retry is safe to run again with the same result.
- queues, loops, queries, and payloads have a bound.
- a feature can be removed by deleting its module, not by editing six unrelated files.
- the core stack is boring. a new tool needs a measured bottleneck.
- external calls have a timeout, jittered backoff, and a stop when the dependency is down.
- tests cover the behavior a person sees. a mock-only suite does not count as proof.
- a production path says how you will know it failed: a structured log, a metric, or an alert you can name.

## never

- an interface, factory, or plugin for a requirement that is not in the task.
- a second service, queue, or deployable because the diagram looked incomplete.
- an external call with no timeout.
- a `catch` that swallows, returns `null`, and continues.
- a pull request that mixes an unrelated cleanup with the behavior change.
- a production patch you cannot reproduce, with no evidence of the cause.
- infrastructure added to learn a tool.
- shared mutable state across concurrent work with no owner.
- a micro-optimization with no measurement.
- "it works" or "it's fast" with no command, screenshot, or number.
