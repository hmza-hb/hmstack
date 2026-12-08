---
name: data-first
description: >-
  Requires the data model and state transitions before logic or files.
  Use during /hm-prep, /hm-mode, or when a change is about to start
  from handlers and components.
disable-model-invocation: true
---

# data first

the schema and the states come first. code follows them.

## when

prep, before the file tree, on any task that stores, sends, or branches on data.

## do

1. Name the nouns and the fields this change reads or writes. use names already in the repo.
2. List the states and the only legal transitions. an illegal combination is absent from the type, not rejected later by a comment.
3. Say where the invariant lives: a type, a database constraint, or both. a lone `if` in a handler is not the invariant.

a screen with no new data still names the existing type it renders.

## fail

- a tree of files with no model block.
- a status stored as a string or a number with no union of real states.
- optional fields added "for later" with no reader in this change.
