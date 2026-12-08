# start monolithic

one deployable unit. modules inside it have hard boundaries: a directory per domain noun, a public function list, no reaching into another module's files.

split a process out only when one of these is already true:

- a measured bottleneck (cpu, memory, deploy cadence) that a module boundary did not fix.
- a team that must ship that area on a different schedule.
- a failure domain that must stay up while the rest restarts.

until then, a new service is a distributed monolith. the prep note says "one process" or names which bullet above forced a split.
