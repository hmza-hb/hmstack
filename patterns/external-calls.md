# external calls

every call that leaves the process (http, database driver when it can block, queue, disk on a network mount) has:

- a timeout shorter than the caller's deadline.
- retry only when the operation is idempotent. backoff is jittered. a fixed `sleep(1000)` loop is not backoff.
- a stop. after the budget, return the failure `{ code, message }`. do not retry forever.
- a bound on payload size and on the number of concurrent calls.

log the `code`, the target, and the latency. do not log the secret, the token, or the full body.

a third-party outage degrades the feature that needed it. it does not take down unrelated routes.
