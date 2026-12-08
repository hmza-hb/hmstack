---
name: boundary-types
description: >-
  Parses untrusted input into strict domain types at the trust boundary
  and keeps illegal states unrepresentable. Use during /hm-prep,
  /hm-cook, or when handling requests, jobs, or external payloads.
disable-model-invocation: true
---

# boundary types

parse at the edge. trust the type inside. make the illegal state impossible to store.

## when

any value that crosses a trust boundary: http, queue, cli args, file, webhook, form.

## do

1. Turn the raw payload into a domain type in one function at the boundary. reject there.
2. Inside the boundary, take the domain type as an argument. do not re-check the same field three calls later.
3. Failures at the boundary are `{ code, message }`. `code` is stable and lowercase. callers branch on `code`.
4. A database column that has a fixed set of states uses a constraint or an enum, matching the type.

## fail

- `any`, unchecked json, or `"1"` meaning active, past the boundary.
- a handler that trusts `req.body` in the domain function.
- returning `null` for failure and a value for success from the same function.
