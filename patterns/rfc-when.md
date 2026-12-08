# rfc when

most tasks do not get a design doc. the prep blocks in the reply are enough.

write a one-page note, in the reply, before cook when any of these are true:

- more than one deployable, datastore, or new dependency.
- a migration that rewrites existing rows or a public api.
- the mise note could not name a single smallest change.
- you are about to invent a queue, cache, or plugin system.

the page has four lines: problem, options you rejected, the option you are building, how you will know it failed. it is not a file in the repo unless the user asked for a doc.
