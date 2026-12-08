---
name: subtract-first
description: >-
  Deletes and inlines before adding modules, wrappers, or dependencies.
  Use during /hm-prep, /hm-cook, /unslop, or when a change is growing
  new abstractions.
disable-model-invocation: true
---

# subtract first

code is a liability. add a line only after you have removed the ones that made it feel necessary.

## when

prep and cook, and any unslop pass.

## do

1. Name what this change deletes or inlines. "nothing" is allowed only after you looked.
2. Keep a one-caller helper inline. a second caller can earn a function. a third copy earns an abstraction.
3. Prefer an edit to an existing file over a new file. a new file needs one noun and one reason.

## fail

- a `*Service`, factory, context, or plugin with one caller.
- a new dependency prep did not justify.
- a util, helper, or common file created to hold leftovers.
