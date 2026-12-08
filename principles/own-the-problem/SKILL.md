---
name: own-the-problem
description: >-
  Names the user problem and a non-code alternative before any
  implementation. Use during /hm-mise, /hm-mode, or when a ticket is
  about to be implemented as written.
disable-model-invocation: true
---

# own the problem

own the problem, not the ticket. a specification is a hypothesis.

## when

every non-trivial task, in mise, before the three bullets.

## do

1. State the user problem in one sentence. use their words when they gave them.
2. Name one path that is not new code: a deletion, a config change, a query, a doc, or doing nothing. say why you rejected it, or stop and do that instead.
3. Name the smallest change that still delivers the outcome, and what you are leaving out of this change.

## fail

- the mise note restates the ticket and adds no problem.
- a new service, table, or screen when a field or a deleted branch would do.
- building the whole spec when the outcome fits in a smaller slice.
